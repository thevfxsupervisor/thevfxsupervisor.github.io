---
type: note
slug: how-a-one-person-vfx-department-orchestrates-ai
title: Automate the mechanical half, keep the judgment half
description: How I brief an AI assistant with guardrails on a live production, as a one-person VFX department.
date: 2026-07-13
tags: pipeline, ai, production
draft: false
---

With one person and a schedule, the question is not whether to use an AI assistant. It is where to let it run unattended and where to keep my hand on the wheel.

A film's shot breakdown splits into two kinds of work.

The mechanical half is detecting where the cuts are, reading a burned-in slate, uploading a thumbnail, formatting a row in a spreadsheet. Once the rules are right, none of it needs me. An assistant or a small offline model does it tirelessly.

The judgment half is different. Is a shot that vanished between cuts a real drop, or a protected shot that never had a slate? Are two similar shots the same setup re-labelled, or two different takes? Which row in the master breakdown does a drifted shot code belong to? That is the supervisor's eye, built from doing the job. It does not delegate cleanly.

So I automate the first half completely. I build the second as narrow, well-briefed tasks with explicit guardrails, never one open-ended "figure it out". [Breakdown Studio](/projects/breakdown-studio/)'s own pipeline is the example.

**The brief.** My assistant opens every session already knowing the rules: what identity means here (a slate, never a timecode), what counts as a protected shot, what may touch the master file. The brief travels with the project, so the fifth session behaves like the first.

**The guardrails.** They matter more than the intelligence. "Nothing writes to the master without a human sign-off" turns a fast, occasionally wrong assistant into a safe one. "Protected shots never auto-omit" catches the mistake that would have quietly cost real shots off a budget. The assistant stages the change and shows its work. The sign-off stays with the person whose name is on the delivery.

**The memory.** A decision made once, this shot is intentionally slate-less, this pair always merges, should not be argued again at every re-cut. I record it against something stable, a slate identity rather than a timecode that moves with the picture. Each new cut then surfaces only what changed.

Automate hard, brief narrowly, gate the writes, and give the system a memory that respects how a cut evolves.
