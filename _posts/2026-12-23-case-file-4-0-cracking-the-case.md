---
layout: mypost
title: "DRAM Detective · Case File 4.0: Cracking the Case"
categories: [DDR5, Training]
lang: en
---

When memory training fails, it's a case. The error codes in the log are the crime scene; the root cause is the culprit.

The earlier cases (0–3) covered how training is *supposed* to go — learn the rules and the terrain first. This case is about what to do when it fails. Test throws a face full of bugs at you; how do you dig the real culprit out of a pile of symptoms, and make the hardware team accept it? Case File 4 does exactly this one thing. The real cases are all hard lessons.

<iframe src="/animations/cracking-the-case.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="Cracking the case — isolate variables, find the culprit"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/cracking-the-case.html">open full screen ↗</a></p>

## One — Isolate the variables, one by one

Diagnosis is one sentence: **isolate the variables one by one, pin down whose problem it is first, then ask why.**

| tool | what it isolates | what it answers |
| --- | --- | --- |
| **bisection (swap parts)** | DIMM / device | is it the DIMM or the board |
| **roll back the version** | firmware version | did a firmware change introduce it |
| **CRB cross-check** | the board | is it your board's problem |
| **cross matrix** | the combination | is it a DIMM×board mismatch |

The main line is the same: from symptom, to isolating variables, to the root cause, then the prescription. The step people trip on is the second one — a lot of folks only have the swap-the-DIMM knife in their pocket. Bisection is just one knife; don't worship it. The more tools you have, the better:

- **Bisection (swap parts)**: swap the DIMM and watch the result. But it only answers "DIMM or board" — it can't answer "did this firmware version introduce it."
- **Roll back the version**: go back to the previous firmware. Fixed = a regression this version introduced; still broken = probably not firmware, look at hardware / environment. The firmware engineer's most-used move.
- **CRB cross-check**: plug the DIMM into the official reference board (CRB). Still broken = the device itself; fixed = probably your board or your firmware. The most authoritative way to isolate board or your own firmware.
- **Cross matrix**: many DIMMs, many slots, many boards — a combo punch for the nasty cases.

We love to jump straight from symptom to root cause, or at best only know how to swap parts — it saves effort but comes back to slap you. Make bold hypotheses, verify from many angles, and never trust just one knife.

### Bisection will fool you

Bisection only narrows the range; it doesn't reach a conclusion for you. Some situations will lead you into a ditch:

| pit | what it is | example |
| --- | --- | --- |
| **combination root cause** | each side is within spec, but the tolerances stack over the limit | DIMM impedance 45Ω, board 55Ω — each fine, but mismatched |
| **intermittent root cause** | temperature/noise, the swap just happened to pass | fixed this swap, fails the next |
| **batch root cause** | every part from the same batch fails, a different batch works | a manufacturing batch problem |

This is where the cross matrix comes in — spread out many DIMMs and slots, read the failure pattern by row, column, and diagonal. Fails across a row = the DIMM; fails down a column = the board; fails on the diagonal = a combination mismatch.

## Two — Eight tools

| tool | one line | counter-example |
| --- | --- | --- |
| **bisection judgment** | name who the failure follows — settle it by swapping | "seems like a memory problem" |
| **root cause down to the `if`** | not "roughly this area", but "this `if` condition fails" | "training probably wasn't tuned" |
| **cause → remedy** | name the cause, prescribe the cure (reflection→ODT, crosstalk→DXC) | eye too small, so tune Vref (wrong) |
| **evidence-based diagnosis** | log number + source constant + spec clause, all three aligned | "I suspect crosstalk" |
| **failure-point list** | list every failure point of a training stage, check one by one | only look at the first error |
| **direction split** | CA (command) vs DQ (data) are two paths, wrong medicine is a hard miss | cure CA with DFE (wrong) |
| **normalized threshold** | hard patterns have a lower pass line (COMPLEX=6 < SIMPLE=12) | apply one dead threshold to all patterns |
| **symptom vs root cause** | in chain failures, don't take the symptom for the cause (shared power/thermal is) | three stages fail, so guess all three are broken |

Naming the cause is only the first step; when you write the prescription, you have to separate **painkiller from cure**: a small eye is the symptom, DFE compensation is the painkiller, hardware rework is the cure. Push DFE to its limit first and see if the eye can be pulled back to safety — if yes, it's firmware's job; if no, it's hardware's fault. Don't shout "rework the board" right away, and don't take the painkiller for a cure — you'll pay for it eventually.

### Probabilistic problems need a different playbook

The eight tools handle the honest faults — fails every run, one move (swap or source dive) pins it down. But a lot of tricky cases don't fail every time: once in a thousand runs, only under high temperature, once after a whole night.

| | deterministic problem | probabilistic problem |
| --- | --- | --- |
| symptom | fails every run | sporadic, intermittent, 1 fail in N runs |
| essence | a stage didn't train (a source `if` fails) | margin sits on the edge, tips only under specific conditions |
| locate | bisection / source `if`, one move | lots of tests + statistics + induction |
| reproduce | easy | hard, needs stress to flush it out |

For these, switch weapons:

1. **Stable reproduction**: stress (temperature, voltage, timing, pressure) to push the failure rate up, from 1/1000 to 1/10, so it's testable.
2. **Lots of tests**: run N times, record the failure rate, failure location, failure condition.
3. **Analyze correlation**: what does the failure rate move with? Temperature? Voltage? Pattern? Bit position?
4. **Induce the failure mode**: do failures cluster on a few bits, a certain pattern, a certain temperature band — induce *under what conditions* it tips over.
5. **Triangulate to confirm**: statistics gives correlation, source/spec gives causation — both line up before it's a conclusion. **Correlation is not causation**: statistics can only say "failure correlates with temperature"; *why* it correlates, go back to the source and spec.

> Deterministic is catching them in the act — fails every run, pin it on the spot. Probabilistic is a stakeout — run all night, count how many times it failed and where. The former is a one-move pin; the latter needs patience and good statistics.

The log is the crime scene, isolating variables is the first step, the root cause is the culprit. Don't skip steps, don't guess, don't carry only the swap-parts knife in your pocket — rolling back versions, going on the CRB, pulling a cross matrix, all swing. Knowledge and action as one, don't slack; step in enough pits, see enough of the world, and the methods come on their own.
