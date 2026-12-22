---
layout: mypost
title: "DRAM Detective · Case File 3.6: The Check-Up Report"
categories: [DDR5, Training]
lang: en
---

Case File 3 opened with building the recording studio. Reflection, crosstalk, high-frequency loss, jitter, PDN ground bounce — five culprits, walked through one by one, like putting a board through a full check-up.

Five culprits, one row each: what's over the line, what measures it, what fixes it, and whether the PHY can help at all — all on one sheet, readable in a glance.

This sheet isn't for filing away. The moment hardware slings the blame — "calibration passed, so your firmware didn't finish the job" — you slap it on the table and go down it line by line. Anyone in this trade knows what it's like to take a whole blame in one sentence; with the sheet in hand, you don't panic.

<iframe src="/animations/the-check-up-report.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="The check-up report — five culprits, one sheet"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-check-up-report.html">open full screen ↗</a></p>

## One — The full check-up table

Five culprits, one row each:

| culprit | symptom (visible at a glance) | what measures it | the remedy | can the PHY help |
| --- | --- | --- | --- | --- |
| reflection | signal bounces back, eye has glitches and steps | TDR impedance curve | ODT absorbs reflection | partly |
| crosstalk | neighbors bleed into each other, eye edges blur | S-parameter crosstalk | DXC cancels crosstalk | partly |
| high-frequency loss | traces eat the highs, eye tails and shrinks | S-parameter insertion loss | CTLE boosts the highs, DFE kills the echo | partly |
| jitter | edges wobble, eye shakes sideways | scope jitter | PI and DLL lock, de-skew align | partly |
| PDN ground bounce | power/ground wobble, eye squeezed vertically | PDN impedance, voltage ripple | decoupling caps, power plane | no — board change only |

Ground bounce is a power thing, not a trace thing. Reflection, crosstalk, loss, jitter — the PHY's compensation circuits can still push back a bit; ground bounce wobbles the reference itself, no compensation circuit helps, you go back and change the PDN. The pit Case File 2 dug when it drew the PHY's boundary is waiting right here.

## Two — Reading the symptom to name the culprit

You've got a report, or a symptom sitting right in front of you — how do you name the disease? Each of the five has its own fingerprint, like reading a scan:

- **Eye has glitches and steps** → reflection. The signal bounces back and stacks on the original, so the eye grows bumps.
- **Eye edges blur, eye narrows** → crosstalk or loss. Crosstalk is neighbors arguing, loss is the high frequencies running out of steam; both dirty the edges, and to split them you measure: crosstalk on adjacent lines, loss in the high band.
- **Eye shakes sideways, won't open** → jitter. The edge doesn't arrive at a fixed moment, so the eye wobbles.
- **Eye squeezed vertically, height not enough** → ground bounce. The ground plane wobbles, the 0/1 reference wobbles with it, and the eye height gets flattened.

One line to remember: **horizontal faults (time) point at reflection, crosstalk, loss, jitter; vertical faults (voltage) point at ground bounce.** Not enough eye width is horizontal; not enough eye height is vertical. Make that one cut first when you read an eye, and you'll skip a lot of wasted walking.

## Three — The argument is unavoidable

### Scenario: training passed, then load threw errors

A board's DDR calibration shows "pass", with a small warning. Then the load goes on, and ECC errors rain down.

Hardware opens first: calibration passed, so your firmware didn't hold the line.

Rushing to defend yourself is useless at this point. SI goes and digs up the Vref training result — and there it is: Vref hit the upper edge of the search window. Plain words: it wanted to go higher, couldn't, and had to stand against the wall. The trade calls this a rail hit.

That one finding is enough: the true optimum sits outside the window, the training scraped past, and the eye was marginal all along. Not that it didn't train — there simply wasn't enough margin. Like scoring 60: not that you didn't take the exam, you scraped past the pass line, and the moment the load gets real you're exposed.

Now the words come out clean: "pass" scraped by, and Vref is pinned to the wall. This isn't a training problem — the signal quality isn't enough, the eye is too narrow.

### Winning the argument isn't the end — the disease still needs treating

You won the words; the board still throws errors. Treating this takes three layers of people — **SI writes the prescription, firmware fills it, hardware does the surgery**:

| who | does what | in this case |
| --- | --- | --- |
| SI engineer | diagnose and set the value: name the culprit, compute what to change it to | sees CA flips too hard → switch to 2N; reflection too heavy → raise ODT to 60Ω |
| firmware | execute: override in the value SI decided | set 2N command rate, write ODT to 60Ω |
| hardware | touch the board: only when parameters can't save it | move the termination resistor, re-route |

One thing must not be blurred: **the firmware changes these numbers on SI's advice.** The ODT and command-rate defaults are computed from SPD plus platform defaults, built for an ideal board; on a real board with reflection and crosstalk, the defaults fall short. SI measures, computes, tells firmware "make it 60Ω", and only then does firmware override. Firmware has no way to know the number on its own.

The specific remedies, in DDR5 terms (not dragging in DDR4's old words):

- Switch to 2N or drop a Gear, to cut command flips — SI sees the CA flipping too hard, firmware overrides.
- Change the ODT value — SI works out the impedance, firmware overrides.
- Move the termination resistor — firmware genuinely can't, hardware has to.

(DDR4 had a DBI to cut DQ flips; DDR5 has no such switch, so don't pine for it.)

### One more: change one ODT value, cold-start failures vanish

A board throws intermittent errors at thermal extremes and in the cold — maddening.

The root cause came down to impedance mismatch plus crosstalk, and clock-to-strobe skew in the fly-by topology. VREF noise over 20mVpp, coupled in from DQ flips, squeezed the data eye.

The fix? Change ODT from RZQ/6 (40Ω) to RZQ/4 (60Ω), and widen the write-leveling window a bit. Cold failures, gone.

One number, 40Ω to 60Ω, and the reflection disease is cured. Get the credit straight: SI measured the mismatch and computed 60Ω, firmware overrode the value in — **SI wrote the prescription, firmware filled it.**

### Last one: move a resistor, DDR3 comes alive

A DDR3 board that only runs at low frequency, or only runs single chips.

Digging around, the root cause was the fly-by clock's termination resistor in the wrong place — sitting beside the first DRAM instead of the last. Move it to the last DRAM, and the problem vanishes.

This cut is the harshest, and the most humbling: some diseases parameters can't save, only board work can. No matter how fancy the firmware override gets, it can't override where a resistor is soldered. **This cut is pure hardware's job** — and it lands right on Case File 3.5's line: ground bounce can only be fixed on the board.

### One argument, one line of logic:

```text
Hardware slings it: firmware didn't train well
→ SI digs up Vref, finds it pinned to the edge (rail hit) — counter: "pass" scraped by
→ SI writes the prescription: switch 2N, ODT to 60Ω — firmware fills it: override lands
→ termination resistor in the wrong place — hardware does the surgery: move it
→ verdict: firmware only carries the blame for not applying SI's parameters, not the blame for "not training well"
```

## The takeaway

**Horizontal faults the PHY can push back against; vertical faults mean going back to the board. "Training passed" doesn't count — enough margin is what counts. Five culprits on one sheet, name the disease, know who writes the prescription, who fills it, who holds the knife — that's what standing up to hardware takes.**
