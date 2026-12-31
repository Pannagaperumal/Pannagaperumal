<img src="header.svg" width="100%" alt="Pannaga PS, backend engineer. Real-time, event-driven systems. I build systems that expect to fail, and keep running anyway.">

<p align="center">
  <a href="https://pannagaperumal.netlify.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/pannagaperumal/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://dev.to/pannagaperumal"><b>Writing</b></a> &nbsp;·&nbsp;
  <a href="mailto:pannagaperumal404@gmail.com"><b>Email</b></a>
</p>

At **Machani Robotics**, I own the speech-to-speech pipeline of a social robot, and built the NATS and Redis backbone that connects its voice, sensors and UI. Before that, at **Deep Cognition**, I ran zero-downtime deployments across 5 backend services.

## Selected work

### [Setu](https://github.com/Pannagaperumal/setu): LLM gateway

Sits between apps and AI providers, with failover, streaming and per-user budgets. A CI test kills a provider, PostgreSQL, NATS, Redis and a gateway under load.

**Result:** [8,979 replies completed in one run, each billed exactly once](https://github.com/Pannagaperumal/setu#results)<br>
**Built with:** Go, PostgreSQL, Redis, NATS JetStream

### [Suraksha](https://github.com/Pannagaperumal/Suraksha): trust layer for AI agents

Checks what an AI agent wants to do, then allows it, blocks it or asks a person. If the API, database or policy engine is down, the action doesn't run.

**Result:** [17 ms p50 and 34 ms p99 per check](https://github.com/Pannagaperumal/Suraksha#speed)<br>
**Built with:** Python, FastAPI, PostgreSQL, OPA

### [Moxy](https://github.com/Pannagaperumal/moxy): scripting language for Go

Lets Go programs change their rules without a rebuild. The lexer, parser, compiler and bytecode VM are written by hand.

**Result:** [the VM runs 2 to 7 times faster than its tree-walking interpreter](https://github.com/Pannagaperumal/moxy#speed)<br>
**Built with:** Go, standard library only

**Also built:** [Daksha](https://github.com/Pannagaperumal/Daksha-dev), a private document assistant that runs its AI models on your own computer. It can send its chat through Setu, and Setu can ask Suraksha who may use which model.

## How I work

- **Decide what happens on failure first.** Timeouts, retries, safe repeats and a clear "no" are part of the design.
- **Measure, then claim.** Numbers in my READMEs come with how they were measured.
- **Keep it small.** Fewer dependencies and fewer moving parts to fix at 2am.

## Writing

- [The Mic That Argued With Itself](https://dev.to/pannagaperumal/the-mic-that-argued-with-itself-3ogi)
- [When the Kiosk Remembered Wrong](https://dev.to/pannagaperumal/when-the-kiosk-remembered-wrong-21p9)

## Tools I use

<img src="https://skillicons.dev/icons?i=go,py,ts,postgres,redis,mongodb,docker,githubactions,grafana,fastapi,svelte,tauri" alt="Go, Python, TypeScript, PostgreSQL, Redis, MongoDB, Docker, GitHub Actions, Grafana, FastAPI, Svelte, Tauri">

Also NATS JetStream, gRPC, Protobuf, OpenTelemetry, Loki, NVIDIA Jetson and CUDA.
