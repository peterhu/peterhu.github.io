---
layout: mypost
title: "DRAM Detective · Case File 4.3: It's Always That One"
categories: [DDR5, Training]
lang: en
---

A stick had been working fine on this machine the whole time. After being plugged and unplugged a few times, it started failing training intermittently — four boots, the first three failed, the fourth passed, and the three failed feedbacks were all different. Split the feedback into bits, and the pin that shows up every time is the culprit.

<iframe src="/animations/its-always-that-one.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="It's always that one — intermittent failure, split the bits"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/its-always-that-one.html">open full screen ↗</a></p>

## One — First cut: solid-dead or flaky

This kind of bug is the most annoying — it doesn't fail every time, it fails by luck. Four boots, the first three failed, the fourth passed, and the three failed feedbacks were all different:

```text
Run1:  Feedback = 0x90 / 0x81
Run3:  Feedback = 0xC0
Run4:  passed
```

But "sometimes good, sometimes bad" already tells you a lot on its own. First cut, tell apart the dead-from-welded and the flaky:

- **Hard short**: fails 100%, never recovers. A short is welded — this time it shorts, next time it shorts, the feedback is always the same.
- **Intermittent contact**: good one moment, bad the next, passes by luck.

Three fails and one pass is the latter — so a factory defect like a particle short is ruled out first.

### Find the pin that's always there

The three failed feedbacks look different, like a different error each time. Split them into bits and the pattern comes out:

```text
0x90 = 0x80 | 0x10  →  DQ7 + DQ4
0x81 = 0x80 | 0x01  →  DQ7 + DQ0
0xC0 = 0x80 | 0x40  →  DQ7 + DQ6
```

In all three, DQ7 (0x80) shows up every time; the other pin changes each run (DQ4 / DQ0 / DQ6). DQ7 is the one that's always there.

One detail not to get wrong: it's not DQ7 shorting to different neighbors. A short is fixed, it wouldn't change neighbors each run. The truth is DQ7 goes floating / loses contact, then gets pulled up by the neighboring pin that's flipping — so it always "shows up extra" in the feedback, while the other pin is the aggressor whose bit was being tested that run, which naturally changes each time.

The log line matches too: `More than one DQ pin toggled while looking for DQ7` — looking at DQ7 alone, but an extra pin is moving.

### Pass doesn't mean healthy

The fourth "pass" is actually a fake pass. Open its log: the swizzle says SUCCEEDED, but the lane map still hides a 255 (the unmappable sentinel value), and in the bit-swizzle feedback DQ7 appears twice while DQ5 is missing.

DQ7's contact is good one moment and bad the next — this time it was a mild flare-up: two tests flipped the same pin, not yet fatal. So don't stop at the FAILED / SUCCEEDED on-off switch; dig into the lane map and the per-bit feedback.

## Two — Nine times out of ten, this is a physical-layer problem

If someone says it's a training-algorithm problem, here's enough to shut the argument down.

Swizzle is the earliest step of the training sequence, and it does exactly one thing: work out which DQ pin on the CPU is physically wired to which DQ pin on the DRAM. It doesn't depend on timing, on the eye diagram, or on signal quality — it only needs each DQ pin to be able to flip on its own.

So if this step fails, it's a physical-layer thing — short, open, or bad contact. It has nothing to do with the training algorithm, and nothing to pin on signal-integrity margin either.

Add the fact that it worked fine before and only broke after repeated plugging, and the direction gets even clearer: not a bad particle, not a factory defect — it's worn gold fingers, or a loose socket.

Check in this order:

1. Wipe the gold fingers and reseat — if the wear is shallow it can recover.
2. Still failing, bisect by swapping the DIMM: fixed = worn fingers; still failing = socket contact problem.
3. Measure DQ7's impedance to ground / to neighbors with a multimeter — though the swap step already covers it.

A dead short hits every time; a live contact differs every time. Split the feedback into bits, and the pin that shows up in every run is the culprit.
