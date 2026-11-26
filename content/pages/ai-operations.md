---
type: page
slug: ai-operations
title: AI operations | Geoffrey Hancock
description: I run AI that does real work, safely, and I publish the numbers. 98.0% right across 9,188 human-checked reads, 17 of 17 AI models verified, a team of AI agents running every day.
eyebrow: AI operations and delivery, Copenhagen
h1: I run AI that does real work, safely, and I publish the numbers to prove it.
---

I'm Geoffrey Hancock. I run visual effects on films and television: outside companies, a set budget, a release date that does not move, and one person answerable for every result. I run AI the same way, and I am looking for an AI operations or delivery role in Copenhagen.

- **98.0% right.** My software's AI read the label on each shot of a film, and gave the same answer as a person checking by hand on 98.0% of 9,188 reads.
- **Weeks down to one afternoon.** A whole film's shot breakdown, built by software I designed with AI coding agents and released free.
- **17 of 17** AI models checked against the maker's own published file before any of them ran.
- **Every day,** I run a team of AI agents across Windows, macOS and Linux.

AI does the mechanical work. A named person makes every decision that matters, and I can show you the record.

[Email me](mailto:geoff@thevfxsupervisor.com) · [See my code on GitHub](https://github.com/thevfxsupervisor)

## What I do on the job

- **I kill AI that does not pay, early, my own included.** I switched off my own AI quality checker once I measured it failing good work.
- **I build AI into the tools your people already use.** Nobody learns a new system.
- **I put a named person behind every result,** and keep a record of what went in to make it.
- **I measure AI against answers I already know** before anyone relies on it.
- **I watch the bill.** When my AI agents spent a fifth of a day's AI capacity talking to each other, I changed the system instead of asking them to behave.

## Three systems I built and run

### 1. Delivery: one feature film, five outside companies, and AI doing the legwork

**Problem.** A feature film's visual effects were split across five outside companies, and the film kept being re-edited. Every price, every reference clip and every status had to stay attached to the right shot through every change.

**What I did.** I ran the production office and built (with AI coding agents) the software that kept the shot list current. AI agents did the reading, the matching and the cross-checking. I made every call and sent every message. I matched each shot on several identifiers, so a renamed shot was never lost. I kept a delivery log nobody could edit afterwards and built the weekly report from it, so any past week can be rebuilt and checked.

**Result.** 98.0%: the AI read the on-screen label that names each shot and matched the human-checked answer across 9,188 reads, and a person still confirmed every one. The final edit went in with no duplicate shots and no broken links. A breakdown that took weeks of hand-logging now builds in an afternoon. I released the software free as Breakdown Studio, with 494 automated test checks, all passing.

See the work: [the shot pipeline case study](/projects/feature-vfx-shot-pipeline/), [the production office case study](/projects/feature-vfx-production-office/), and [Breakdown Studio on GitHub](https://github.com/thevfxsupervisor/breakdown-studio).

### 2. Governance: the machine can say no, and only a person can say yes

**Problem.** AI image generation is expensive and unreliable. I needed it working inside a project tracker people already used, with no new tool to learn and no way for the AI to wave its own work through.

**What I did.** The expensive step runs only when a named person signs off in the tracker. The automatic check can reject work and can never pass it. Every output keeps a record of what was sent to make it. Before any AI model ran, I verified it was the genuine published file: 17 of 17 matched. One carried a research-only licence, so I kept it out.

**Result.** 7 of 7: that is how the check I built scored on images I knew were correct, where the AI quality checker it replaced passed only 38%. I switched the AI checker off. The new check compares each image against an approved reference instead of asking a model for an opinion. The same inputs gave identical output in 4 of 4 repeat runs, so when two results differ, the difference is real. I built SignalBox and run it myself.

See the work: [the SignalBox case study](/projects/signalbox/) and [the code on GitHub](https://github.com/thevfxsupervisor/signalbox). The two notes behind it: [why I switched the checker off](/notes/every-gate-is-a-person/) and [how I verified the models](/notes/a-clean-licence-is-not-clean-provenance/).

### 3. Agent operations: I run a team of AI agents every day, and I fix what they waste

**Problem.** I run several AI agents on the same projects, on different machines. In one day they spent about a fifth of the day's capacity sending each other status updates. Not one deliverable moved.

**What I did.** I changed the system instead of telling the agents to behave. An agent now looks up status when it needs it, and nobody broadcasts. Saving a file with no real change alerts nobody. A message over the size limit is rejected the moment it is written.

**Result.** The limit is now enforced by the system. Before that it was a written rule, and the agent that wrote it broke it five times in one session. I released the coordination layer free as link-session, and it runs every day across Windows, macOS and Linux, on several projects at once.

See the work: [the link-session case study](/projects/link-session/), [the code on GitHub](https://github.com/thevfxsupervisor/link-session), and [the day the agents talked instead of working](/notes/the-cheapest-message-is-the-one-nobody-sends/).

## Why a film supervisor

A film's visual effects are a delivery job: outside companies, a set budget, a release date that does not move, and one person who answers for every shot. I won a VES Award, the Visual Effects Society's award, for Changeling. AI operations is the same job with new workers: decide what is worth doing, split the work, check every result, and answer for what ships.

## See any of these systems run live

Pick one. I'll share my screen and run it for you, including the parts I switched off. Email [geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com).

Based in Copenhagen and open to AI operations and delivery roles. Code: [github.com/thevfxsupervisor](https://github.com/thevfxsupervisor).

## Go deeper

- [Several AI agents, one team, no server](/notes/running-ai-agents-as-a-coordinated-team/): the whole coordination layer is a shared folder and a few small files.
- [Notify always, load on demand](/notes/keeping-a-long-running-ai-agent-in-sync/): how I change the rules for an AI agent that has been running for days.
- [One library from a shelf of old drives](/projects/storage-library/): every copy proven by its content before a single file was deleted.
