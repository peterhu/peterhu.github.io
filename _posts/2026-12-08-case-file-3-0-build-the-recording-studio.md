---
layout: mypost
title: "DRAM Detective · Case File 3.0: Build the Recording Studio"
categories: [DDR5, Training]
lang: en
---

The signal leaves the host PHY and crosses the package, the trace, the connector, the DIMM — getting more and more distorted along the way. Five things bend it: reflection, crosstalk, high-frequency loss, jitter, and PDN ground bounce. The compensation circuits in Part 2 are tuning after the fact; SI is building the recording studio right in the first place. This volume collects what you need when you face off against hardware and chip designers: read the report they hand you, recognize which culprit is at work, and answer with numbers.

<iframe src="/animations/the-recording-studio.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="Build the recording studio — five causes of signal degradation, and their cures"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-recording-studio.html">open full screen ↗</a></p>

## One — five culprits

| cause | what it is | plain words |
| --- | --- | --- |
| reflection | impedance mismatch, the signal bounces back | a water pipe suddenly narrowing, water splashes |
| crosstalk | neighboring wires leak into each other | talking through the wall |
| high-frequency loss | the trace eats the highs, leaving a tail | the track eating your stamina |
| jitter / skew | the edge wobbles, the moment is imprecise | a shaky hand on the bullseye |
| PDN ground bounce | many signals flip at once, the power/ground voltage ripples | a crowd stomping, the floor shakes |

## Two — which medicine for which illness

| cause | cure (Part 2) |
| --- | --- |
| reflection | ODT absorbs the reflection (2.5) |
| crosstalk | DXC cancels the crosstalk (2.5) |
| high-frequency loss / tail | CTLE boosts the highs + DFE cancels the echo (2.5) |
| jitter / skew | PI/DLL lock the phase + de-skew aligns (2.1/2.2) |
| PDN ground bounce | decoupling caps + power plane (the PHY can't fix it, only the board can) |

The last row deserves a second look: ground bounce is a power delivery problem, not a trace problem. No matter how good the PHY is at compensating, it can't pull this one back — you have to go back to the board. This is exactly the boundary Case 2.0 talked about.

## Three — which signals to watch

| signal | why it matters | which cause to watch |
| --- | --- | --- |
| CK / WCK / DQS (clock / strobe) | differential, timing-critical, the edge must be clean | jitter + reflection |
| DQ (data) | many, high-speed, the eye must stay open | crosstalk + loss |
| CA (command / address) | fly-by is long, heavy load, the command must be heard | reflection + loss |

### How to measure

| instrument | what it measures | matching cause |
| --- | --- | --- |
| TDR (time-domain reflectometer) | impedance curve along the trace, locating the discontinuity | reflection |
| VNA (vector network analyzer) | S-parameters: insertion loss, return loss, crosstalk | loss / reflection / crosstalk |
| oscilloscope | eye diagram, jitter | jitter / loss |
| training log (software side) | RMT margin, training results, failure warning strings | combined (the last word, and the one we can most easily get) |

The first three you have to ask the hardware team for. The training log is the one we can get our hands on most easily — so the final combined judgment often falls to us.

## Four — how to use it in the face-off

| what they say / what you're handed | how to read it | the SI answer |
| --- | --- | --- |
| they say this is a software training problem | demand evidence: TDR / S-parameters / eye diagram | the impedance broke at trace X, crosstalk takes Y%, it's not that training didn't converge |
| you get a TDR curve | find where the impedance jumped and by how much | the jump lands right here, it's the board's trace |
| you get S-parameters | read the insertion loss, return loss, crosstalk | the loss exceeds the limit in the Z band, CTLE can't pull it back |
| you look at the eye diagram | how much eye width and height is left | the eye is squeezed shut by loss and crosstalk, not by Vref being untrained |
| they say this frequency can't run, let's downclock | match it against the cause-cure table | name the culprit first; how much ODT/CTLE/DFE can save, and only downclock when they truly can't |

**Signal degradation is the disease, PHY compensation is the cure — the confidence to face hardware comes from reading the SI report, locating the cause, and quantifying it.**
