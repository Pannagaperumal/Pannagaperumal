# Pannaga PS

**Backend engineer. Real-time, event-driven systems in Go and Python.**

I build systems that expect to fail, and keep running anyway.

At **Machani Robotics**, I own the speech-to-speech pipeline of a social robot, and built the NATS and Redis backbone that connects its voice, sensors and UI. Before that, at **Deep Cognition**, I ran zero-downtime deployments across 5 backend services.

[Portfolio](https://pannagaperumal.netlify.app) · [LinkedIn](https://www.linkedin.com/in/pannagaperumal/) · [Writing](https://dev.to/pannagaperumal) · [Email](mailto:pannagaperumal404@gmail.com)

## Selected work

| Project | What it does | When something breaks |
|---|---|---|
| **[Setu](https://github.com/Pannagaperumal/setu)**<br>Go, PostgreSQL, Redis, NATS | A gateway between apps and LLM providers, with failover, streaming and per-user budgets | A CI test kills a provider, PostgreSQL, NATS, Redis and a gateway under load. In the [published run](https://github.com/Pannagaperumal/setu#results), 8,979 replies were completed and each was billed once |
| **[Suraksha](https://github.com/Pannagaperumal/Suraksha)**<br>Python, FastAPI, PostgreSQL, OPA | Checks what an AI agent wants to do, then allows it, blocks it or asks a person. [17 ms p50, 34 ms p99](https://github.com/Pannagaperumal/Suraksha#speed) | It fails closed: if the API, database or policy engine is down, the action doesn't run |
| **[Moxy](https://github.com/Pannagaperumal/moxy)**<br>Go, standard library only | A scripting language for Go programs, with a hand-written lexer, parser, compiler and bytecode VM. The VM is [2 to 7 times faster](https://github.com/Pannagaperumal/moxy#speed) than its tree-walking interpreter | A time limit stops a script that never ends, and the host program keeps running |

Also built: **[Daksha](https://github.com/Pannagaperumal/Daksha-dev)**, a private document assistant that runs its AI models on your own computer. It can send its chat through Setu, and Setu can ask Suraksha who may use which model. Each one also works on its own.

## How I work

- **Decide what happens on failure first.** Timeouts, retries, safe repeats and a clear "no" are part of the design.
- **Measure, then claim.** Numbers in my READMEs come with how they were measured.
- **Write down the limits.** Every project above says what it doesn't do.
- **Keep it small.** Fewer dependencies and fewer moving parts to fix at 2am.

## Writing

- [The Mic That Argued With Itself](https://dev.to/pannagaperumal/the-mic-that-argued-with-itself-3ogi)
- [When the Kiosk Remembered Wrong](https://dev.to/pannagaperumal/when-the-kiosk-remembered-wrong-21p9)

## Tools I use

**Languages:** Go, Python, SQL, TypeScript<br>
**Backend and data:** gRPC, Protobuf, FastAPI, NATS JetStream, Redis, PostgreSQL, MongoDB<br>
**Running it:** Docker, GitHub Actions, OpenTelemetry, Grafana, Loki<br>
**On the robot:** NVIDIA Jetson, CUDA, Svelte, Tauri
