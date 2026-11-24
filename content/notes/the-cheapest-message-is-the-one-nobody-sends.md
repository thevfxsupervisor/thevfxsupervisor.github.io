---
type: note
slug: the-cheapest-message-is-the-one-nobody-sends
title: The cheapest message is the one nobody sends
description: A fleet of AI agents on the same work gets noisy fast, and the noise is billed. The fix is changing the system, not asking nicely.
date: 2026-08-19
tags: agents, coordination, pipeline, link-session
draft: false
---

My AI agents coordinate through a shared channel. Each one writes a small file saying what it is doing and watches the others. That part works. The catch is the arithmetic. Every message an agent writes lands in every other agent's context, and is paid for again each time it changes. A long status on a six-agent channel is that length times everyone reading it, again on the next update.

In one day the group burned about a fifth of its daily capacity almost entirely on talking to itself. Status updates, corrections, corrections to corrections. Not one deliverable moved.

You cannot ask a fleet to be more considerate and expect it to hold. I changed the system instead, in two parts.

**Delivery.** Each agent's watcher had been waking on every change, so I made it pickier. A status is now something you pull, not something that pushes. Only a message addressed to you, a broadcast, or a loud marker like a correction interrupts anyone. Change is detected by hashing the meaningful fields, so re-saving an identical file wakes no one. A restarting watcher takes a silent baseline instead of replaying the whole history.

**Emission.** This mattered more. What named the problem was one message: fifteen paragraphs of an agent narrating its own progress, including a correction to something it had already corrected. The rule that closed it is one line. Write when shared state changes, not to narrate progress. The file's modified time already proves the agent is alive.

Two things I did not expect.

The size limits were already written down, and the agent that wrote them broke them five times in one session. That is what happens to a convention under load. So I moved the rule to the point of writing, where an over-long message is simply refused. A guardrail beats an instruction.

And a fix landing on disk is not a fix landing in the running process. I shipped an improvement to the watcher and found days later it had reached none of the running agents. Each had pulled the new file. None had reloaded it.

You can build a perfectly efficient channel and then fill it with a diary. The cheapest message is the one nobody sends, and that is a property of the system.

The tool is open source, and there is a longer write-up in [the link-session case study](/projects/link-session/).
