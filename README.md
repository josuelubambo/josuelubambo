# Josué Lubambo

**Python & AI Automation Engineer · Linux Systems · Web & E-Commerce**

📍 Kinshasa, DR Congo (UTC+1) · 🌍 Available for remote full-time / part-time roles  
📧 [lubambojosue1@gmail.com](mailto:lubambojosue1@gmail.com) · 🌐 [shop-lowcost.com](https://shop-lowcost.com)

---

## About

I build reliable automation systems, multi-agent LLM orchestration pipelines, and hardened Linux production stacks. My focus is on deterministic, testable engineering — standard-library Python architectures, SQLite-backed state machines, automated QA gates, and resilient `systemd`/Nginx/PHP-FPM/MariaDB deployments.

## Core Stack

| Area | Technologies |
| --- | --- |
| **Languages** | Python, TypeScript / JavaScript, SQL (SQLite, MariaDB), Bash, PHP |
| **AI & Automation** | Multi-agent orchestration, LLM APIs (Claude, Gemini, Grok), local LLM tooling, FFmpeg video pipelines |
| **Linux & Infra** | Ubuntu/Debian, `systemd` services & timers, Nginx, PHP-FPM, MariaDB, Cloudflare, automated backup & verification |
| **Web & E-Commerce** | WordPress, WooCommerce, custom themes & MU-plugins, REST API hardening, performance optimization |

## Featured Projects

### 1. [ai-team-orchestrator](https://github.com/josuelubambo/ai-team-orchestrator)
*Multi-Agent LLM Orchestrator & Persistent Supervisor (Python · SQLite · `systemd`)*
- Orchestrates multiple LLM backends (Claude, Codex, Grok, Gemini API, local models) across Coordinator, Implementer, and independent Reviewer roles.
- Built in pure Python standard library with a crash-safe SQLite state database (POSIX locking), capability/cost-aware routing, rate-limit handling, process-tree cleanup, watchdog supervision, secret redaction, and a `systemd` service template.
- Backed by a comprehensive automated test suite (40+ test modules).

### 2. [videoforge-pipeline](https://github.com/josuelubambo/videoforge-pipeline)
*Transactional Media Automation & Local FFmpeg Video Engine (Python · SQLite · FFmpeg)*
- 9-stage deterministic pipeline driven by a transactional SQLite event bus with bounded retries, SHA-256 manifest verification, dry-run simulation, and isolated subprocess timeout handling.
- Local FFmpeg video rendering, storyboard & montage composition, TTS voice synthesis checks, subtitle alignment, and strict automated QA gates.
- Extensive unit and integration test coverage (50+ test modules).

### 3. [lca03](https://github.com/josuelubambo/lca03)
*Local LLM Coding Benchmark & Linux Runtime Harness (Python · Bash · `cgroup v2`)*
- Evaluates quantized local coding models (`llama.cpp` + `llama-server`) across 5 realistic software-engineering tasks with automated unit-test verifiers and offline deterministic simulation.
- Measures prompt/generation throughput (tok/s), wall-clock latency, git diff scope, and p95 host HTTP latency under load while enforcing strict CPU, RAM, and disk budgets (`systemd-run --scope` / `cgroup v2` / `nice` + `ionice` + `taskset`).
- Includes a Linux host resource auditor, continuous `/proc` telemetry sampler, and verifiable clean-teardown lifecycle tools.

---

## Get in Touch

Open to remote engineering opportunities (full-time or part-time) in **Python backend / AI automation / Linux systems / WordPress engineering**.

- **Email:** [lubambojosue1@gmail.com](mailto:lubambojosue1@gmail.com)
- **Website:** [https://shop-lowcost.com](https://shop-lowcost.com)
