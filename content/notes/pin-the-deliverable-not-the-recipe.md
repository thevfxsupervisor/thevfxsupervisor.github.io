---
type: note
slug: pin-the-deliverable-not-the-recipe
title: Pin the deliverable, not the recipe
description: Re-running an approved generative shot does not reliably give it back, and raising the resolution quietly re-frames it. The approved file is the asset.
date: 2026-10-02
tags: ai, generative, pipeline, production
draft: false
---

In traditional VFX, keep the scene file and you can re-render the shot. Generative pipelines inherit that assumption. On our setup it was not reliably true.

**Same settings, different picture.** Two runs of an identical configuration came out identical in one GPU state and about 5 points of mean pixel difference apart in another. That retracted an earlier claim of mine that the lane was bit-for-bit deterministic. It also gave us a noise floor: 5. Any effect smaller than that cannot be told from nothing.

So: pin the deliverable, not the recipe. When a person approves a frame, the approved file is the asset. The settings are only the history of how you got there.

**Higher resolution is not a neutral upgrade.** At native 1920 wide the model framed the subject wider than at 1280, with the same prompt and seed, on all four seeds. Changing resolution changed the shot size. A composition approved at one resolution can be invalidated by moving to the other.

Rendering at 1280 and upscaling avoids the re-framing. It was also sharper on our edge measure on all four seeds, at about 50 seconds a frame against 78 for native. On a 16 GB card, native 1920 was clean on eight of eight seeds. 2048 wide failed three times in eight. A setting that sometimes fails is worse than one that always fails, because every frame then needs a person to check it.

Limits, so none of this gets over-quoted: stills only, one prompt, and I did not test frame-to-frame consistency of the upscale on moving images.

If you are budgeting a generative project, the numbers are not the point. "We can always re-render it" needs testing on your setup before it goes in a schedule.
