---
layout: mypost
title: "DRAM Detective · Case File 4.2: Training Passed, System Still Hangs"
categories: [DDR5, Training]
lang: en
---

A new BIOS release went out, and the host-side team reported the machine starting to hang — not an occasional freeze, but repeated hangs every time the tests ran.

They said it only happened after the new BIOS, never before. Sitting at home, the blame falls from the sky.

Pull the log first — the memory training actually finished clean, tidy, not a single error line. Don't rush to defend, and don't rush to confess. Veterans know: training passed doesn't mean nothing's wrong. It's only the first layer, and there's plenty it can't catch.

## One — Training is only the first layer

Whether the memory is actually good takes three passes:

| layer | does | what it can't catch |
| --- | --- | --- |
| **memory training** | calibrates timing, voltage, equalization | bad cells, worst-case patterns, a changed environment |
| **margin test** | measures margin | actual errors, worst-case patterns, a changed environment |
| **real load / tests** | real traffic, long duration | — |

Training is sampling-and-calibrating, not a full address sweep; and it runs in the conditions of that one boot moment, not the conditions of running for hours. So "training passed" only holds under that condition — change the condition, and it no longer counts.

## Two — Four steps, don't rush

### First, regression — but the software can't roll back

First instinct is regression: roll back to the old BIOS and see if it's still there. The host side said "it happened before too" — I don't quite buy it, if it really happened before you'd have come knocking long ago. And it turns out their host software has no version control, so they can't roll back.

### Second, bisect — take the hardware out of the equation

Bisect it. SODIMM reproduces easily, UDIMM doesn't; swap the DIMM, swap the board, it still shows up. Nothing to do with the board, nothing to do with the DIMM — the hardware side is cleared.

### Third, ask for conditions — and get a sentence that matters

"Under what conditions does it always reproduce?" — Always under high temperature, not at all at room temperature.

A clue. Then the host side added, almost as an aside: "we ran high-temperature tests before, no problem." I didn't pay attention at the time — later I realized that sentence was the key to the whole case.

### Fourth, hold back — don't run your mouth

I hadn't touched the timing lately, and I didn't think it was a BIOS change. But the last case, I insisted "the BIOS is fine" and got my face slapped by a single config value — not changing code ≠ not my problem, a config value is part of the BIOS too. This time I learned: no conclusions, make them test more, let the facts talk.

## Three — Hard evidence: numbers don't lie

The turning point came almost by accident. Digging into the failing board's log, I saw 18 cores all throwing #MC (Machine-Check) within 0.1 seconds. This isn't a soft hang — the CPU itself detected a hardware error. All that "is the software stuck" guessing ended right there.

Scroll further, and a number jumps out: the DIMM temperature, 90 degrees.

A normal board tops out at 50-60 degrees. Put 90 on the table, and the host side and the testers both stopped talking.

One last step: why did high-temperature tests pass before? Ask again, and the answer is almost infuriatingly simple — before, the initial temperature only reached 30 degrees; this time they started the board at 50 degrees, and by the end of the test it shot up to 90. Set the initial temperature back to 30, and the world went quiet.

## The root cause isn't the BIOS — it's that thermometer

One truth: the root cause isn't the BIOS, it's the test's initial temperature going from 30 to 50 degrees.

50 to start → 90 during the test → the DIMM can't take it → Machine-Check → hang. One chain, every link lines up. And "it only happened after the new BIOS" now makes sense too: what changed wasn't the BIOS, it was the test conditions that day.

This loops right back to the start: margin is a thing of the weather. The little bit of margin training measured at low temperature gets eaten clean once the temperature rises. The same bit, rock-steady when cool, drifts and flips at 90 degrees. So "training passed" is a low-temperature pass — change the temperature and it doesn't count. Temperature is the harshest condition eating margin.

### What this case teaches

- Don't treat "training passed" as a free pass. It only holds under that one condition; change temperature, pattern, or load, and it's gone.
- Bisect the hardware out first, then go find hard evidence. 90 degrees against 50-60 — one number, and the whole room shuts up.
- Don't run to conclusions, let the facts talk. I'd been slapped in the face last time; this time I held back, tested more, asked more, and turned the case on a temperature reading.
