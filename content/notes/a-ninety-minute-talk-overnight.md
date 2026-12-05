---
type: note
slug: a-ninety-minute-talk-overnight
title: A ninety-minute talk, turned into a content pack overnight
description: A founder presented his venture to me on a video call. By the next day he had a subtitled video, cleaned audio, four social clips and a fact-checked summary, for minutes of my own time.
date: 2026-12-03
tags: ai, post-production, pipeline
draft: false
---

Almost every recorded talk goes into a folder and stays there. Here is what one 90-minute recording became overnight, for minutes of my own time: a subtitled video of the whole talk, cleaned audio, four vertical clips with captions, a podcast and explainer media, and a summary checked against the slides.

A founder presented his venture to me over a video call. I had two recordings, and neither was right on its own. The screen recording had no sound. The audio was a phone voice memo that started 41 seconds after the screen recording did. So the first job was lining the two up from the files' own timestamps, then confirming the match on three moments where a slide changed as he spoke.

From there the pipeline ran overnight on one desktop. The AI part took about 40 minutes of wall time. The full-length video, his slides over his voice with English subtitles, was built in 22.6 minutes, and the clips came out at 1080 by 1920.

**Two things I would not skip.**

First, a second model checked the summary against the text of the slides. That check caught figures the summary had stated with full confidence and got wrong. A summary nobody checks is a rumour with a nice layout.

Second, I chose the audio by measurement, not by ear. I ran several clean-up methods and scored each with a speech recogniser's own confidence in the words. A plain noise filter and a broadcast-style chain scored 0.955, against 0.944 for the raw recording. The impressive-sounding generative enhancer scored 0.76 to 0.84, because it quietly rewrites words. So "sounds fuller" is not the same as "clearer".

The founder had the whole folder, view only, the next day.

**What I do not know.** I do not know what he did with the folder, or thought of it. "Studio quality" is my judgement; the clarity score is the measured part.

The process is now reusable rather than a one-off. Another team's AI assistant has it installed too, but has not done a full run yet.

The work this pipeline replaces is post-production work, the kind I have done for years. The difference is that now it happens while I sleep, and I spend my time checking the output instead of making it.

If you have recordings sitting in a folder, [contact me to discuss it](/work-with-me/).
