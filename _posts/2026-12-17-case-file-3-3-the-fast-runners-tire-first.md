---
layout: mypost
title: "DRAM Detective · Case File 3.3: The Fast Runners Tire First"
categories: [DDR5, Training]
lang: en
---

The signal is a relay team on a long track: the fastest runners — the high-frequency components (the steep edges) — tire first. Skin effect squeezes the current to the conductor's surface, dielectric loss heats the insulation — the higher the frequency, the harder they get eaten. Once the highs are gone, the edges soften, the tails stretch, and the previous bit's shadow hasn't faded before the next one crashes into it. That's the tail, or ISI.

<iframe src="/animations/the-tiring-relay.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="The fast runners tire first — high-frequency loss and the tail"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-tiring-relay.html">open full screen ↗</a></p>

## One — high-frequency loss: the fast ones tire first

The high-frequency components of the signal — the fast-flipping edges — decay the fastest. Two physical mechanisms behind it:

| mechanism | what it is | in the metaphor | vs frequency |
| --- | --- | --- | --- |
| skin effect | HF current hugs the surface, smaller effective cross-section, higher resistance | the track only lets you run along the edge, so the lane narrows | ∝ √f |
| dielectric loss | the insulator's molecules can't keep up with the HF field, energy turns to heat | the track surface gets hot, the farther you run the more it wears you | ∝ f |

Both get worse with frequency, so the fast runners tire first and only the slow ones (low-frequency components) are left.

### The numbers

Skin effect: attenuation ∝ √f.

```text
skin depth δ = √(ρ / (π · f · μ))     ρ = resistivity, μ = permeability
δ ∝ 1/√f → effective area ∝ 1/√f → resistance ∝ √f → attenuation ∝ √f
```

In copper: about 2 μm at 1 GHz, about 1.2 μm at 2.8 GHz (the Nyquist of DDR5-5600). Typical trace copper is 17~35 μm thick, so at 2.8 GHz the current only uses the surface 1.2 μm — most of the copper just sits there wasted, and the effective resistance jumps.

Dielectric loss: attenuation ∝ f.

```text
attenuation α_d ∝ f · tan δ     tan δ = loss tangent (how lossy the material is)
```

FR4 has tan δ ≈ 0.02, the lossy end; Megtron-class high-frequency material is ≈ 0.002~0.004, a 5~10× difference. In other words, swapping to a low-loss board drops the dielectric loss by an order of magnitude.

A useful judgment: skin effect is √f, gentle; dielectric is f, fast. At DDR5's Nyquist band, dielectric loss overtakes skin effect and dominates — so swapping the board material (fixing dielectric) beats thickening the trace (fixing skin).

## Two — the tail: can't stop, shadow trips the next bit

Once the highs decay, the edges slow down, the pulse drags a long tail, and the previous bit's shadow lands on the next bit:

```text
the runner (bit) reaches the finish and should stop clean, but the legs are soft, overshoots, and drags a long shadow
the next runner (bit) sets off right away and steps into the previous runner's shadow — tripped
```

That's ISI (Inter-Symbol Interference): the previous bit's tail hasn't retracted, and it interferes with the next bit.

### Measure it with insertion loss

Facing off against hardware, you look at insertion loss (S21) — how many dB the signal loses crossing the channel — measured at the Nyquist frequency (half the data rate), which is 2.8 GHz for DDR5-5600.

| grade | insertion loss @ Nyquist | verdict |
| --- | --- | --- |
| good | < −10 dB | eye basically open |
| fair | −10 ~ −20 dB | needs CTLE/DFE |
| bad | > −20 dB | eye closed, hard to save |

## Three — CTLE boosts the highs, DFE cancels the tail

- CTLE (Continuous-Time Linear Equalizer) is high-pass: it puts the decayed highs back — like handing the fast runners an energy drink.
- DFE (Decision-Feedback Equalizer) takes the previous bit's decision, works out the tail, and subtracts it from the next bit — like figuring out the previous runner's shadow and erasing it from the next runner's path.

There's a number for how far it reaches too: CTLE + DFE roughly cover −10~−20 dB; past −20 dB, the highs are basically gone, no amount of boosting brings them back, and the eye closes.

### Why this one is the hardest to save

Lay it next to reflection and crosstalk and the difference is clear:

| | reflection / crosstalk | high-frequency loss |
| --- | --- | --- |
| essence | interference (signal still there, just noisy) | attenuation (signal genuinely weakened) |
| metaphor | someone next to you making a racket | your own runner collapsed |
| fixable? | yes, remove it (ODT absorbs, DXC cancels) | only boostable (CTLE), can't get it back |

Someone making a racket, you wash the noise out and you're fine; your own runner collapsed, the energy is genuinely gone. Past a certain loss, the only roads left are lowering the frequency or changing the board.

## The takeaway

**Reflection and crosstalk pollute the signal; high-frequency loss eats it. Pollution you can wash off, eaten you can't get back. Past −20 dB insertion loss the eye closes — lower the frequency or change the board.**
