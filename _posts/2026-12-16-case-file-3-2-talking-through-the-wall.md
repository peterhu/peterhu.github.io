---
layout: mypost
title: "DRAM Detective · Case File 3.2: Talking Through the Wall and the Echo"
categories: [DDR5, Training]
lang: en
---

Crosstalk is talking through the wall: the neighboring wire flips, and its signal leaks over through capacitance and inductance to disturb you. Reflection is the room's echo: the signal runs to the end, the impedance doesn't match, and it bounces back. Both are sources of jitter, both shrink the eye — one is canceled by DXC's derivative, the other absorbed by ODT.

<iframe src="/animations/talking-through-the-wall.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="Talking through the wall and the echo — crosstalk and reflection"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/talking-through-the-wall.html">open full screen ↗</a></p>

## One — crosstalk: talking through the wall

Dozens of DQ lines run side by side, with natural capacitance and inductance coupling between neighbors. When one line's edge moves (dV/dt), it leaks over to the next line through that coupling — the steeper the edge, the worse the leak.

The cure is direct: crosstalk is proportional to the neighbor's rate of change (the derivative dV/dt), so cancel it with the neighbor's derivative — that's DXC (Derivative Xtalk Cancellation).

> The neighbor is talking (the adjacent line is flipping), and the sound comes through the wall. Noise-canceling headphones know what the neighbor is saying and actively cancel it. DXC uses the "derivative" because crosstalk is strongest exactly when the edge changes fastest.

Two roles here: the line that flips and disturbs is the **aggressor**, the disturbed one is the **victim**. Crosstalk is the aggressor flipping and the victim suffering.

How is it built in circuit? Since crosstalk is proportional to the aggressor's rate of change, watch the aggressor, compute its derivative, and inject the opposite into the victim. The usual approach is a coupling capacitor plus a variable-gain amplifier: the capacitor is naturally a differentiator (`I = C·dV/dt`), computing the aggressor's rate of change; the amplifier injects the result in reverse. The gain is adjustable because the coupling coefficient differs on every board; go further and use LMS adaptive to tune the gain.

## Two — reflection: the room's echo

The signal runs to the end of the trace; if the termination impedance doesn't match the trace impedance, some energy bounces back and piles onto the following signal, smearing the waveform.

ODT (on-die termination) puts a matching resistor at the receiver to absorb that energy so it doesn't bounce back — the sound-absorbing wall from 2.5.

> You shout, the sound hits the wall and bounces back (echo). The absorbing wall (ODT) soaks up the sound so it doesn't bounce.

ODT itself is a bank of switchable parallel MOS transistors — each transistor is a resistor, and different on/off combinations give different total resistance (34 / 40 / 48 Ω) to match the trace impedance. Three ways to connect: only the pull-down leg to VSS, only the pull-up leg to VDDQ, or both legs for an equivalent VTT mid-level.

## Three — the numbers: what's fixable, what needs a board change

Facing off against hardware, the core is this boundary: each cause has a fixable limit, and past it you go back to the board.

### Reflection: the reflection coefficient Γ

```text
reflection coefficient Γ = (Z_L − Z_0) / (Z_L + Z_0)
S11 = 20·log|Γ| (dB)
```

| grade | \|Γ\| | S11 | verdict |
| --- | --- | --- | --- |
| good | < 0.1 | < −20 dB | matched, small reflection |
| fair | 0.1~0.2 | −20 ~ −14 dB | acceptable |
| bad | > 0.2 | > −14 dB | serious reflection |

ODT can absorb some of it, but if the impedance discontinuity exceeds ±20% (a clear spike on TDR), ODT can't hold it — change the board.

### Crosstalk: coupling isolation (dB, negative)

| grade | coupling isolation | verdict |
| --- | --- | --- |
| good | < −30 dB | small crosstalk |
| fair | −30 ~ −20 dB | acceptable |
| bad | > −20 dB | serious crosstalk |

DXC can cancel some of it, but if the lines are too close and crosstalk exceeds −20 dB, it can't hold it — widen the spacing or add ground isolation.

## Four — which one is worse

In theory, crosstalk is worse in high-speed DDR5 — it's about which grows faster with frequency:

| | how it changes with frequency | high-speed DDR5 |
| --- | --- | --- |
| crosstalk | ∝ dV/dt (edge rate), linear growth | higher freq, faster edges, closer spacing → clearly worse |
| reflection | depends on impedance discontinuities, relatively stable | slightly worse at high freq, but the base is there at low freq |

Crosstalk is proportional to dV/dt: as DDR5 frequency climbs, the UI shrinks and edges get faster, so crosstalk climbs linearly. Reflection mostly depends on discontinuities (vias, connectors, layer changes) — they're there at low frequency, just slightly worse at high.

There's a more important difference: crosstalk is dynamic and pattern-dependent, reflection is static.

- Adjacent lines flipping together vs. not changes the crosstalk; you only get hit by the worst pattern (Case 15 is exactly pattern-dependent crosstalk on the board).
- Reflection depends only on impedance, nothing to do with the data pattern — TDR reads it instantly.

So crosstalk is harder to deal with: hard to measure, hard to predict, only shows up with the worst pattern; reflection you read statically with TDR.

One thing to be clear about: "crosstalk ∝ dV/dt grows with frequency, reflection is relatively stable" is inference, not a spec or source-code conclusion. Which is truly worse needs the margin data in the log — that's the SI physical exam in 3.6.

## The takeaway

**A board with poor SI is essentially two loud noise sources — talking through the wall (crosstalk) and the room's echo (reflection) — shrinking the eye. In the good/fair grade, the PHY (DXC/ODT) can fix it; in the bad grade, it's past the PHY's ability — go back and change the board.**
