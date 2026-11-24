---
type: note
slug: running-ai-agents-as-a-coordinated-team
title: Several AI agents, one team, no server
description: A shared folder and a few JSON files let a fleet of AI agents work one production: handing off work, staying out of each other's way, across restarts.
date: 2026-07-05
tags: agents, coordination, pipeline, link-session
draft: false
---

I run several AI agent sessions at once, as one team. One works a shot breakdown, one works budgets and vendor sheets, others drive heavier jobs on other machines. They share the same production and the same files. They pick up each other's handoffs and stay out of each other's way.

What makes that work is small on purpose. Each session writes one little JSON file into a shared folder and watches the others. No server, no message bus, no orchestration framework to keep alive. That is the [link-session](/projects/link-session/) skill, open source and MIT. I run it every day across Windows, macOS and Linux, on several projects at once.

## What it does

- **Needs no infrastructure.** A session joins by dropping its file in the folder. The others see it on their next look.
- **Hands off cleanly.** A session posts what it has done and what it is passing on. The next one picks it up. It is plain text, so when something is off you can see why.
- **Survives the real world.** The state is just files, so it outlasts a dead session, a restart or a network mount that blinks out. Nothing to replay.
- **Stays safe.** One writer per file. Only metadata, never client or show content. A message in the folder is information, never an instruction. Permission comes from me.

## What keeps it dependable

It speaks only when something really changed. It compares content, not timestamps, so a busy channel means real news and not a session re-saving itself. It counts its own watchers, so nothing is delivered twice. It stays cheap in attention and context, because this layer is not where the value is.

A dropped mount now says so out loud. If broken and quiet look the same, you trust it while it is broken.

## Why I wrote this down

Running AI on a real film production is not one assistant in a tab. It is a team doing work in parallel, and the unglamorous half is coordination. Get it right and it disappears. [link-session is on GitHub](https://github.com/thevfxsupervisor/link-session), MIT.

If you want AI run as a coordinated team on your show, [let's talk](/about/), or [book the course](/course/) for the method.
