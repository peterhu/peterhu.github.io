---
layout: mypost
title: "DRAM Detective · Case File 3.1: Compare Height in the Elevator"
categories: [DDR5, Training]
lang: en
---

CK and DQS are two wires that are always opposite: when one goes high, the other goes low. The information lives in which one is higher — not in how far either wire sits above ground. Noise hits both wires at once, the receiver subtracts, and the noise is gone. That's the whole secret of differential signaling.

<iframe src="/animations/the-elevator-height-test.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="Compare height in the elevator — single-ended vs differential"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-elevator-height-test.html">open full screen ↗</a></p>

## One — what 0 and 1 look like on the wire

On the wire, 0 and 1 are just voltage: high is 1, low is 0.

- Single-ended: one wire, read its voltage against ground. 0 V is 0, 1.1 V is 1.
- Differential: two wires (CK_t / CK_c), always complementary — one high, the other low. The information is in the difference, not in either wire's voltage to ground.

The `_t` and `_c` in the names: `_t` is true, `_c` is complement. CK_t carries the original signal, CK_c carries its mirror. The driver is one signal source plus one inverter — the source drives CK_t, the inverter flips it onto CK_c. So CK_c is always the mirror of CK_t.

One goes high, the other goes low — never both high. Logic 1 is CK_t high and CK_c low (difference positive); logic 0 is CK_t low and CK_c high (difference negative). Two people comparing height can't both be taller — one is taller, the other is shorter by the same amount. That's the essence of differential.

### Three troubles with single-ended

1. **Can't tell noise from signal** — noise lands on the wire, and the receiver reading 1.1 V can't tell if it's a true 1.1 V, or 0.8 V of signal plus 0.3 V of noise. One wire, noise and signal mixed together, no way to separate them.
2. **The reference ground wobbles (ground bounce)** — single-ended judges high/low against GND, but at high frequency GND isn't a clean 0 V. When a pile of signals flip at once, the ground gets yanked up and down. The ruler itself is stretching while you measure.
3. **Big swing, slow edges** — you need a full 1.1 V swing to be readable, and a big swing means slow edges: frequency can't go up, power and radiation go up instead.

### Differential sidesteps all three with one trick: look at the difference

The receiver doesn't ask how high either wire is above ground — it only asks how far apart they are.

1. **Noise cancels (common-mode rejection)** — the two wires run side by side, equally close to the noise source, so noise lands on both at once and at the same amplitude. The receiver subtracts, and the equal noise is gone.
2. **The reference is built in, no GND needed** — the difference itself is the reference. GND can bounce all it wants; both wires get pushed or pulled together, and the difference doesn't move.
3. **Small swing, fast edges** — the two wires just need to pass each other to tell which is high, so a ±0.2 V swing is enough: faster, lower power, less radiation.
4. **The crossing is clean** — the instant the two complementary wires cross is very precise, which is exactly what you want as the sampling moment. This is what the clock cares about most.

### Why CK in particular can't get away with single-ended

CK is the global clock, the reference for every piece of timing. Its edge decides the sampling instant:

1. It flips fastest and most often, so a single-ended clock has the worst radiation and power — differential tames it.
2. Its edge must be the cleanest and most stable, and the differential crossing is naturally the cleanest point.
3. It travels the whole DIMM (the fly-by chain), picking up the most noise along the way — common-mode rejection is exactly what it needs.

DQS is differential for the same reason, except it's the doorbell for data.

## Two — how 0 and 1 actually get judged

Strictly speaking you don't read the size of the difference, you read the sign of `CK_t − CK_c` — who is higher:

| state | CK_t | CK_c | difference | verdict |
| --- | --- | --- | --- | --- |
| logic 1 | high | low | > 0 | 1 |
| logic 0 | low | high | < 0 | 0 |
| crossing | equal | equal | = 0 | the flip instant |

The differential receiver is at heart a comparator, asking one question: is CK_t higher or lower than CK_c? Even a 5 mV difference is enough — if CK_t is higher, it's a 1.

### Who actually gets sampled

The part that trips people up: CK's crossing is the clock edge, the "when to sample" instant. At that instant, the receiver looks at CA (command/address) and checks whether it's high or low.

CK's crossing shouts "now!", the receiver glances at CA and latches a 1 or a 0. CK itself is mid-flip at that moment — it isn't the thing being sampled, it just calls the beat.

### Why sample at the crossing, not at "1"

Sampling needs an instant, not a state.

- The clock's high level (logic 1) is a state that lasts half a cycle — a stretch of time, not a moment.
- The crossing (edge) is the moment — the two wires pass each other for a nanosecond.

"Sample while it's high" has an unanswerable question: the high level lasts a while, so which instant do you pick? It's undefined. The crossing is a precise instant — "now".

And the crossing is where the signal changes fastest, at maximum slope — the most precise place to define the moment, and the hardest for noise and jitter to push around (the faster a signal flips, the harder it is to shove the edge off).

DDR is also double-data-rate (samples on both rising and falling edges), so the edge is the sampling instant.

## Three — why DQ and CA don't get differential

It's not that data doesn't matter — it's the division of labor plus the cost. Differential's most direct price is doubling the wire count:

| signal | count | wires if differential |
| --- | --- | --- |
| clock CK | 2 pairs per channel | 4 wires (×2, no big deal) |
| data DQ | 64 bits per channel | 128 wires (×2, explosion) |
| command CA | 14+ lines | 28+ lines (×2, explosion) |

The clock is only a few wires, so doubling is cheap. DQ is 64 bits; doubled it's 128 — the DIMM pins double, the board can't route it. So differential only goes to the few-wire clock.

