<div align="center">

# Model Test Platform

**Find out what a third-party AI relay is really serving, and how good it is.**

[![CI](https://github.com/bossYin/model-test-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/bossYin/model-test-platform/actions/workflows/ci.yml)
![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL-003B57?logo=sqlite&logoColor=white)

**English** | [简体中文](README.zh-CN.md)

[Background](#background) · [Problem](#the-problem) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Architecture](#architecture) · [Quick start](#quick-start) · [Limitations](#limitations) · [Docs](#documentation)

</div>

---

Many teams reach large models through third-party relays, because they are cheaper or easier to access than the original vendor. A relay can claim to serve one model and actually serve another, and an ordinary chat will not reveal it. This platform sends the same tasks to every channel, scores the answers, and compares each relay with the original vendor.

It has two modules that share accounts, providers and the job queue:

- **Code and text models.** Coding, tool-calling, contest and long-context tasks are graded automatically. The results feed a leaderboard and an authenticity verdict.
- **Video generation models.** One form submits a batch across platforms and models. Every result is stored, inspected and played side by side.

## Background

I proposed, designed and built this platform during my internship. It started from a practical question: when a relay says it serves a certain model, can we trust it?

1. **Python version (this repository).** I worked out the evaluation method and built the full system, from the job queue and grading to the leaderboard and web interface. I used it for real evaluation runs, and the screenshots below come from them.
2. **Go version (in use at the company).** I then brought the platform into the company's internal system, where it was rebuilt in Go together with a colleague. That code belongs to the company and is not public.

This repository contains the complete Python source. It does not include the database, API keys, private task sets or any company code, so a fresh install starts empty. Its features are frozen as of 2026-12-25.

## The problem

| What a relay may do | How the platform detects it |
|---|---|
| Swap in a different model | Token counts for fixed inputs do not match the vendor's tokenizer |
| Inject a hidden system prompt | Every fixed input costs the same number of extra tokens |
| Cut long inputs short | Reported input tokens fall far below the length that was sent |
| Serve a weakened version of the same model | Scores drop significantly in at least two task categories |
| Return cached answers | Repeated open-ended prompts give identical text |
| Deliver a lower video spec than requested | The file itself is probed for size, duration, bitrate and frame reuse |
| Overcharge for video tokens | Billed tokens are checked against the pixels actually delivered |

## Screenshots

These are pages from real evaluation runs, shown as they appear in the platform. The interface is in Chinese. Costs read 0.0000 because no token prices were set for these models. Scores reflect one private task set on the dates shown.

### Code and text models

**Leaderboard.** Channels are ranked by a weighted score, with 95% confidence intervals under each score. They are grouped into tiers: a channel shares a tier with the tier's leader when the gap between them is not statistically significant.

![Leaderboard with tiers and confidence intervals](docs/images/leaderboard.png)

**Evaluation report.** The authenticity verdict comes first, with its evidence. Here the Volcengine Agent Plan channel (火山Agent Plan) is consistent with the reference channel, Model Router, for `deepseek-v4.1-flash-1214`: its overall score is 1.7 points lower, which is not significant. The full page continues with scores for each task category.

![Evaluation report with the authenticity verdict and overall scores](docs/images/report.png)

**Score history.** Repeated runs show how stable a channel is. The dashed line marks a change of the task set, and scores on either side of it are not connected.

![Code score history of deepseek-v4.1-flash-1214 on four channels](docs/images/timeline.png)

**Drawing test.** Models draw the same three scenes as animated SVG, for people to compare and rate. These drawings do not affect the score.

![SVG drawings of the same three scenes by different channels](docs/images/drawings.png)

### Video generation models

**Video comparison.** Clips generated from one prompt play in sync, with frame stepping, slow motion and zoom. The automatic inspection results are listed below them.

![Side-by-side video comparison with inspection results](docs/images/video-compare.png)

**Batch progress.** Each batch has a live page with its progress, prompt and results.

![Video batch page with progress and generated clips](docs/images/video-run.png)

### Starting a run

**New code evaluation.** Choose a task set, a tier and the channels to test.

![Form for choosing a task set and channels](docs/images/new-evaluation.png)

**New video test.** Choose platforms and models, write the prompt, and set the video options.

![Form for choosing video models and writing the prompt](docs/images/new-video-test.png)

## How it works

### Scoring

- **Code** answers run against hidden tests in a sandboxed subprocess. It blocks network access, file writes and child processes, and it enforces a time limit.
- **Tool calls** are checked for the right tool, valid arguments, correct multi-turn use, and for not calling a tool when none is needed.
- **Long-context** tasks hide several facts at different depths, including one that is changed later in the text.
- **SVG drawings** are displayed side by side for people to judge and do not count towards the score.

The overall score is 60% code, 20% tool calls and 20% contest problems. Long context is reported separately.

### Statistics

- **Confidence intervals** come from resampling *tasks*, not individual answers. Repeated answers to one task are highly correlated, so resampling answers would make the intervals too narrow.
- **Channel comparisons are paired.** All channels answer the same tasks, so comparing task by task cancels out task difficulty, which is the largest source of noise.
- **"Significantly lower" needs two conditions**: the 95% interval of the paired difference is entirely below zero, and the mean gap exceeds 15 points. At least 10 shared tasks are required.

### Verdict

The rules are applied in order, and the first match wins:

1. Tokenizer mismatch → **replaced**
2. Truncated input → **truncated**
3. Significantly lower in two or more categories → **degraded**
4. One category lower, or a weaker signal such as an injected prompt → **suspicious**
5. Not enough evidence → **unknown**
6. Otherwise → **consistent with the vendor**

If there is no vendor baseline, channels serving the same model are compared with each other. In that case the verdict never goes beyond "suspicious".

## Architecture

```mermaid
flowchart LR
    Web["Web UI<br/>Next.js"] -->|REST + SSE| API["API<br/>FastAPI"]
    API <--> DB[("SQLite<br/>data + job queue")]
    DB <--> Worker["Worker<br/>asyncio"]
    Worker --> Text["Text adapters<br/>OpenAI Chat · Responses · Anthropic"]
    Worker --> Video["Video adapters<br/>Ark-compatible · OpenAI video · Baidu VOD"]
    Text --> Relays(["Vendors and relays"])
    Video --> Relays
    Worker --> Grade["Sandbox, grading,<br/>video inspection"]
```

- **The worker is a separate process**, so slow generation jobs never block the web pages, and unfinished jobs resume after a crash.
- **The queue is a database table.** One machine and one worker are enough here, so there is no Redis to run.
- **Scheduling is fair across providers.** When one provider reaches its concurrency limit, the worker moves on to the others.
- **Adding a relay needs no code** if it speaks a supported protocol. Keys are encrypted in the database, and the API only returns their last characters.

## Quick start

You need Python 3.13, Node.js 22, and `ffmpeg` / `ffprobe` on your PATH. The commands below are for PowerShell.

```powershell
# 1. Install backend dependencies and start the API (http://127.0.0.1:8000)
python -m pip install --target .deps -r api\requirements.txt
.\run-api.ps1

# 2. In a second terminal, start the worker
$env:PYTHONPATH = "$PWD\.deps;$PWD\api"
python -m app.worker

# 3. In a third terminal, start the web app (http://localhost:3000)
cd web
npm install
npm run dev
```

The first start creates an `admin` account and prints its password in the API terminal. Sign in, then add a provider and its models on the settings page. All settings are listed in [.env.example](.env.example).

### Tests

```powershell
python -m pip install --target .deps -r api\requirements-dev.txt
$env:PYTHONPATH = "$PWD\.deps"
cd api
python -m pytest --cov
```

The tests use simulated relays, so they need no API keys and cost nothing. They include relays that swap models, truncate inputs and degrade answers. CI runs the backend tests, linting, the frontend build and a secret scan on every pull request.

## Limitations

- **A downgrade within one model family can escape the tokenizer check**, because sibling models often share a tokenizer. Only the ability scores can catch it.
- **The bundled task set is a small example.** It can show large gaps only. Separating channels about 15 points apart takes roughly 30 to 50 tasks per category.
- **The sandbox is meant for trusted internal machines.** It is a restricted subprocess, not a container or a virtual machine.
- **It runs on one machine** with a single worker and SQLite.
- **Code tasks are in Python only.**

## Documentation

The design documents are in Chinese. Good places to start:

- [Architecture](docs/02-架构设计.md)
- [Evaluation design for code models](docs/11-代码生成模型测评设计.md): probes, statistics and verdict rules
- [Video inspection engine](docs/06-检测引擎.md)
- [Scope and acceptance](docs/09-版本范围与验收.md)
- [Changelog](docs/CHANGELOG.md)

## Development note

This project was developed with AI coding assistance (Claude Code). Commits written with it carry a `Co-Authored-By` line.
