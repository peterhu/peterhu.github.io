---
layout: mypost
title: "DRAM Detective · Case File 4.1: Three False Culprits, One Register Value"
categories: [DDR5, Training]
lang: en
---

Boot is normal, training passes all green, the margin test reads a healthy eye. Then Memtest86 runs and throws 200+ errors at you.

Training all green, but it flips over the moment you actually run it. This is the most maddening kind of case — anyone would panic. Training measures the *static eye*; running hits the *worst-case pattern*. They're not the same thing. Training all passed does not mean nothing is wrong.

## One — Three misjudgments, led around by the symptoms

The first reflex when something breaks is to find who's at fault. In this case we went looking three times, got the wrong guy all three times, and each one looked more real than the last.

### Misjudgment 1: a duty-cycle warning → "the duty cycle is off"

The log holds a duty-cycle correction warning that looks too much like a clue:

```text
DCC Iteration Exceeded / DCCDelta 256
```

But flip through other boards' logs — every board has this warning (`OrderIndex 3 Min 0` is the fixed pattern of an unused correction step). It has nothing to do with these 200 errors.

### Misjudgment 2: a tight byte lane → "a weak board-level lane"

Check the margin test, and one byte lane looks tight across configurations. This one looks even more real:

```text
failing lanes B03 / B15 / B08: margin 95~104% (normal)
the one tight lane B24: 76% (not even in the failing list)
```

The tight lane isn't in the failing list. And the lane-to-pin mapping makes it more embarrassing: B24 lands on DRAM bit 30, while the failing lane lands on U0's DQ3 (DRAM bit 3 → CPU lane 7) — not the same wire.

### Misjudgment 3: the tester's word → "bad DIMM"

The failing lanes' margin reads normal, and we're stuck. Then the tester adds a word — swears this is a low-quality stick. Eyewitness plus evidence, almost airtight, right?

Then the tester flips: this stick tested fine elsewhere. The duty-cycle warning is noise, the margin test is a false match, the tester's mouth lies — three symptoms, not one root cause. Played by the clues three times in a row!

## Two — Bisection plus cross-check, pin the blame on the board

Guessing is over. Time for the two knives from Case File 4.0:

- **Bisection (swap)**: a good stick (verified OK elsewhere) plugged into this board still fails.
- **Cross-check**: two DIMMs fail on the **same chip, same bit**.

A good stick still fails, and two sticks fail in the same place — the sticks are innocent, the board can't escape. The tester's "bad DIMM" claim is dead here.

The 200 errors in the error-address file are the hard evidence:

```text
U4 @ bit3 (0x08)   91 errors   ECC CB3
U0 @ bit3 (0x08)   73 errors   data DQ3
U1 @ bit15/8       18 errors   data
U5 @ bit15/8       18 errors   data
— both slots A and B, the same chip + the same bit
```

Same chip, same bit, on two sticks and two slots. That's the signature of a shared board-level trace — a stick failing on its own wouldn't fail this neatly.

## Three — The real culprit: one register value

The blame is pinned on the board, and the atmosphere heats up — time to knock on the hardware team's door, right? Not so fast. I still dug myself a deeper hole here.

**I insisted the BIOS was fine, with reasons that each sounded harder than the last**: three boards were good, only this one failed; we never touched the memory-training code; rolling back to the old version shows the same symptom. Three reasons stacked up, and I grew more and more sure it had nothing to do with me.

(Only later did I see it — anchoring effect: anchored on "the BIOS is fine", only picking evidence that agrees.) But in the end, the BIOS still had to change one timing.

Memtest86's failing test is Test 4, a **read-heavy** pattern. What do read-heavy patterns fear most? A read-to-read turnaround that's too tight. We turned the related timings one by one, and finally found: relax one read-to-read gap, and the problem vanishes. Not the routing, not the impedance — one register value I hadn't set.

The root cause closes onto a **read-to-read turnaround gap**: the gap between reads in different bank groups was only 8, too tight. A read-heavy pattern like Test 4 presses on it, the reads don't have time to turn around, and the data bleeds together. Relax it to 18 and it's fine.

200 errors, a screen full of warnings, three rounds of misjudgment — the real culprit is this one unset register value.

## Four — Symptom vs root cause: don't take the symptom for the culprit

Looking back, this case plays the symptom-vs-root-cause separation hard:

- **Symptoms** (three): the duty-cycle warning, the tight byte lane, the tester's word. All phenomena, all false culprits.
- **Root cause** (one): the read-to-read turnaround gap left unset.

Finding it still takes understanding the principle: know that read-heavy patterns fear a tight turnaround, and you can work from "Test 4 throws 200 errors" all the way to "is the read-to-read gap too tight". Without that, you get led around by three false culprits and slapped the whole way.

And one more layer worth remembering: the root cause is at the **strategy layer** — a tunable register value, not a broken mechanism in the hardware. The hardware eye-scan is fine; what broke is a knob in the strategy layer that nobody turned. Diagnosis, put plainly, is sinking from a pile of upper-level symptoms down to that one unpaired knob.

So don't take the symptom for the root cause — understand the principle, and you'll dig down to the real one.
