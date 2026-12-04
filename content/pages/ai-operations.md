---
type: page
slug: ai-operations
title: AI work | Geoffrey Hancock
description: Geoffrey Hancock, AI product builder and film visual effects supervisor. LongLens, a team of AI agents with guardrails, and Breakdown Studio, evaluated in 9,188 checks. Copenhagen area.
eyebrow: AI product builder · Film visual effects supervisor
h1: 20 years trading quality against cost, speed, scale and trust in the film industry. AI products turn on the same trade-offs.
---

I am Geoffrey Hancock, an AI product builder and a film visual effects (VFX) supervisor, in the Copenhagen area since 2013 (Canadian citizen). In film I watched skilled people lose whole weeks to logging, chasing and re-checking. I build these systems to hand that work to software and give people back the part only they can do. This is my AI work from this year, and how I checked each piece before anyone relied on it.

- **LongLens.** A customer-facing AI product I built and run. LongLens turns the news in a business's field into a checked newsletter, a podcast and short videos, under the business's own name.
- **98% agreement in 9,188 checks.** How an AI tool was evaluated before use on a feature film.
- **Teams of 10 to 100.** Hired and led on film and TV, part of the team that won a Visual Effects Society Award (Changeling).

[geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com) · +45 21 20 59 99

## What each system does, and how it was checked

### LongLens, a newsletter, podcast and video studio that checks its own work

LongLens watches the news feeds, web pages, YouTube channels and forums a business names, keeps only what is new, and writes an issue that opens each story with what it means for the reader, linked back to the original.

**One issue, every format.** From that one issue LongLens produces the email, a web page, a podcast episode on its own feed, a narrated explainer video, a vertical reel and a one-picture summary, so the business's audience can read it, hear it or watch it. If Google's NotebookLM fails to deliver the reel after three tries, LongLens builds one itself: a local voice reads the issue's own sentences, and speech recognition times every caption to the word.

**LongLens checks its own work.** Before anything is published, LongLens checks every name, credit and figure, and words like "may" and "up to", against the original story, and rewrites or drops any sentence that fails. Then it checks the media too: speech recognition transcribes each podcast and video, OCR reads the words on screen, and every claim is compared with the issue. A piece that fails is remade, carries a correction, or never goes out. When I heard the AI podcast hosts read their instructions aloud on air, I built a guard that catches it.

**Steered by a reply.** The owner answers any issue in plain words, "less about X, add this site", and LongLens makes the change and confirms it by email. Replies from anyone else are kept aside and never acted on.

**Posted for you.** Once the issue's web page is live, LongLens posts the explainer and the reel to YouTube with the sound levelled, and the reel to Instagram.

**How it is built.** Python services on a Linux machine I run, waking every 10 minutes to fetch, write, check and publish. Every run records its AI spend against a cap. A deploy stops the schedule, runs the full test suite and backs up the database before anything changes. A nightly encrypted backup runs on its own, every commit is scanned for leaked keys, and the machine has no public address.

[getlonglens.com](https://getlonglens.com) · [More about LongLens](/longlens/)

### A team of AI agents, every day

I would rather spend my day on decisions than on chores, so I built agents for the chores. They update code on my projects, write my sales briefings, research markets, triage my inbox and help run LongLens. I engineer what each one sees (context), and when their memory outgrew the context window I moved it into embeddings with retrieval (RAG).

**Guardrails.** Rules in code stop an agent before it does something risky, so the agents can work unattended around the clock.

**Cost.** I found the agents spending about a fifth of their daily usage budget messaging each other about status, and cut it by changing the system design, not the instructions (open source as link-session).

[How the agents work as a team](/projects/link-session/) · [link-session on GitHub](https://github.com/thevfxsupervisor/link-session)

### Breakdown Studio, used on a feature film

Open-source software that finds every shot in a film's edit, reads the label filmed at the start of each one, and tracks every recut. I wrote it because logging a film's shots by hand took weeks, so nobody has to spend those weeks again.

**How it was evaluated.** I evaluated it against a person's own answers in 9,188 checks. It agreed 98% of the time and turned weeks of logging into an afternoon, and a person still confirmed every result.

[Breakdown Studio](/projects/breakdown-studio/) · [Breakdown Studio on GitHub](https://github.com/thevfxsupervisor/breakdown-studio)

### When AI was not the answer

I care about the right answer, not the AI answer. I tested an AI vision model against images I already knew were correct. It was wrong too often, so I replaced it with deterministic software that compares each image with an approved one and never guesses.

**Human sign-off and explainability.** In SignalBox, an AI production pipeline built inside the project-tracking software a team already used (Autodesk Flow), AI steps run automatically, the expensive step runs only after a named person approves it, and every result keeps a record of what produced it, so any output can be explained.

[SignalBox](/projects/signalbox/) · [SignalBox on GitHub](https://github.com/thevfxsupervisor/signalbox)

## How I work

I direct AI coding agents to write most of the code, and I own the architecture, the points where a person signs off, the acceptance checks and the go or no-go decisions. It is the job I loved on film sets: decide what good looks like, then build the checks that hold everyone to it, me included.

## Film

Visual Effects Society Award for Changeling (team win) and a nomination for Invictus. Lead VFX supervisor on Atlantic Crossing, a series that won an International Emmy. Robert Award nomination for Skammerens datter II. [VFX reel](https://youtu.be/AzzxfJvV7d8)

## 3D and tools

Rhino (CAD), Maya, Houdini, Unreal Engine, Autodesk Flow (ShotGrid). Claude Code daily, Python (basic).

## Contact

Geoffrey Hancock · +45 21 20 59 99 · [geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com) · [GitHub](https://github.com/thevfxsupervisor)
