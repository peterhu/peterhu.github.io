---
layout: mypost
title: "DRAM Detective · Case File 2.9: Each Rank Its Own Ledger"
categories: [DDR5, Training]
lang: en
---

A channel can hold several ranks sharing one command/address bus, called up in turn by chip select. But the dies sit at different positions on the DIMM — fly-by strings them along, so the distance to the clock source differs and the delay differs for each. So the PHY keeps a separate delay value per rank, and switches to whichever rank it's talking to.

<iframe src="/animations/the-rank-ledger.html" width="100%" height="720" style="border: none; border-radius: 12px; display: block;" loading="lazy" title="Each rank its own ledger — per-rank delay storage and the switch"></iframe>
<p style="text-align: center; color: #888; font-size: 13px; margin-top: 6px;">Auto-plays · <a href="/animations/the-rank-ledger.html">open full screen ↗</a></p>

## One — one bus, several ranks with different delays

A channel usually holds 1 to 4 ranks. They share the command/address bus — pulling a separate CA set per rank would cost too many wires — and are called up in turn by chip select CS_n; only one rank works at a time, the rest wait.

But sharing a bus doesn't mean sharing a delay. Each rank's dies sit at different positions on the DIMM, at different distances from the clock source, so the delay differs. Using one delay for all ranks is just mismatching: when the far rank's turn comes, the delay is too short and the sampling point lands wrong.

DDR uses fly-by topology: CK and CA string through the DIMM like candied hawthorns, passing each die in turn; the one near the clock source gets the clock first, the far one later, so ranks are born with a bit of timing difference. Case 0.5 covered this structure; here we use its consequence.

### Chip select is four wires, one per rank

4 ranks get 4 independent CS_n wires, one per rank; only one is pulled low at a time to select it, the rest stay high. This is one-hot, not the 2-wire-encodes-4-values scheme.

Two reasons for it. First, fast — pull one wire low, no decoding; rank switching is already slow (it has to swap I/O settings), so adding decode latency on top is not worth it. Second, clean — one-hot changes only one wire, never passing through an intermediate state; encoded switching flips two wires at once, and could momentarily flash a wrong combination.

That second point ties into rank storage: if the CS switch momentarily selected the wrong rank, the PHY would flip the wrong ledger for an instant and use another rank's settings. One-hot keeps the switch clean, so the ledger swaps cleanly from rank A to rank B.

## Two — one rank, one ledger

Since the delays differ, the PHY keeps a separate calibration value per rank — like each rank's flyby delay, compensating its position on the string. When CS_n switches, the PHY switches the delay register to the new rank's copy — that's rank delay storage.

### Two things to compensate on the switch itself

Switching rank isn't just changing the delay — the act of switching brings two timing gaps.

The full process: chip select goes from rank A to rank B, the PHY rewrites a whole set of I/O settings (delay, ODT, Vref, EQ, PI, offset, RcvEn) from A's values to B's values — that is, writes them into registers and latches them. Latching isn't instant; it takes a few clock cycles, but the drive/receive enable (the starting whistle) may already have arrived.

The first thing to compensate is this latch-vs-enable gap, called rank mux delay — it makes the whistle wait until the gear is changed.

The second is that different settings latch at different speeds: EQ code, PI code, offset, RcvEn each have their own latch time. So on switch, each kind gets a rank-to-rank offset to compensate its own gap. These offsets aren't looked up — they're trained (rank-to-rank training), then stored per rank.

Switching rank is like swapping workers: each worker's gear differs, changing gear takes time, but the starting whistle has already blown. Rank mux delay makes the whistle wait for the gear change; different gear changes at different speeds, so each gets a bit more offset to wait separately.

### Not everything is stored per rank

The ledger doesn't copy every training value; it splits into two kinds:

| kind | per-rank? | examples |
| --- | --- | --- |
| signal alignment / quality (measured) | yes — each rank trains and stores its own | sampling point, Vref, ODT, DFE, flyby delay, R2R offset |
| timing parameters (configured) | no — shared per DIMM | tRCD, tRP, tRFC (from SPD) |

Sampling point, Vref, ODT, DFE tie into the physical path — each rank's position and load differ, so each must train and store its own; tRCD, tRP, tRFC come from SPD, shared by all ranks on one DIMM, no need to store four copies.

This lines up with Case 0.8's kinds: the configured (timing) is shared per DIMM, the measured (sampling point, Vref, ODT, DFE) is per-rank. Rank delay storage only cares about the measured part that depends on rank.

**One bus, several ranks, each with its own delay recorded — whoever's turn it is, use that rank's ledger.**
