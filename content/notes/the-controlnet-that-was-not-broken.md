---
type: note
slug: the-controlnet-that-was-not-broken
title: The ControlNet that did nothing, until I tried the sibling model
description: A depth control that did nothing on one model worked strongly on its sibling. Why model family is not a detail, and why a test only means something when the signals disagree.
date: 2026-09-23
tags: ai, generative, research, method
draft: false
---

I wanted to steer the camera in a generated image with a depth map. Same room, new angle. A depth ControlNet is the usual tool, so I wired one in and measured it.

On the image-edit model we were using, it did nothing. At strength 0.8 it moved the picture by about 3 points of mean pixel difference. Re-running an identical setup on that machine could move it by 5 on its own, so 3 was noise. Strength 0.4 gave roughly the same number. No dose response, no effect.

Another route through the same model moved the picture a lot, 35 points. It looked like success until I saw what had moved. It had read the depth map as content and added a doorway. That is content, not camera.

So the first lesson: **a big effect in the wrong dimension is worse than no effect.** Measure which axis moved, not just how much.

The easy conclusion was "ControlNet does not work here, move on." Wrong. The edit model and the base model share a name and a family, and they are not the same thing. On the base model the same file scored nearly 50 against that noise floor of 5, with a clear dose response.

What made it believable was how I built the test. The prompt asked for the opposite framing to the one the depth map described. If they had agreed, a matching picture would prove nothing, because either could have produced it. With them in conflict, the camera followed the depth map against the text. **Make your signals disagree, or you cannot tell adherence from coincidence.**

Two limits. It was one sample per strength, so this is a strong direction, not a law. And moving the camera is not the same as keeping the room: a later test showed palette held across cameras while the position of features drifted.

Most AI production work is not getting a model to do something once. It is knowing, with evidence, why it did not, before you throw the tool away.
