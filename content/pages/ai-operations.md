---
type: page
slug: ai-operations
title: AI operations | Geoffrey Hancock
description: I get AI into real work, and I switch off the parts that do not pay. Three systems I have built and run, with the numbers.
eyebrow: AI operations
h1: I get AI into real work, and I switch off the parts that do not pay.
---

VFX supervisor and producer, based in Copenhagen, now running AI inside production work.

I have run creative production across many suppliers. Now I build AI into the work itself: the machine does the mechanical part, and a named person makes every decision that matters.

## What you get

- I find the few places AI pays, and kill the rest early.
- I build it into the tools your people already use, so nobody has to change how they work to use it.
- Every result has a named person behind it, and a record of what was sent to make it.
- I test my checks against known answers, and I switched off an AI check that passed only 38% of correct work.

## Three things I have done

### 1. An AI production system where every gate is a person

**Problem.** An expensive, unreliable AI step had to fit into a team's existing tracker. No new tool to learn, and nothing allowed to pass itself.

**What I did.** The costly step only runs when a named person signs off in the tracker. The automatic check can refuse work but never pass it. Every output records what was sent to make it. I checked every AI model we ran was the genuine published file: 17 of 17 matched, 16 were under a permissive commercial licence, 1 was research-only and stayed out. An AI quality check passed only 38% of images that were correct, so I switched it off.

![How SignalBox works: the tracker holds assets, shots and beats, SignalBox composes the picture, versions publish into the normal review, and a note returns a wedge of variations.](/static/signalbox-loop.svg)

**Result.** The quality check I switched off was failing good work; its replacement compares against a reference instead of asking a model's opinion. Built and run by one person on one workstation.

Proof: [the SignalBox case study](/projects/signalbox/), [Every gate is a person](/notes/every-gate-is-a-person/), [A clean licence is not clean provenance](/notes/a-clean-licence-is-not-clean-provenance/), and [the code on GitHub](https://github.com/thevfxsupervisor/signalbox).

### 2. One feature film, five vendors, a shot list that survived every re-cut

**Problem.** The effects on a feature film were split across five vendors. The edit changed several times, and every bid, reference clip and status had to stay pinned to the right shot.

**What I did.** I ran the production office and the shot pipeline. AI agents did the mechanical work and cross-checked each other; every call and every send was mine. I matched shots on several identifiers, not one, so a renamed shot was never lost. I kept a delivery log nobody could edit after the fact, and built the weekly report from it, so any past week could be re-derived.

**Result.** The machine got 98% of slate reads (the label that names each shot) right first time, checked against nearly ten thousand human-verified reads, and a person still confirmed every one. On the final cut the update went in with no duplicate shots and no broken links.

Proof: [the shot pipeline case study](/projects/feature-vfx-shot-pipeline/) and [the production office case study](/projects/feature-vfx-production-office/).

### 3. Stopping AI agents from paying to talk to themselves

**Problem.** Several AI agents sharing one piece of work spent about a fifth of a day's capacity on status chatter. No deliverable moved.

**What I did.** I changed the system, not the instructions. Status is read when someone wants it, not pushed to everyone. A file re-saved with no real change wakes nobody.

**Result.** An over-long message is now refused when it is written, not apologised for later. I released it as open source, and link-session runs every day across Windows, macOS and Linux.

Proof: [the link-session case study](/projects/link-session/), [The cheapest message is the one nobody sends](/notes/the-cheapest-message-is-the-one-nobody-sends/), and [the code on GitHub](https://github.com/thevfxsupervisor/link-session).

## More of how I work

- [Several AI agents, one team, no server](/notes/running-ai-agents-as-a-coordinated-team/): keep the infrastructure small enough to trust.
- [Drawing your agent fleet shows you what you got wrong](/notes/config-in-coordination-out/): draw it before you defend it.

## Hiring for AI operations in Copenhagen?

I am open to AI operations roles. Email me and I'll walk you through any of these systems live: [geoff@thevfxsupervisor.com](mailto:geoff@thevfxsupervisor.com)

I hold a VES Award for Changeling.