The deeper layer is what happens when something goes wrong:

- The clock is the ruler — it defines the sampling instant. If noise bends the ruler's edge, every bit is sampled wrong at once, none of them survive. The ruler must be the most accurate, so it's worth differential.
- Data is the content — the thing being sampled. A wrong bit is just that one bit, and ECC has its back. Single-ended is fine.

The ruler gets good materials; the cargo travels in plain packaging with insurance. Single-ended DQ/CA stays correct through three things:

- **Vref** — the single-ended reference for high/low. DDR training calibrates Vref specifically to give single-ended its built-in reference.
- **Training** — Read/Write Leveling and Timing Centering aim the sampling point at the center of the data eye.
- **ECC** — one wrong bit gets corrected (if the ruler is wrong, ECC can't save you either).

## Four — the clock architecture: what CK / WCK / DQS each do

### Who samples whom: CA looks at CK, DQ looks at DQS

| signal | sampled by | role |
| --- | --- | --- |
| CA (command/address) | CK (command clock) | the command's ruler |
| DQ (data) | DQS (data strobe) | the data's doorbell |

CA is latched on CK's edge (the "CK crossing → look at CA" from above), DQ is latched on DQS's edge.

Why doesn't data just use CK? It's called source-synchronous: DQS travels the same route as DQ, so their delay matches, and DQS's edge lines up precisely with the DQ data eye. CK takes the fly-by chain, a different route — by the time it loops around to the DQ receiver, the phase has drifted (different trace lengths). So data brings its own doorbell DQS instead of using the broadcast-room clock CK.

### CK and DQS: same source, different frequency (Gear 2)

| clock | frequency | direction | sent by |
| --- | --- | --- | --- |
| CK | half rate (Gear 2, half the data rate) | command | host |
| WCK | full rate (data rate) | write data | host |
| DQS | full rate (data rate) | read data | DRAM |

All three come from the same source, generated by one PLL from refclk, but at different frequencies: CK is half rate (Gear 2 — the "drop the CA clock to half speed for SI margin" from earlier), DQS/WCK are full rate. So DQS isn't generated from CK directly — DQS runs at twice CK's frequency, and you can't get full rate out of half rate; the PLL outputs them as separate clocks from refclk.

### WCK plays DQS's role in the write direction

| | write direction | read direction |
| --- | --- | --- |
| the data clock | WCK (write clock) | DQS (read strobe) |
| sent by | host (with DQ) | DRAM (with DQ) |
| used by | DRAM to sample DQ | host to sample DQ |

WCK and DQS are the same role under two names in two directions: both are source-synchronous with DQ, both define the sampling instant with their edge — just in opposite directions.

## Five — what happens when the two differential wires are asymmetric

The "common-mode noise cancels" from earlier has a precondition: the P and N wires must be exact mirrors — same length, same impedance. The moment they're asymmetric, that precondition breaks. This is the section you lean on when you face off against the hardware team.

### Two kinds of asymmetry

| asymmetry | what it is | what it breaks |
| --- | --- | --- |
| length mismatch (skew) | the P wire is longer than the N wire | noise reaches the two wires at different times |
| impedance mismatch | P's impedance ≠ N's impedance | noise lands on the two wires at different amplitudes |

### The consequence is a chain

```text
P/N asymmetric (length/impedance mismatch)
   ↓
① common-to-differential conversion: noise no longer lands in sync, subtraction can't fully cancel, it leaks into the difference
   ↓
② crossing offset: edges arrive at different times → crossing shifts early/late; amplitudes differ → crossing shifts up/down
   ↓
③ eye distortion: crossing offset = sampling instant off (horizontal); common-to-differential = noise in the difference (vertical)
```

Broken down:

**① Common-to-differential conversion.** When perfectly symmetric, noise reaches P/N at the same time and amplitude, and `P − N` cancels exactly. When asymmetric, noise reaches the two wires slightly earlier/later (length) or larger/smaller (impedance), so the subtraction doesn't line up, and the leftover leaks into the difference.

**② Crossing offset.** Length mismatch makes the P/N edges arrive one after the other, so the crossing isn't at the midpoint. Impedance mismatch makes the two swings differ, so the crossing's voltage level shifts too. The crossing is the sampling instant — shift it, and the sampling shifts.

**③ Eye distortion.** The crossing offset bends the eye horizontally (timing margin lost); the common-to-differential conversion squeezes it vertically (voltage margin lost).

### How to spot asymmetry in an SI report

| report | what to look at | verdict |
| --- | --- | --- |
| S-parameters (mixed-mode) | S_dc (common-to-differential) | S_dc over the limit = direct evidence of asymmetry |
| TDR | P/N impedance curves | two curves that don't match = impedance mismatch |
| eye diagram | crossing position | crossing off the 50% midpoint = offset |

S_dc (common-to-differential conversion) is the most direct metric: near zero when symmetric, bigger the more asymmetric it gets.

So when the hardware team says "signal quality is bad," walk the report: S_dc is high, TDR's two curves don't line up — you can pin it on differential asymmetry, and trace that down to P/N length mismatch or impedance mismatch. That's a routing problem, training can't save it, the board has to change.

At that point your phrasing shifts from "I think the routing is bad" to "S_dc is over the limit, P/N is asymmetric, fix the board" — you have numbers, and they can engage with that.

## The takeaway

**CK's crossing is the sampling instant (the edge where the difference is zero), not the sampled result. The sampled result is whether CA is 1 or 0 at that instant.**
