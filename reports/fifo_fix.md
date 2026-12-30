# Receive FIFO correction and Nexys A7 retest

**29 December 2026** · [Measured counters](fifo_nexys_a7.csv) · [Overview](../README.md)

This record concerns designs built from the engineering preview before the correction. Version 1.0.0 includes the corrected buffer. The simulation figures below describe the regression at the time. The [verification report](verification.md) has the version 1.0.0 results.

**Rebuild designs that use the previous MAC.** A receive FIFO accounting error could corrupt a valid packet when the MAC discarded a different frame at the same instant it read a word of the earlier packet. Normal MAC destination filtering is enabled in both retested designs. The ports, generics, latency and register interface are unchanged.

## What failed

The previous RTL passed behavioral simulation. The Vivado 2023.2 functional netlist of the isolated FIFO failed the same directed test at 1,750 ns. A separate replay on the original routed MAC and UDP circuit showed the error at the MAC receive RAM output, before UDP processing. With 22 published words remaining, a read coincided with cancellation of 20 speculative writes. The read pointer advanced, but the published count went to 23 instead of 21. Two extra reads exposed stale data.

The corrected MAC updates the count of published words independently of speculative write rollback. A read always removes one published word. An accepted final write adds the entire new packet, including the last word. These updates also apply when both operations occur on the same clock edge.

| Check | Previous build | Corrected build |
| --- | --- | --- |
| Isolated FIFO, Questa RTL | Pass | Pass |
| Isolated FIFO, Vivado synthesis and XSim | Unexpected output word | 64 overlaps and 1,600 words passed, including ring wrap |
| Routed integrated functional replay | 928 words read, 7 mismatches, 3 of 5 UDP replies | 926 of 926 words correct, 5 of 5 UDP replies |
| Published words on the failing edge | 22 to 23 | 22 to 21 |

The routed replay used a short, deterministic RMII sequence with two foreign destinations and a modeled active link. The word and pointer observations come from simulation. The following physical results come from independent PC comparisons and FPGA counters.

## Hardware results

The Nexys A7-100T used its onboard LAN8720A, 50 MHz RMII and a direct Windows Ethernet connection. JTAG loaded volatile FPGA RAM. Each native sweep tested every length from 60 to 1,514 bytes excluding FCS, shuffled 20 times. The host issued groups of up to 16 requests. Each pass interleaved 728 foreign unicast frames. Two final frames reached the responder and were ignored. One final foreign frame was also discarded.

| Native MAC measurement | 10 Mb/s | 100 Mb/s |
| --- | ---: | ---: |
| Ordered, byte-exact replies | 29,100 / 29,100 | 29,100 / 29,100 |
| Reply bytes | 22,901,700 | 22,901,700 |
| Accepted RX frames | 29,102 | 29,102 |
| Minimum expected destination drops | 14,561 | 14,561 |
| Measured destination drops including background traffic | 14,688 | 14,615 |
| PHY, length, FCS, overflow and TX reject events | 0 | 0 |
| NIC errors, discards and capture drops | 0 | 0 |

The fixture reset, returned to automatic negotiation at 100 Mb/s and passed 11 recovery transfers. The physical cable pull belongs to the earlier test campaign. No physical pull was performed during this retest.

The [integrated UDP retest](https://github.com/anadologic/anl_udp_offload_docs/blob/main/reports/validation.md) verified 126,678 echoes across the two speeds with the corrected MAC. This included raw Ethernet, mixed traffic and Windows sockets. No sustained line-rate claim is made.

## Verification and implementation

QuestaSim 10.7c passed the quick and full profiles. The full profile comprised ten cases including both speeds, independent simultaneous TX and RX, PHY management, AXI4-Lite, FIFO sizes of 512, 517, 1,024 and 16,384 words, production timers and the new overlap test. The deliberate TX corruption control failed as expected. The Nexys pin-level Questa simulation and XSim clock test passed. Full coverage included 431/433 statements, 287/289 branches, 23/23 FSM states and 39/55 transitions. Total coverage by file was 92.52%.

Vivado 2023.2 targeted XC7A100T-CSG324-1. All 5,409 routable nets were routed. The timing checks found no missing clocks or unconstrained internal endpoints. The native image includes the PHY manager, responder and JTAG debug logic.

| Configuration | LUTs | Registers | RAMB36 | Setup slack | Hold slack |
| --- | ---: | ---: | ---: | ---: | ---: |
| Routed board design | 2,589 | 4,230 | 2 | +1.577 ns | +0.028 ns |
| Native MAC within routed design | 580 | 731 | 2 | — | — |
| AXI4-Lite top, separate synthesis estimate | 1,201 | 1,151 | 2 | +12.631 ns | +0.195 ns |

The AXI4-Lite estimate excludes placement, routing and board I/O. Physical testing used the native interface. Minimum routed RMII setup and hold slack were +2.338 ns and +1.097 ns on RX, and +4.771 ns and +7.513 ns on TX.

| Artifact | SHA-256 |
| --- | --- |
| Native bitstream | `0e4238b5dc219a2eacb40331cd721d14c53207fdd09e41d50104a4338da23d14` |
| VIO probes | `b7a089d9ceec9801a2e39b400ed23fb866794cf3b01a2cb6da7555433b5f5766` |
