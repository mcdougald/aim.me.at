<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
    <img src=".github/assets/hero.png" alt="aim.me.at landing page" width="880">
  </picture>
</p>

<h1 align="center">aim.me.at</h1>

<p align="center"><strong>AI manager: one list for every app, agent and deploy you run.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-private%20beta-171717?style=flat-square" alt="Status: private beta">
  <img src="https://img.shields.io/badge/license-source--available-404040?style=flat-square" alt="License: source-available">
  <img src="https://img.shields.io/badge/part%20of-me.at-737373?style=flat-square" alt="Part of me.at">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#built-with">Built with</a>
</p>

Somewhere past the third app and the first coding agent, running your projects turns into keeping twenty tabs in your head. Hosting, CI, analytics, billing and the repository each hold half of the story, and an agent that ran overnight leaves commits, a failed check and a question you only find by reading its logs. I built AIm (AI, plus an m for manager) as the console that reads every workspace on my machine, ranks what needs my answer first, and hands work to coding agents in real checkouts. It is local-first and owner-gated, and it is in private beta.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/overview-dark.svg">
    <img src=".github/assets/overview.svg" alt="aim.me.at at a glance: ranks what needs you, agents in plain sight, local-first, the browser never executes" width="880">
  </picture>
</p>

## Why aim.me.at

| Twenty vendor dashboards | aim.me.at |
| --- | --- |
| Each tool holds half of the story | One list ranks what is failing or waiting on you, across every workspace |
| Agent runs hide in terminal logs | Every run is journaled with its command, exit code and output, and resumable |
| A stale number looks like a current one | Every figure is marked current, stale, partial or missing, and a missing one names the command that produces it |
| The web UI can run anything | The browser only reads and queues; a loopback daemon executes a closed set of actions |

## Features

- **Signal**: a ranked list of what changed, what is failing and what is waiting on your decision, so the first row is always the one that needs an answer.
- **Agents**: compose and dispatch agent runs into chosen checkouts. Every run is journaled, and a run that needs a human answer waits in a queue for you.
- **Dev**: dev servers, pre-push checks, container stacks, build caches and memory measurements, with a file browser and a command line beside them.
- **Ship**: pipeline runs and releases, a deploy plan read from your own config, and hosting health per project.
- **Code**: repositories and pull requests, dependencies, database schema, supply-chain evidence, the build graph, and what the tree costs on disk.
- **Fleet**: every app you run, captured page by page, with its repository, topics and the products each one is measured against.
- **Access**: identities, keys, grants and policy on one plane, with credential events beside whatever permitted them.
- **Know**: docs and the decisions behind them, the checks that hold those decisions to the code, and every dependency licence.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/flow-dark.svg">
    <img src=".github/assets/flow.svg" alt="How aim.me.at works: read, rank, dispatch, review" width="880">
  </picture>
</p>

The console runs in three planes. The web app renders, reads snapshots and enqueues closed-vocabulary intents; nothing it serves can reach a shell. A control-plane daemon on `127.0.0.1` maps each action to a fixed command and is read-only unless you start it otherwise. Runners in your own terminal claim queued work and run agent sessions in the checkout you chose. Everything sits behind a fail-closed owner allowlist, and the hosted console is a degraded view where every local-only control renders disabled with its reason.

## Built with

<p>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React-19-171717?style=flat-square&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5-262626?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-404040?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/oRPC-TanStack%20Query-525252?style=flat-square" alt="oRPC and TanStack Query">
  <img src="https://img.shields.io/badge/Drizzle-Postgres-737373?style=flat-square&logo=drizzle&logoColor=white" alt="Drizzle ORM and Postgres">
</p>

- Next.js 16 (App Router) and React 19
- TypeScript
- Tailwind CSS 4
- oRPC with TanStack Query and TanStack Table
- Drizzle ORM and Postgres
- Better Auth (shared me.at account, owner allowlist)
- A loopback Node daemon and terminal runners for execution

## Part of the me.at family

aim.me.at is one of my [`*.me.at`](https://me.at) apps. They share one design system, account, and app shell. Development happens in a private monorepo; this repository is the project's public-facing home.

## License

Source-available. See [LICENSE](LICENSE).
