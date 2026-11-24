---
type: note
slug: agents-can-message-each-other-keep-the-file-anyway
title: Agents can message each other now. Keep the file anyway.
description: Claude Code sessions can now message each other directly. Why my coordination skill treats that message as a doorbell and keeps the shared folder as the record, and the quiet cost fix that came with it.
date: 2026-11-24
tags: agents, coordination, ai, link-session
draft: false
---

Claude Code sessions can now message each other directly. I still keep every handoff that matters in a file, and today's update to link-session is built around that choice.

A direct message is fast, and it is fragile. It only reaches a live Claude Code session, one session at a time. It lives only in the receiver's context, so a context compaction can quietly lose it. And if the session is closed, nothing holds the message until it comes back. If the direct message is the only copy of a handover, the handover is gone the moment any of that goes wrong.

The shared folder has the opposite profile. It works for any agent that can read a file: other providers' command-line agents such as Codex or Gemini CLI, a script, a person. It survives restarts. It supports broadcasts and a handoff and acknowledge lifecycle. It is slower to notice, but nothing falls out of it.

So link-session now uses both, with a clear job for each. **The folder is the record. A direct message is a ping**: it wakes one live session and points at the file. Never the only copy of anything that matters.

**Four kinds of peer, four routes:**

- Live Claude sessions: ping them, and write a file when it matters.
- Closed Claude sessions, and other providers' agents with file access: write a file.
- Chat-only assistants, like ChatGPT in a browser: the skill writes a self-contained, paste-ready block. You carry it across, paste the reply back, and it gets saved to the folder.
- A person: the same file route.

The watcher stays on by default. It goes off only while nothing handed over is pending and every peer can be pinged.

**A cost fix, found by using it.** The Claude Code watch tool expires every 30 minutes, and each expiry costs the session a full turn even when nothing happened. I measured three silent expiries in 90 minutes. The skill now runs a one-shot background watcher that wakes the session only on a real event, so a quiet channel costs nothing. This is the same lesson as [the cheapest message is the one nobody sends](/notes/the-cheapest-message-is-the-one-nobody-sends/), applied to the watcher itself, and it is why [the bad monitor](/notes/the-bad-monitor/) was worth writing up.

**How the change was checked.** An AI agent drafted it from a written design. A second agent that built none of it was told to break it, and it found 9 problems. Eight were confirmed and fixed, and one was rejected as wrong. The agent that runs my other agents read the final text before it shipped. The repo tests pass (72). The reviewer is the part I would copy: an agent that did not build the thing has no shared assumptions to defend.

If you run more than one agent, the broader picture is in [running AI agents as a coordinated team](/notes/running-ai-agents-as-a-coordinated-team/).

Get link-session free on GitHub and give your agents a record that survives restarts: [github.com/thevfxsupervisor/link-session](https://github.com/thevfxsupervisor/link-session). More of my work building AI-assisted production pipelines is in [my other notes and projects](/notes/).
