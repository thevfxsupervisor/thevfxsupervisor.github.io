---
type: page
slug: ai-operations
title: AI work | Geoffrey Hancock
description: Geoffrey Hancock, AI product builder and film visual effects supervisor. LongLens, a team of AI agents with guardrails, and Breakdown Studio, evaluated in 9,188 checks. Copenhagen area.
eyebrow: AI product builder · Film visual effects supervisor
h1: 20 years trading quality against cost, speed, scale and trust in the film industry. AI products turn on the same trade-offs.
---

I am Geoffrey Hancock, an AI product builder and a film visual effects (VFX) supervisor, in the Copenhagen area since 2013 (Canadian citizen). This is my AI work from this year, and how each piece was checked before anyone relied on it.

- **LongLens.** A customer-facing AI product I built and run.
- **98% agreement in 9,188 checks.** How an AI tool was evaluated before use on a feature film.
- **Teams of 10 to 100.** Hired and led on film and TV, part of the team that won a Visual Effects Society Award (Changeling).

[geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com) · +45 21 20 59 99

## What each system does, and how it was checked

### LongLens, a customer-facing AI product

Writes a daily briefing on what changed in a business's field. The business sends it to its own customers under its own name, to read, hear or watch.

**Feedback loop.** Owners steer it by replying in plain words, and the next issue changes.

**How it is checked.** Before anything is published, automatic checks compare every job title, award and number with the original story, to catch facts the AI made up. If a check fails, it falls back to a safer version rather than ship a wrong one. Only then does it publish, every day, to email, a blog, Instagram and YouTube.

[getlonglens.com](https://getlonglens.com) · [More about LongLens](/longlens/)

### A team of AI agents, every day

They update code on my projects, write my sales briefings, research markets, triage my inbox and help run LongLens. I engineer what each one sees (context), and when their memory outgrew the context window I moved it into embeddings with retrieval (RAG).

**Guardrails.** Rules in code stop an agent before it does something risky, so the agents can work unattended around the clock.

**Cost.** I found the agents spending about a fifth of their daily usage budget messaging each other about status, and cut it by changing the system design, not the instructions (open source as link-session).

[How the agents work as a team](/projects/link-session/) · [link-session on GitHub](https://github.com/thevfxsupervisor/link-session)

### Breakdown Studio, used on a feature film

Open-source software that finds every shot in a film's edit, reads the label filmed at the start of each one, and tracks every recut.

**How it was evaluated.** I evaluated it against a person's own answers in 9,188 checks. It agreed 98% of the time and turned weeks of logging into an afternoon, and a person still confirmed every result.

[Breakdown Studio](/projects/breakdown-studio/) · [Breakdown Studio on GitHub](https://github.com/thevfxsupervisor/breakdown-studio)

### When AI was not the answer

I tested an AI vision model against images I already knew were correct. It was wrong too often, so I replaced it with deterministic software that compares each image with an approved one and never guesses.

**Human sign-off and explainability.** In SignalBox, an AI production pipeline built inside the project-tracking software a team already used (Autodesk Flow), AI steps run automatically, the expensive step runs only after a named person approves it, and every result keeps a record of what produced it, so any output can be explained.

[SignalBox](/projects/signalbox/) · [SignalBox on GitHub](https://github.com/thevfxsupervisor/signalbox)

## How I work

I direct AI coding agents to write most of the code, and I own the architecture, the points where a person signs off, the acceptance checks and the go or no-go decisions.

## Film

Visual Effects Society Award for Changeling (team win) and a nomination for Invictus. Lead VFX supervisor on Atlantic Crossing, a series that won an International Emmy. Robert Award nomination for Skammerens datter II. [VFX reel](https://youtu.be/AzzxfJvV7d8)

## 3D and tools

Rhino (CAD), Maya, Houdini, Unreal Engine, Autodesk Flow (ShotGrid). Claude Code daily, Python (basic).

## Contact

Geoffrey Hancock · +45 21 20 59 99 · [geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com) · [GitHub](https://github.com/thevfxsupervisor)
