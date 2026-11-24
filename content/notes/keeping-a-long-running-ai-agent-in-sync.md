---
type: note
slug: keeping-a-long-running-ai-agent-in-sync
title: Notify always, load on demand
description: An AI agent that runs for days works from the rulebook it read on day one. How I update it without restarting or drowning it.
date: 2026-07-04
tags: agents, coordination, pipeline
draft: false
---

I run AI agent sessions that stay open for days. The shared rulebook they follow keeps improving while they run. So a session that read the rules on the first morning is working from a week-old copy, and it does not know it.

Both obvious fixes fail. Restart the session and you throw away what it was in the middle of. Reload everything on a timer and you drown it. Most of the rulebook is irrelevant to what it is doing this minute, and re-reading all of it every half hour burns the working memory the job needs.

So I use three layers.

**Pull the rulebook to disk on a schedule.** Cheap, and it needs no session. The files are never more than half an hour behind.

**Notify the running session on every step.** A tiny flag: your rulebook moved, here is what changed. It is a pointer, not the thing it points at, so it can fire on every message at almost no cost.

**Load the changed rules only on demand.** Loading is the expensive part, so it happens when the agent needs to trust the rules before something that matters, not on a clock.

One rule underneath matters more than it sounds. Never mark a change as handled until it has been read. Being told is not understanding. If the agent clears the flag on delivery, it runs confidently on rules it never loaded, which is worse than not being told. So the flag only clears after the reading.

It is not glamorous plumbing. It lets a team of agents run for weeks against a rulebook that keeps improving, without restarts. Cheap things run always, expensive things run when they earn it, and nothing is trusted just because it arrived.

This is one piece of the [coordination layer](/notes/running-ai-agents-as-a-coordinated-team/) I run every day. If you want AI run as a coordinated team on your show, with guardrails, [let's talk](/about/), or [book the course](/course/).
