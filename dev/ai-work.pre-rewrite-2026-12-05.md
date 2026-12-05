---
type: page
slug: ai-work
title: AI work | Geoffrey Hancock
description: Geoffrey Hancock, AI product builder and film visual effects supervisor, with AI in production since early 2025. LongLens, a team of AI agents with guardrails, and Breakdown Studio, evaluated in 9,188 checks. Copenhagen area.
eyebrow: AI work · AI in production since early 2025
final_h2: Hiring for AI in production?
final_p: I am open to roles where AI meets production, in Denmark or remote. Tell me what the job is and I will tell you which of these systems is closest to it.
h1: AI in production for film and TV
---

I spent 20 years trading quality against cost, speed, scale and trust in the film industry. AI products turn on the same trade-offs.

I am Geoffrey Hancock, an AI product builder and a film visual effects (VFX) supervisor, in the Copenhagen area. In film I watched skilled people lose whole weeks to logging, chasing and re-checking. I build these systems to hand that work to software and give people back the part only they can do. This is my AI work since early 2025, and how I checked each piece before anyone relied on it.

- **[LongLens](https://getlonglens.com).** A customer-facing AI product I built and run. LongLens turns the news in a business's field into a checked newsletter, a podcast and short videos, under the business's own name.
- **98% agreement in 9,188 checks.** How I evaluated [Breakdown Studio](/projects/breakdown-studio/), my open-source shot-logging tool, against a person's own answers on a feature film.
- **Teams of 10 to 100.** Hired and led on film and TV, part of the team that won a Visual Effects Society Award (Changeling).

[geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com)

## What each system does, and how it was checked

### LongLens, a newsletter, podcast and video studio that checks its own work

LongLens watches the sources a business names, keeps only what is new, and writes a daily issue that says what each story means for the reader.

**One issue, every format.** Email, web page, podcast, narrated video, vertical reel and a one-picture summary, all made from the same issue. Readers pick the one they want.

**It checks its own work.** Every name and figure is checked against the source before anything goes out, and speech recognition and OCR check the podcasts and videos too. A piece that fails is remade or never ships.

**It runs itself.** Python services on a Linux machine I run fetch, write, check and publish every 10 minutes, inside a spending cap, with tests and a backup on every deploy.

[getlonglens.com](https://getlonglens.com) · [More about LongLens](/longlens/)

### A team of AI agents, every day

I would rather spend my day on decisions than on chores, so I built agents for the chores. They update code on my projects, write my sales briefings, research markets, triage my inbox and help run LongLens. I engineer what each one sees (context), and when their memory outgrew the context window I moved it into embeddings with retrieval (RAG).

**Guardrails.** Rules in code stop an agent before it does something risky, so the agents can work unattended around the clock.

**Cost.** I found the agents spending about a fifth of their daily usage budget messaging each other about status, and cut it by changing the system design, not the instructions (open source as [link-session](/projects/link-session/)).

[How the agents work as a team](/projects/link-session/) · [link-session on GitHub](https://github.com/thevfxsupervisor/link-session)

### Breakdown Studio, used on a feature film

Open-source software that finds every shot in a film's edit, reads the label filmed at the start of each one, and tracks every recut. I wrote it because logging a film's shots by hand took weeks, so nobody has to spend those weeks again.

**How it was evaluated.** I evaluated it against a person's own answers in 9,188 checks. It agreed 98% of the time and turned weeks of logging into an afternoon, and a person still confirmed every result.

[Breakdown Studio](/projects/breakdown-studio/) · [Breakdown Studio on GitHub](https://github.com/thevfxsupervisor/breakdown-studio)

### When AI was not the answer

I care about the right answer, not the AI answer. I tested an AI vision model against images I already knew were correct. It was wrong too often, so I replaced it with deterministic software that compares each image with an approved one and never guesses.

**Human sign-off and explainability.** In [SignalBox](/projects/signalbox/), an AI production pipeline built inside the project-tracking software a team already used (Autodesk Flow), AI steps run automatically, the expensive step runs only after a named person approves it, and every result keeps a record of what produced it, so any output can be explained.

[SignalBox](/projects/signalbox/) · [SignalBox on GitHub](https://github.com/thevfxsupervisor/signalbox)

### Data I can trust: a company cash-flow model

My company's four partners planned our runway from one cash-flow model. I turned the monthly update into a shared Claude skill that checks every bank row against the running balance, so the numbers were checked before anyone relied on them. August, September and October each closed exactly on the bank's balance.

[A cash-flow sheet that ties to the bank](/notes/a-cash-flow-sheet-that-ties-to-the-bank/)

## Before the agents

AI has been part of my production work since early 2025. In 2025 I used Gemini CLI on a client pipeline, with MCP servers I built connecting Autodesk Flow, Unreal Engine and the render farm, and I used AI in previz on another production later that year. Breakdown Studio started in early 2025. The team of Claude agents has run every day since March 2026.

## Proof, one real result each

Each note is one thing I built or ran, and what it actually did.

- [Fifty-two issues of a daily newsletter, and what it costs to run](/notes/fifty-two-issues-of-a-daily/)
- [Several AI agents, one team, no server](/notes/running-ai-agents-as-a-coordinated-team/)
- [My own decisions were the bottleneck](/notes/my-decisions-were-the-bottleneck/)
- [A ninety-minute talk, turned into a content pack overnight](/notes/a-ninety-minute-talk-overnight/)
- [My agent sold my old furniture and saved me more than 50 hours](/notes/selling-stuff-with-an-agent/)

[All notes](/notes/)

## How I work

I direct AI coding agents to write most of the code, and I own the architecture, the points where a person signs off, the acceptance checks and the go or no-go decisions. It is the job I loved on film sets: decide what good looks like, then build the checks that hold everyone to it, me included.

## Film

Visual Effects Society Award for Changeling (team win) and a nomination for Invictus. Lead VFX supervisor on Atlantic Crossing, a series that won an International Emmy. Robert Award nomination for Skammerens datter II. [Watch the reel](/reel/)

## 3D and tools

Rhino (CAD), Maya, Houdini, Unreal Engine, Autodesk Flow (ShotGrid). Claude Code daily, and before it ChatGPT, Codex, Gemini CLI and GitHub Copilot. Python (basic).

## Contact

Geoffrey Hancock · [geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com) · [GitHub](https://github.com/thevfxsupervisor)
