---
type: note
slug: every-gate-is-a-person
title: Every gate is a person, and that is the product
description: A generative video pipeline where the tracker is the state machine, a deterministic check can only refuse, and nothing approves itself.
date: 2026-09-19
tags: ai, pipeline, production, generative, signalbox
draft: false
---

Most pipelines around a generative model either skip review and ship whatever comes out, or bolt on an admin tool nobody on the production ever opens. [SignalBox](/projects/signalbox/) does neither. The tool the production already lives in, the tracker, is the trigger and the record.

![SignalBox architecture: an operator writes a note and sets a status, a standing service polls the tracker and runs twelve watchers, automatic steps compose and generate, and results publish back as versions awaiting a person.](/static/signalbox-architecture.html)

**The tracker is the state machine.** There is no queue and no job file. Every arrow in the picture reads or writes a field in the tracker. The service polls it and publishes results back as versions.
**A deterministic check can only refuse.** The check in the middle of the diagram can park the work and say why. It cannot pass anything. Approval only comes from a person, at a gate above it. A check that can approve will eventually approve something wrong, and then the automation has signed off on itself.

This replaced a vision model doing quality control. That model measured 38% pass on panels that were correct, because attribute checklists confuse identity with pose, and a legitimate close-up crops something out of frame. I switched it off rather than tuning it. What replaced it compares against a reference instead of asking a model for an opinion. It is the same discipline a VFX pipeline applies to every other automated step.

**The expensive step re-reads the approval.** One step costs real GPU time. It does not trust the link it was handed. It goes back to the tracker, re-reads the approval, and refuses before spending anything if it is not a real one.

**Provenance reports, it does not block.** The stored record of what was sent for a shot is compared against what the model actually received. A mismatch is posted as a note on the version, where a human will see it. It does not throw away a rendered frame. And the record is written by the code that did the sending, because "the record says we sent it" is not evidence that it was sent.

Every automatic step is automatic. Every gate is a person. The gates are not friction left over from a system that could not be fully automated. The record of who passed which one is what a production is paying for.

The code is [public, MIT](https://github.com/thevfxsupervisor/signalbox), including notes on what each decision cost. The team of agents that built it runs on the same principle, drawn out in [config in, coordination out](/notes/config-in-coordination-out/).
