---
layout: mypost
title: "DRAM Detective · Case File 3.5: The Crowd Stomps the Floor"
categories: [DDR5, Training]
lang: en
---

PDN ground bounce is a crowd stomping and the floor shaking: a pile of signals flip at once, and the current surge shakes the power/ground planes. Single-ended 0/1 judgment relies on the voltage to ground, but the ground itself wobbles and is no longer an ideal 0V — the reference shakes, and the eye gets squeezed vertically. This is a vertical (voltage) fault, a different thing from crosstalk and jitter shaking the edge in time; the PHY can't fix it, only the power delivery can — decoupling caps plus the power plane.

<iframe src="/animations/the-stomping-crowd.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="The crowd stomps the floor — PDN ground bounce"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-stomping-crowd.html">open full screen ↗</a></p>

## One — PDN is the power delivery net

PDN (Power Delivery Network) is the whole supply path from the source to the chip: power planes, ground planes, vias, decoupling caps.

Ideally the power and ground are a steady 1.1V and 0V; in reality the PDN carries inductance, and a current surge makes the voltage ripple along with it.

### How the chain is built

From source to chip it's a stack of layers, each covering a band of frequency:

```text
source → [VRM] → [bulk caps] → [power/ground plane] → [decoupling caps] → [on-die caps] → chip
          DC        low-freq        mid-freq              high-freq            highest-freq
```

| layer | where | covers | value |
| --- | --- | --- | --- |
| VRM (voltage regulator module) | board edge | DC (steady voltage) | — |
| bulk caps | near VRM | low-freq (power transient) | μF |
| power/ground plane | whole board | mid-freq (supply path) | — |
| decoupling caps | beside chip | high-freq (dI/dt) | nF/pF |
| on-die caps | inside chip | highest-freq | pF |

The one-line rule: the closer to the chip, the smaller the loop inductance, the higher the frequency it can handle. Each layer covers a band; stacked together the goal is low impedance from DC to several GHz.

### Where the bounce comes from: V = L·dI/dt

A pile of signals flip at once (0→1 or 1→0), the current is one sharp surge, dI/dt is large:

```text
current surge (dI/dt) → through the PDN inductance L → voltage spike V = L·dI/dt
```

- A pile of signals flipping at once is a crowd stomping at once.
- The current surge is the stomp's force.
- The voltage spike is the floor shaking — the power/ground planes wobbling.

More signals, more synchronized, bigger dI/dt, worse bounce.

### The real trouble is the reference wobbling

Single-ended 0/1 judgment looks at the voltage to ground (GND): 0V is 0, 1.1V is 1. When the bounce hits, GND is no longer an ideal 0V, it wobbles:

```text
ideal: GND = 0V (steady), signal-to-ground voltage is accurate
bounce: GND wobbles ±0.1V, the signal-to-ground voltage follows → the reference wobbles → 0/1 misjudged
```

This is the same thing 3.1 said: ground bounce is measuring height with a ruler that stretches — the reference itself wobbles, so the reading can't be trusted.

## Two — decoupling caps plus the power plane (the PHY can't help)

| measure | what it does |
| --- | --- |
| decoupling cap | sits beside the chip, supplies local charge, presses the voltage ripple down — a shock-absorbing pad |
| power plane | a low-impedance power/ground plane, spreads the current surge out |

The PHY has nothing for this: equalization, ODT, CTLE all work on the signal on the trace, they can't fix the wobbling supply. It's a power problem, not a trace problem — go back and change the PDN.

### How to pick decoupling caps

On capacitance: big caps (μF) cover the lows, small caps (pF) cover the highs, stack different values to cover the whole band.

| value | covers |
| --- | --- |
| big (μF) | DC ~ a few MHz (power transient, big current swing) |
| medium (nF) | a few MHz ~ a few hundred MHz |
| small (pF) | a few hundred MHz ~ a few GHz (fast-flipping dI/dt) |

Position: the closer to the chip the better — small loop inductance. Put it far and the trace inductance is big, the cap can't deliver in time at high frequency.

And watch the self-resonant frequency SRF: a cap is only capacitive (decoupling works) below its SRF; past it it turns inductive and fails. So the high band goes to smaller caps with a higher SRF.

Stacked in parallel they press the whole-band impedance down; the target is PDN impedance below Z_target, the number in section three.

### What's different from the other culprits

| | crosstalk / jitter | PDN ground bounce |
| --- | --- | --- |
| dimension | horizontal (time) — edge wobbles | vertical (voltage) — level wobbles |
| fix | DXC / locking | decoupling caps (PHY can't help) |

Crosstalk and jitter wobble the edge in time, PDN wobbles the level in voltage — two orthogonal directions. The eye gets squeezed horizontally one chunk and vertically another.

## Three — the numbers to face hardware with

### Target impedance Z_target

```text
Z_target = ΔV_ripple / ΔI_transient
example: 55 mV / 10 A = 5.5 mΩ
```

The requirement is: from DC to the data rate (several GHz), the PDN impedance stays below Z_target, typically a few mΩ to a few tens of mΩ.

### Voltage ripple

| spec | value |
| --- | --- |
| ±5% (loose) | ±55 mV |
| ±3% (tight) | ±33 mV |

### Decoupling cap frequency coverage

Every cap has its own SRF: below it capacitive (decoupling works), above it inductive (fails). Pick different values, each covering a band, stacked to cover the whole range — big caps for the lows, small caps for the highs.

### What to do when it's over the line

| metric | what over-the-line means | what to do |
| --- | --- | --- |
| PDN impedance > Z_target | supply network too resistive, bounce over | add decoupling, change the power plane |
| voltage ripple > ±5% | supply unsteady | check VRM/PDN design |
| an impedance spike in some band | decoupling gap (resonance valley) | add a cap for that band |

One thing to be clear about: the target-impedance method Z_target = ΔV/ΔI and ±5% VDDQ are standard SI/PDN engineering practice, not JEDEC clauses; how many mΩ is "over" exactly, check the platform's own PDN spec.

## The takeaway

**Crosstalk and jitter squeeze the eye's width (time), PDN ground bounce squeezes its height (voltage) — a crowd stomps at once, the floor shakes, and every signal standing on it gets shaken. It's a power problem, the PHY can't fix it, only decoupling caps and the power plane can.**
