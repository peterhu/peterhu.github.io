---
layout: mypost
title: "DRAM Detective · Case File 3.4: The Wobbling Doors"
categories: [DDR5, Training]
lang: en
---

Jitter is the door wobbling: a signal's edge isn't nailed to one instant — it arrives early one time, late the next. The eye is the passage between two doors, and the more the doors wobble, the narrower the window you can safely sample through, the smaller the margin, the harder training gets. Unlike 3.3's loss: loss closes the eye, jitter shrinks it — the eye is still open, just narrower and harder to sample.

<iframe src="/animations/the-wobbling-doors.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="The wobbling doors — jitter and the eye margin"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-wobbling-doors.html">open full screen ↗</a></p>

## One — jitter is the edge wobbling

Every bit's edge (the instant it flips 0→1 or 1→0) isn't fixed at one point; it wobbles back and forth, early this time, late the next. That wobble is jitter.

The spec names it **tDQSCKi** (the jitter window) — how far the DQS edge can wobble, 0.410~0.490 tCK per JESD79-5.

### The doors wobble, the passage narrows

The eye is the passage between two doors (the safe time window between the rising and falling edges), and margin is the width of that passage — how much error you can tolerate.

The left door is the rising edge (0→1), the right door is the falling edge (1→0). Jitter doesn't close the doors — it leaves them open but wobbling.

```text
no jitter: the two doors stand firm
  left door     right door
     │             │
     │  ←passage→  │    ← wide passage, walk anywhere
     │             │

with jitter: the two doors are open but wobbling
  left wobbles  right wobbles
     ╱│           │╲
      │ ←passage→ │    ← wherever a door wobbles, the passage shrinks
       ╲           ╱
```

The more they wobble, the further the left door leans right and the right door leans left — the safe passage neither door reaches gets squeezed. "Bad signal quality → hard training" is physically just that.

### Measure it with total jitter TJ

| grade | total jitter TJ | verdict |
| --- | --- | --- |
| good | < 0.2 UI (< 36 ps) | eye roomy |
| fair | 0.2~0.3 UI (36~54 ps) | acceptable |
| danger | > 0.3 UI (> 54 ps) | eye too small |

(DDR5-5600: 1 UI = 178.6 ps)

### Where the jitter comes from

| source | what it is | jitter character | who fixes it |
| --- | --- | --- | --- |
| PLL/DLL phase noise | the clock source's own noise (crystal + VCO/divider) | random + deterministic, mostly low-freq | tracking (loop filters the lows) |
| crosstalk (3.2) | neighboring-line coupling | pattern-dependent deterministic jitter | DXC |
| ISI (3.3) | high-frequency loss tail | pattern-dependent deterministic jitter | CTLE/DFE |
| power noise (3.5 PDN) | voltage ripple, ground bounce | low-freq (slow drift) + high-freq | tracking + decoupling caps |
| thermal noise | device thermal noise | pure random (RJ) | ride it out with margin |

There's no fixed ratio for who contributes how much — the spec only gives the total window tDQSCKi (0.410~0.490 tCK), it doesn't split the sources. But you can guess who dominates from the system:

| system trait | who dominates jitter |
| --- | --- |
| high speed, dense traces | crosstalk |
| long traces, lossy board | ISI |
| poor power design | power noise |
| poor clock source | PLL phase noise |

To actually check: split DJ/RJ on the eye (two humps = deterministic, Gaussian = random), look at where the peaks sit in the spectrum (low freq = power or PLL, high freq = crosstalk or ISI), then quantify with S-parameters (SCD for crosstalk, S21 for insertion loss).

## Two — track the lows, ride out the highs with margin

- PLL/DLL locks out the low-frequency jitter (power noise, slow drift).
- Rx Jitter Cancellation is a dedicated jitter-removal training that pushes the eye open a bit.
- High-frequency random jitter (RJ) can't be fixed — go back and check the power and clock source, that's where it comes from.

### How Rx Jitter Cancellation roughly works

To be clear up front: this is the industry's common approach; Intel MRC's implementation is in BHS and not yet dug up, so this is designer-perspective inference.

Roughly three moves:

1. **Jitter tracking**: PLL/DLL watches the low-frequency jitter (power noise, slow drift) and lets the sampling clock follow the edge, canceling the low-frequency part. Tracking bandwidth is the boundary: lows get followed, highs can't keep up, they ride out with margin.
2. **Sampling-point centering**: training measures the jitter distribution and puts the sampling point at the jitter center, not the eye's geometric center, leaving slack on both sides.
3. **Deterministic-jitter cancellation**: crosstalk goes to DXC, ISI to CTLE/DFE, power gets filtered.

The core is one line: track the lows, ride out the highs with margin. Random jitter can't be removed — only track the lows, tolerate the highs.

#### Move 1 on the circuit: PLL jitter tracking

```text
input clock (jittery) → [phase detector] → [charge pump + loop filter RC] → [VCO] → output clock (tracked)
                          ↑                                                    │
                          └────────────────── divider ÷N ←─────────────────────┘
```

The phase detector compares the input clock's phase with the VCO's output and spits out a phase error; the loop filter is an RC low-pass that lets the error's low-frequency jitter (slow changes) through and filters the high-frequency jitter (fast changes) out; the VCO adjusts its frequency by the filtered error, so the output clock only follows the low-frequency part of the wobble.

The key knob is the loop bandwidth, i.e. the RC time constant: a big capacitor tracks the slow ones, a small capacitor tracks the fast ones. How fast a wobble you can track is fixed by choosing RC at circuit design time.

A car-following analogy: the phase detector watches the gap to the car ahead, the loop filter judges whether it's temporary or lasting (the car speeding up is lasting — follow; a bump is temporary — ignore), and the VCO only steps on the gas for slow changes.

### Shrinking and closing aren't the same thing

| | high-frequency loss (3.3) | jitter (3.4) |
| --- | --- | --- |
| what it does to the eye | closes it (highs gone) | shrinks it (margin smaller) |
| essence | attenuation (signal weakened) | wobble (edge unstable) |
| fixable? | only boostable (CTLE), can't get it back | lock the lows, compensate to push it open |

Loss closes the eye, jitter shrinks it. Closed you can't get back; shrunk you can still push open a bit with locking and compensation. The more the doors wobble, the narrower the passage, the harder to sample.

## The takeaway

**Loss closes the eye, jitter shrinks it — closed you can't get back, shrunk you can still push open a little. The more the doors wobble, the narrower the passage, the harder to sample.**
