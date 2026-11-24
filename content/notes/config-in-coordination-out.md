---
type: note
slug: config-in-coordination-out
title: Drawing your agent fleet shows you what you got wrong
description: Two separate paths carry a rulebook into an AI agent's session, and confusing them is the mistake. What a working multi-agent fleet looks like, drawn.
date: 2026-09-19
tags: agents, coordination, pipeline, architecture
draft: false
---

I have written before about [the shared folder the agents coordinate through](/notes/running-ai-agents-as-a-coordinated-team/) and [keeping a long-running agent current with its own rules](/notes/keeping-a-long-running-ai-agent-in-sync/). This is both halves in one picture.

![A multi-agent fleet: a pull task keeps every clone current, one shared config directory feeds every seat on a box, and each seat also has its own clone, cursor and hook. On the right, the seats coordinate through four separate channel surfaces.](/static/fleet-architecture.html)

## My first drawing was wrong

I drew the shared config, the installed commands and the rulebook imports as one arrow into one agent. That says one agent is the hub and the other ten hang off it. The label said "every seat". The shape said "this seat". When a label and a shape disagree, people believe the shape. It is the difference between a peer system and a star.

## Two layers

Git moves files onto the disk on a schedule. That is the easy part.

Getting those files into a running agent's head happens by two different routes:

- **Per box.** One config directory holds the rulebook imports, the installed commands and the shared skill. Every agent on that machine reads the same files at session start. If one agent edits those import lines, every other agent on the box loses its rulebook and nothing tells them.
- **Per agent.** Its own clone, its own read-cursor, its own hook. This tracks what that agent has and has not read.

A pulled clone is not a rule anyone has read.

One sharp edge: my delta checker compares an agent's cursor to its clone's local head and never fetches. A clone nobody pulls never moves, so it says "nothing new" forever while it falls behind. It is not a staleness check.

## A shared channel name is not a shared surface

There are four channel surfaces across three stores. One GPU machine cannot mount the main shared drive at all. The always-on box cannot see the company store. Exactly one machine mounts both, so it is quietly the only relay in the system.

A request that lands where the recipient cannot reach looks, from the sender's side, like a busy colleague.

## If you are building this

Draw it, then have someone else read the drawing back to you without your commentary. Mine had three quiet errors: the one-arrow hub, a machine connected to a drive it cannot mount, and a "channel" with eight arrows in and none out.

The diagram is not the system. It is a claim about the system, so test it.

The same idea in a production pipeline: [every gate is a person](/notes/every-gate-is-a-person/), on why nothing in [SignalBox](/projects/signalbox/) ever self-approves.
