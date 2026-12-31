<img src="header.svg" width="100%" alt="Pannaga PS, backend engineer. Real-time, event-driven systems. I build systems that expect to fail, and keep running anyway.">

<p align="center">
  <a href="https://pannagaperumal.netlify.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/pannagaperumal/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://dev.to/pannagaperumal"><b>Writing</b></a> &nbsp;·&nbsp;
  <a href="mailto:pannagaperumal404@gmail.com"><b>Email</b></a>
</p>

At **Machani Robotics**, I own the speech-to-speech pipeline of a social robot, and built the NATS and Redis backbone that connects its voice, sensors and UI. Before that, at **Deep Cognition**, I ran zero-downtime deployments across 5 backend services.

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Pannagaperumal/setu"><img src="https://raw.githubusercontent.com/Pannagaperumal/setu/main/docs/launch.gif" alt="Short preview of Setu: LLM gateway" width="100%"></a>
<h3><a href="https://github.com/Pannagaperumal/setu">Setu: LLM gateway</a></h3>
<p>Sits between apps and AI providers, with failover, streaming and budgets that hold.</p>
<p><b>When it breaks:</b> a CI test kills a provider, PostgreSQL, NATS, Redis and a gateway under load. <a href="https://github.com/Pannagaperumal/setu#results">8,979 replies completed, each billed once</a>.</p>
<p><code>Go</code> <code>PostgreSQL</code> <code>Redis</code> <code>NATS</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Pannagaperumal/Suraksha"><img src="https://raw.githubusercontent.com/Pannagaperumal/Suraksha/main/docs/launch.gif" alt="Short preview of Suraksha: trust layer for AI agents" width="100%"></a>
<h3><a href="https://github.com/Pannagaperumal/Suraksha">Suraksha: trust layer for AI agents</a></h3>
<p>Allows an action, blocks it or asks a person, in <a href="https://github.com/Pannagaperumal/Suraksha#speed">17 ms p50 and 34 ms p99</a>.</p>
<p><b>When it breaks:</b> it fails closed. If the API, database or policy engine is down, the action doesn't run.</p>
<p><code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>OPA</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Pannagaperumal/moxy"><img src="https://raw.githubusercontent.com/Pannagaperumal/moxy/master/docs/launch.gif" alt="Short preview of Moxy: scripting language for Go" width="100%"></a>
<h3><a href="https://github.com/Pannagaperumal/moxy">Moxy: scripting language for Go</a></h3>
<p>Hand-written lexer, parser, compiler and bytecode VM, <a href="https://github.com/Pannagaperumal/moxy#speed">2 to 7 times faster</a> than its tree-walking interpreter.</p>
<p><b>When it breaks:</b> a time limit stops a script that never ends, and the host program keeps running.</p>
<p><code>Go</code> <code>standard library only</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Pannagaperumal/Daksha-dev"><img src="https://raw.githubusercontent.com/Pannagaperumal/Daksha-dev/master/docs/launch.gif" alt="Short preview of Daksha: private document assistant" width="100%"></a>
<h3><a href="https://github.com/Pannagaperumal/Daksha-dev">Daksha: private document assistant</a></h3>
<p>Answers from PDFs, images and web pages, with sources, using AI models on your own computer.</p>
<p><b>When it breaks:</b> a health panel shows which service is down.</p>
<p><code>TypeScript</code> <code>Django</code> <code>llama.cpp</code></p>
</td>
</tr>
</table>

They also work together: Daksha can send its chat through Setu, and Setu can ask Suraksha who may use which model. Each one runs on its own too.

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
