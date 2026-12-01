---
layout: mypost
title: "DRAM Detective · Case File 2.6: Push Up, Pull Down"
categories: [DDR5, Training]
lang: en
---

The transmit driver is just two switches: one to the supply that pushes the signal up — that's a 1; one to ground that pulls it down — that's a 0. The two switches are naturally unequal, so they're calibrated against a standard 240Ω resistor as a yardstick. After calibration, adjusting drive strength and adjusting edge speed are really the same thing — how many small switches you turn on.

<iframe src="/animations/the-push-pull.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="Push up, pull down — two switches, one row of legs"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-push-pull.html">open full screen ↗</a></p>

## One — really just two switches

The output driver does one job: push the signal high (1) or pull it low (0), with two switches:

```text
        supply (VDDQ)
           │
    switch A (closes for a 1, pushes the signal to the supply)
           │
           ├── output DQ ──► trace
           │
    switch B (closes for a 0, pulls the signal to ground)
           │
        ground (VSSQ)
```

- Output 1: A closes, B opens, the signal is pushed to the supply.
- Output 0: B closes, A opens, the signal is pulled to ground.
- Only one closes at a time — one pushes, one pulls, hence push-pull.

The two must never close together: that would connect the supply straight to ground, burning current for nothing, and the output would be neither high nor low. So the driver circuit has to guarantee that when one is on, the other is off.

This section opens up the two knobs from Cases 1.10 and 1.11; Tx EQ pre-emphasis is the transmit side's other tool, deferred to Case 2.7.

## Two — one switch is naturally faster

The two switches are made of different materials, so their strength is naturally uneven:

- Switch B (pulls down) runs on fast particles (electrons), naturally strong, low resistance.
- Switch A (pushes up) runs on slow particles (holes), naturally weak, high resistance — about half of B.

To make both directions equally strong, switch A is made about twice as wide, using area to make up for its natural slowness. This is also why drive strength is calibrated separately for the up and down directions — the two were never symmetric, and one yardstick can't measure both.

## Three — calibrate with a 240Ω yardstick

How do you know the strength is right? Connect a standard 240Ω resistor to ground outside, as a yardstick:

```text
        supply
          │
    adjustable up-switch (strength to be calibrated)
          │
          ├── calibration pin ── standard 240Ω resistor ── ground
          │
    a comparator (compares the pin voltage against "half the supply")
```

The calibration pin also has a comparator, like a balance: one side is the pin voltage, the other is half the supply; the needle tilts whenever the up-switch's strength is off.

Adjust the up-switch until the balance is level and the pin voltage is half the supply. The voltage divider says it all:

```text
pin voltage = supply × 240 / (up-switch resistance + 240)
```

Half the supply means the two resistances are equal — the up-switch has been calibrated to 240Ω. Then the down-switch is calibrated the same way, and the two directions match.

The up (or down) switch isn't one big switch — it's a row of small switches that can open and close independently. Calibration adjusts "how many are closed" until the combined strength is exactly 240Ω. That one calibrated 240Ω unit becomes the reference for every later setting.

## Four — how many open, how much force

With the 240Ω unit in hand, you get any strength by opening several in parallel. In parallel, opening n gives about `240 / n Ω`:

- 1 open = 240Ω
- 2 open = 120Ω
- 3 open = 80Ω
- 6 open = 40Ω

So drive strength is really "how many small switches are open" — the more open, the stronger. The DRAM side calls it Ron, the host side calls it drive strength; different names, same internals.

## Five — how steep the edge, how fast the bucket fills

How steep the edge is, is just how fast the voltage changes. Like filling a bucket with water, it depends on two things:

- The bucket's size: the trace plus the receiver's capacitance, fixed once the board is built.
- The faucet's size: how much current the driver can push, which is adjustable.

How fast the water rises is roughly current divided by bucket size. More current, the voltage climbs faster, the edge gets steeper.

And how much current, is just that row of small switches — how many open sets how much current. So drive strength and edge speed are two faces of the same row of switches: open more, lower resistance, more current, steeper edge; open fewer, the reverse. The slope knob from Case 1.11's slew training has its root right here.

**A switch that pulls up, a switch that pulls down, a row of small switches side by side, calibrated against a 240 standard — the transmit driver's white box is the art of how many switches to turn on.**
