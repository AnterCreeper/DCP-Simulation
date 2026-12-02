# DCP-Simulation (research fork)

Fork of the official simulator for **"Revisiting RDMA Reliability for Lossy
Fabrics" (SIGCOMM'25, Best Student Paper Award Honorable Mention)**,
<https://dl.acm.org/doi/10.1145/3718958.3750480>.

This fork exists because the original artifact, as released, produces
**misleading results when used naively**: its loss-recovery path deadlocks
(~0.7% of flows never complete under BER loss), its headline switch
mechanism (packet trimming) is unreachable under the default buffer config,
and it does not build with a modern toolchain. The patches here make the
simulator usable for analysis and fair comparison **without changing the
DCP protocol design** — they restore the behavior the paper designs for,
they do not invent new behavior.

## Patches (in order)

1. **`e1b0bb6` gitignore** — build artifacts and regenerable outputs.
2. **`dd0d06e` build: waf 2.x / python3 compatibility** — the shipped `waf`
   is a 2012-era script that no current python can execute; build with
   waf 2.0.27 (`python3 waf-2.0.27 build`).
3. **`d6c3c2c` harness: experiments, trim counter, egress buffer config** —
   fb_poisson / incast workloads, `TRIM_COUNT` (proof trimming fires), and
   a configurable egress buffer limit. **Note:** the official mmu leaves
   `egress_limit` at ~infinity, so egress-triggered trimming never fires
   unless you configure it — the paper's mechanism is opt-in in the
   original release.
4. **`4a1a38f` Fix RDMA reliability deadlock under loss** — the core
   repair, three cooperating defects:
   - receiver never re-ACKed duplicates → a lost ACK was unrecoverable;
   - `onfly` was a bare counter and the RTO requeue assumed the
     outstanding set is a tail interval → middle holes were never
     requeued (now: exact unacked set, RTO requeues the set);
   - `IsWinBound` blocked *window-neutral retransmissions* → a
     window-full of holes deadlocked (sender cannot retransmit, receiver
     cannot ACK). The old HT `onfly-=1` and RTO `onfly=0` reset were
     accidental hacks masking this design flaw.

   **Verification** (BER 3.2e-6 ISL, fb_poisson, 100 ms):
   official 9946/10020 → **10020/10020**; no-loss regression clean
   (both changes are no-ops without loss). Loss tail is now an honest
   full-sample distribution: p99=921 µs, p99.9=8.97 ms, max=40.7 ms
   (RTO-bound recovery, ~0.1% of flows need one RTO).

## Post-fix validation: trimming under incast (2026-12-02)

Re-ran the 8:1 line-rate incast sweep (1 MB flows, egress 8-64 KB) on the
fixed simulator. The trim-retx spiral observed on the broken sim is gone —
it was entirely a symptom of the retransmission deadlock:

| egress KB | completion | trim_count | goodput | FCT p50 | FCT max |
|---:|---|---:|---:|---:|---:|
| 64 | 8/8 | 23,562 | 84.11 Gbps | 783.9 us | 797.9 us |
| 32 | 8/8 | 19,880 | 84.56 Gbps | 775.4 us | 793.6 us |
| 16 | 8/8 | 18,781 | 84.74 Gbps | 790.5 us | 791.9 us |
| 8  | 8/8 | 16,770 | 83.73 Gbps | 785.4 us | 801.5 us |

(broken sim, same workload: ~1.0-1.1 M trims, 3-5 Gbps, FCT 13-18 ms)

FCT is ~1.2x the 8:1 fair-share serialization (mean wire-ideal 95.1 us) —
near-optimal. Recovery latency (HT-src to retransmitted data): p50 31.7 us
/ p90 56.8 us / max 108.7 us — multi-RTT, not the ~1 RTT the paper's FPGA
fast-path targets; the sim remains a lower bound on recovery speed.

## Deliberately NOT fixed (to keep this DCP)

- **FPGA fast-path is not modeled** (authors' own README: batched
  retransmission fetching, bitmap-free tracking live on the FPGA).
  Recovery latency measured here is a **lower bound** on the paper's
  hardware claims. Modeling it is possible in ns-3 but would be *adding*
  DCP-RNIC behavior, not repairing the sim.
- **Fixed 8 ms RTO**, no hole-age-based proactive NACK — design-level
  choices of the paper; changing them would make this not-DCP.
- No protocol "improvements". If you want a production-grade design
  reference, look at **UEC (Ultra Ethernet Consortium)** — it adopts
  packet trimming and specifies the surrounding transport properly.
  This repo is for research comparison, not deployment.

## Build & run

```bash
cd simulation
python3 /path/to/waf-2.0.27 configure
python3 /path/to/waf-2.0.27 build -j
LD_LIBRARY_PATH=build ./build/scratch/third exp/fb_compare/config_dcp_fb_poisson.txt
# loss:
LD_LIBRARY_PATH=build ./build/scratch/third exp/fb_compare/config_dcp_fb_poisson_loss3e-6_isl_100ms.txt
# incast (trimming fires; see TRIM_COUNT in stdout):
LD_LIBRARY_PATH=build ./build/scratch/third exp/incast_dcp/config_incast8_1mb_16k.txt
```

## Fair-comparison checklist (hard-won)

- Lock `PACKET_PAYLOAD_SIZE` (1024) — window/quota accounting is
  packet-denominated while buffers/BDP are byte-denominated; other sizes
  silently change meaning.
- Match buffers in **bytes** across compared systems.
- Compute ideal FCT from **wire bytes** (incl. headers), not payload.
- Report full-sample distributions; flows that never complete make
  p99.9+ undefined, not "slightly worse" (conditional percentiles launder
  liveness failures).
- Sweep parameters before quoting ratios; a single-point comparison is a
  point in parameter space, not a protocol constant.

## License / attribution

The original code is by the paper authors (HKUST & Huawei); no license
was included in the release. This fork is for research analysis and
fair comparison; all rights to the original code remain with the authors.
