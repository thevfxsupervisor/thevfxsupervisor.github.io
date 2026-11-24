---
type: note
slug: selling-stuff-with-an-agent
title: My agent sold my old furniture and saved me more than 50 hours
description: Ten days, two marketplaces, 96 listings and about 290 buyer messages, all handled by an AI agent. What it did, what I kept, and where it went wrong.
date: 2026-10-30
tags: agents, ai
draft: false
---

I had a room full of furniture and gear to sell. That is normally a week of evenings, and the same five questions in Danish over and over. This time I gave the whole loop to the AI agent I already use for everything else, and got on with my job.

Over ten days it created 96 listings (78 on a Danish marketplace site, 18 on Facebook Marketplace), made 119 edits, sent about 290 messages to buyers and saw about 35 pickups through to the end. I count fifteen minutes to write a listing in Danish, five to edit one and five to answer a buyer properly. That is more than 50 hours I did not spend. It is an estimate from the log, not a stopwatch.

**What it did.** It wrote and posted the listings in Danish, watched both inboxes all day, and only brought me what needed a decision. It answered the routine questions itself and kept one list of who was promised what. It also spotted the scam pattern, the "still available?" message that turns into a courier pitch.

**What I kept.** Every price and every accepted offer. The agent could propose and track, never decide. A person had to be there for each handover.

The replies went out under my name, written by the agent under rules I set. Buyers were not told, and none asked.

**The trap that would have burned me.** Chrome's translator rewrote a buyer's initials into an unrelated word inside the inbox, and it translates first names too. Match buyers by what is on screen and a reply will eventually go to the wrong person. Match the conversation by its own ID and take names from the raw email.

**Mistakes.** A desk promised to a paying buyer was handed to someone else at pickup. We caught it that evening and the first buyer got an apology and an alternative. A price was cut on something already sold. All of it is now a rule. I would rather know than read a tidy report that hides it.

Late on, I had it post free listings for cheap items that had not moved. Within about two hours, seven had someone lined up to take them.

I have put the playbook and the inbox-watching scripts on GitHub, free to use: [marketplace-agent](https://github.com/thevfxsupervisor/marketplace-agent). If you have a garage, a studio or a storeroom to clear, point your own agent at it.
