---
layout: mypost
title: "DRAM Detective · Case File 2.7: Sprint at the Start"
categories: [DDR5, Training]
lang: en
---

Send a few 1s in a row, and the one that just transitioned works hardest — the trace eats high frequencies, so by the time the wave reaches the other end, it's no longer even. Pre-emphasis is just pushing harder on the first bit after a transition, so that after the trace eats its share, it arrives level on the other side. Case 2.6 opened up "how hard the driver pushes"; this one opens up "how much extra on the transition" — both transmit-side work, mirroring the receive-side CTLE/DFE of Case 2.5.

<iframe src="/animations/the-sprint-start.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="Sprint at the start — pre-emphasis, and the static legs vs eq legs"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-sprint-start.html">open full screen ↗</a></p>

## One — a run of 1s shrinks

A trace behaves like a low-pass filter; high frequencies get eaten first. When you send a run of 1s, only the first 1 carries a transition — the rising edge from 0 to 1, which is where the high frequencies live. The 1s after it just hold the high level steady, no transition. The trace eats part of the first 1's high frequencies, so the steady 1s that follow end up smaller. At the receiver, the later bits are easy to misjudge.

### Sprint on the transition

The fix is blunt: the transmitter adds extra swing to the first bit after a transition, lets the trace eat what it eats, and by the time it reaches the receiver, all the bits sit at the same height.

```text
plain:      1   1   1   1   ← each 1 the same height, the later ones shrink at the receiver
pre-emphasis: [1↑] 1   1   1   ← the first 1 after a transition gets extra height
at the receiver: 1   1   1   1   ← the trace eats it down to level
```

Like a runner sprinting at the start, then settling into a steady pace. The track eats stamina the whole way; that opening sprint makes up for what the start loses.

### On the circuit, still that row of legs

This is the same row of small parallel switches from Case 2.6, just split into two groups:

- **Static legs**: always on, hold the steady-state swing; the bits that don't transition rely on them.
- **Eq legs**: only close on a transition, handle the pre-emphasis; the transitioning bit opens a few extra.

Open more legs, more force, higher output voltage. So a transitioning bit gets static plus eq together, a non-transitioning bit gets only the static legs — the former is naturally a notch higher.

The same action has two names: seen from the transition side, the transition is boosted — pre-emphasis; seen from the steady side, the non-transition is reduced — de-emphasis. Same circuit, same thing — the transitioning bit swings bigger than the non-transitioning bit.

## Two — against the receive side

| | transmit side (this case) | receive side (Case 2.5) |
| --- | --- | --- |
| tool | pre-emphasis (FFE, i.e. Tx EQ): lift the highs before sending | CTLE / DFE: boost the highs after receiving |
| character | blind (doesn't know the channel, lifts by experience) | CTLE blind, DFE precise |
| disease | the same: ISI (channel dispersion) | the same: ISI |

One acts on the way out, the other on the way in; both treat "the trace ate the highs", just from different positions.

Can you keep only one? No — they pair up. Pre-emphasis is cheap (just a few more legs), but it doesn't know the channel, can only lift by experience, and there's a cap on transmit swing, so it can't lift much; DFE is precise (it computes exactly how much tail to subtract), but it's expensive and leans on the previous bit's decision — get that wrong and the error propagates. So the transmit side lifts coarsely, the receive side trims precisely; each does half.

One aside: the "static legs plus eq legs" trick isn't unique to the transmit side — the receive side's equalization has similar eq legs, opened more as frequency rises, to fight heavier ISI. Both ends use the same circuit pattern. Here "transmit / receive" means the host PHY's own two directions: host sending out (command, write data) is the transmit side, host receiving back from the DRAM (read data) is the receive side. The DRAM's own equalization goes through its mode registers — a separate story, not this case.

## Three — actually two kinds of transmit EQ

What's above is **amplitude equalization** — open a few more legs on the transition to lift the swing. But that's not the only kind:

| kind | targets | mechanism |
| --- | --- | --- |
| amplitude EQ | command / address | static legs plus eq legs; the transitioning bit swings bigger |
| timing EQ | data DQS / DQ | push the output time a little later after a transition, to compensate the transition's timing shift |

The data side (DQS/DQ) doesn't lift swing — it shifts time instead: if the previous UI had a transition, push the output moment a touch later, to make up for the small timing offset that transition brings. A different thing from the command side's amplitude EQ.

The easiest thing to mix up here: this timing EQ is not the PI/UI alignment that training adjusts. Training's PI moves the whole lane's sampling point or send time backward, unconditionally, always on; timing EQ shifts only when a transition happened, compensating the little bit by which a transitioning bit lags a non-transitioning bit. One handles the whole lane arriving early or late, the other handles the relative offset between bits — two orthogonal knobs.

**Sprint at the start, then steady — pre-emphasis shouts louder on the transition, so the trace eats it down to level.**
