---
title: "Qwen4 Re-Ran the Shinkansen Test and Aced It By Ignoring the Rules"
date: 2026-12-04
description: "Last month's local models scored 100 on my render harness and still looked like PS1 demos. Qwen4 skipped the harness contract entirely and built a floating island station in sakura season anyway."
tags: ["ai", "local-llm", "benchmarks", "ai-assisted"]
revisions: 5
---

> **Revision counter:** I asked AI to fix this post **5 times** before it got the details right. Peak AI experience.

Last month I [made local models build a Shinkansen](/blog/local-model-benchmark-shinkansen/) before trusting them. Two quants of the same ~70 GB model, one harness, one prompt: Three.js, sakura season, Mount Fuji, must expose `render-ok` and the scene on `window` so a headless probe can verify the picture. Both scored 100. Both frames looked, and I quote my past self, "like a PS1 demo."

Then I put Qwen4 on the same assignment. One file. Three.js from CDN. That's it.

## What It Built

A floating island. Rounded grass slab on top, two stacked inverted dirt pyramids hanging underneath it like a snow globe someone dropped. Mini Mount Fuji planted at the back, built as a lathe with a wobbly vertex-colored snowline, sliced flat at the island edge by a clipping plane — with `DoubleSide` material so the cut shows solid interior instead of a hole. It thought about the hole.

The Shinkansen is a two-car consist: an engine with a bezier-curved nose, and a proper trailer with a row of little windows and passenger doors between them. A blue stripe wraps the nose curve instead of floating beside it. Round headlights, roof pods, a pantograph nub reaching for a contact wire with sag calculated per span. The harness prompt never mentioned pantographs. Nobody asked.

Then the set dressing: a station house with a gable roof, glowing windows, a clock above the door, and a canvas-painted sign reading ふじえき / FUJI STA. Lamp posts. A bench. Instanced sakura trees with per-instance blossom colors, placed by a seeded RNG so the scene is deterministic. A hundred instanced petals fluttering down on sine-driven physics, recycled at the treetops. ACES tone mapping, soft shadows, clouds orbiting the island. An auto-rotating camera, like a model railroad display you can't stop looking at.

![Qwen4 render](/images/bench-qwen4.png)
*Qwen4: "Mini Fuji Station." No harness flags, no probe score. Just the picture.*

For reference, here's what last month's "score 100" runs looked like:

![IQ3_XXS render](/images/bench-iq3-xxs.png)
*IQ3_XXS, November: 148 meshes, technically perfect.*

![Q2_0 render](/images/bench-q2-0.png)
*Q2_0, November: 226 meshes, 6,629 distinct colors, visually flat.*

## The Only Test That Matters

Qwen4 set none of the old harness flags. No `render-ok`, no `window.scene`, none of the paperwork the probe needed. And that doesn't matter, because the paperwork was never the point. The old harness measured boxes: flag present, camera pointed the right way, enough distinct colors to not be a black frame. Q2_0 checked every box last month and still rendered 6,629 colors at luminance 82 — technically correct, visually flat.

The only test is how it looks. Open the page, see the train, see Fuji, see the petals falling. That's the benchmark. Qwen4 passes it the same way it passes everything else: by not needing a test.

The station is called Fuji Station. The train is parked. The petals keep falling in a loop, forever, whether anyone's watching or not. Honestly, same energy as me at 3am.

The mood track demanded a companion piece: a simple recreate of a night room from the film — futon, standing fan, balcony open to the city lights, hat left on the floor. The train is parked. The room is already tidied up.

![Only Yesterday night room](/images/omohide-night-room.png)
*おもちでぽろぽろ — a little diorama of the Only Yesterday night room.*

---

*Mood:*

<iframe style="border-radius:12px" src="https://open.spotify.com/embed/track/0qwIyzd41tSCD8q3yGB9WH?utm_source=generator&theme=0" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>