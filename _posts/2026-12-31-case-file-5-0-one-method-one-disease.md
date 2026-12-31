---
layout: mypost
title: "DRAM Detective · Case File 5.0: One Method, One Disease"
categories: [DDR5, Training]
lang: en
---

Training passed and the margin test passed — that still doesn't mean the stick is good. To really verify a stick, you run memory test tools. This volume focuses on the two common ones, **MemTest86** and **AMT**, because their code is available to dig into: which disease goes with which method, and which timing that method stresses.

These methods aren't run for fun — each has its own purpose. One checks whether a bit is stuck, one checks whether neighbors crosstalk, one checks whether the data holds up. To read a test report and argue with people, you first have to know which disease pairs with which method and which timing it stresses.

## One — Which diseases memory gets, and which methods catch them

Memory gets several kinds of diseases, one method per disease. MemTest86 and AMT each bring a batch:

| fault type | what it is | MemTest86 | AMT |
| --- | --- | --- | --- |
| **stuck-at** | a bit stuck at 0 or 1 | Test1 moving inversions (write 0, write 1) | a worst-case MATS8 |
| **coupling** | one bit flipping drags its neighbor | — | six March variants |
| **data-dependent** | only a specific pattern triggers it | Test3/Test4 moving inversions (8/32 bit) | — |
| **retention** | capacitor leaks, data doesn't hold | Test9 bit fade | data retention |
| **address** | address line / decode wrong | Test0/Test2 address test | — |
| **write recovery** | write then read too soon, recovery too short | — | a write-recovery test |
| **ground bounce** | too many bits flip at once, supply/ground wobbles | — | a ground-bounce test (doubled burst) |
| **row hammer** | repeatedly activating a neighbor row disturbs this one | Test10 hammer | a vendor-specific hammer test |

One by one: stuck-at is a dead bit, coupling is neighbors fighting, data-dependent is only misbehaving on a specific pattern, retention is data that doesn't hold, address is a miswired line, write recovery is reading too soon after a write, ground bounce is too many bits flipping at once and wobbling the supply, hammer is the neighbor row getting hammered and disturbing this one. Eight diseases, each with its own test.

One detail: the two tools overlap and complement. MemTest86 has moving inversions and address tests, AMT doesn't; AMT has the March family and dedicated write-recovery / ground-bounce tests, MemTest86 doesn't. So sometimes you run both.

### The engine's capability boundary — which methods it can add, which it can't

AMT's ten types are a verification reference, not the ceiling. The built-in test engine can actually express more:

| method | can it? | why |
| --- | --- | --- |
| moving inversions | yes | read-P-write-~P is the core action |
| random data | yes | the data generator uses LFSR pseudo-random |
| data retention | yes | refresh off, wait, refresh on |
| hammer | yes | repeatedly access the same row |
| own-address test | **no** | the data generator is a stamp, it can't do data = address |
| block move | **no** | the address generator is a sweeper, it can't do nonlinear mapping |

So most MemTest86 methods the engine can add — moving inversions, random, retention, hammer all work. The two it truly can't: own-address testing (data must follow the address) and block move (nonlinear address movement). This is the engine's inborn limit as a BIST block: it was designed to sweep memory with a fixed pattern, not to be a general engine with arbitrary address mapping and per-address data.

## Two — Each method stresses a different timing

A method forces the disease out with dense reads and writes, and dense traffic eats timing hardest. So each method stresses its own batch of timings:

| method | timing it stresses | why |
| --- | --- | --- |
| MATS / walking1 (write-read) | tWR (write recovery), write-read switch | read right after write, recovery too short errors |
| March (multi-step read-write) | tRRD, read-read / write-write switch | back-to-back reads/writes, switch gap too short errors |
| moving inversions (read-heavy) | read-to-read turnaround, tCCD | reads can't turn around in time, data bleeds |
| bit fade / retention | tREFI (refresh interval) | sparser refresh, harder for the capacitor to hold |
| row hammer | tRC, tRAS | repeated row activation, row cycle too short errors |

The read-to-read turnaround is a live example. MemTest86's Test4 is moving inversions, read-heavy, and it stresses the read-to-read turnaround. With the turnaround left unset, Test4 throws 200 errors; set it to a relaxed value and the errors vanish. **Whatever error shows up, nine times out of ten it's that stressed timing being too tight.**

### Timings are grouped by scope — which ones you can override

Before overriding, see how timings are grouped:

| group | scope | timings | trait |
| --- | --- | --- | --- |
| **system-level** | whole memory system | tREFI, tRFC, tCK, tRC | one global value, not per bank group |
| **bank-group-level** | same vs different group | tCCD_S / tCCD_L, tRRD_S / tRRD_L | S = different group (short), L = same group (long) |

Why split S/L at the bank-group level? Different bank groups have independent read paths, so operations can overlap and the gap can be short; the same bank group shares one read path, so operations queue and the gap must be long. Same-group slow, different-group fast — that's hardware structure, not an arbitrary number.

This grouping extends to the turnarounds: sixteen of them, four actions (read-read / write-read / write-write / read-write) times four scopes (same group / different group / different rank / different DIMM). The scope divides from large to small, layer by layer — the finer it divides, the easier it is to tune.

Overrides come in two layers:

The first is the primary timings: tCL, tCWL, tRCD, tRP, tWR, tWTR, tRTP, tRRD, tFAW, tRFC, tREFI, tRC, tRAS… including the system-level and bank-group-level above, all the underlying parts.

The second is the turnarounds (sixteen): the switch gaps, which test tools step on most.

The turnarounds are derived from the primary timings, for example:

```text
write-to-read turnaround = tCWL + tWTR_S + BurstLength
```

So overrides have two paths: turn the turnaround directly, or turn the underlying primary timing. In practice, turn the turnaround first, and only touch the primary timing if that's not enough.

One direction not to get wrong: the override value is delta-encoded. Tightening is a negative delta, pressing below the base; relaxing is a positive delta, raising above it. Turn it the wrong way and it gets worse.

## Three — The diagnosis path when a test fails

A test fails — follow this chain:

```text
test fails
  → which test / method? (MemTest86's Test4 moving inversions? AMT's March?)
  → which timing does it stress? (read-heavy → read-to-read turnaround; write-read → tWR; retention → tREFI)
  → suspect that timing is too tight
  → override and relax to verify: pass after relaxing settles it
  → or tighten to reproduce: fail after tightening proves it fails when tight
```

One method catches one disease, and each method stresses its own batch of timings. Keep in mind which method stresses which timing, and when an error shows up you'll stay calm and aim precisely.
