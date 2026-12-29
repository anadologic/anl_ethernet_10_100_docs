# Ethernet MAC verification

> **Historical build.** This is the original engineering record. See the [FIFO correction and retest](fifo_fix.md) for the current bitstream, measurements and regression results.

**Nine of nine cases passed** in the full QuestaSim-64 10.7c regression. The initial run on 28 December 2026 and a clean rerun on 29 December used eight VHDL-93 RTL files, VHDL-2008 benches, 1 ps simulation resolution and a 20 ns clock period. The [reproduction record](reproduction.md) identifies the input set and commands.

## Regression matrix

The quick profile runs the first five cases with directed frame lengths. The full profile adds exhaustive MAC length sweeps, independent memory depths and production management timers.

| Case | Configuration and checks | Observed |
| --- | --- | --- |
| `mac` | 1,024 words per buffer. Both speeds, all TX input lengths from 14 through 1,514 bytes, boundaries, stalls and error paths | 3,127 TX and 3,157 RX frame comparisons |
| `duplex100` | Concurrent independent data streams, 100 Mb/s, 96-bit TX gap | 128 frames each way |
| `duplex10` | Concurrent independent data streams, 10 Mb/s, ten samples per pair | 128 frames each way |
| `phy` | ID revision, missing device, invalid advertisement, short polls, manual commands, restart and reset | All checks passed |
| `axil` | 64 reset cycles and 1,000 idle poll cycles | 30 writes, 105 reads and 63 MDIO transfers |
| `minimum` | 512 words per buffer | 61 TX and 90 RX comparisons |
| `odd` | 517 words per buffer | 61 TX and 90 RX comparisons |
| `maximum` | 16,384 words per buffer | 61 TX and 132 RX comparisons |
| `timers` | 1,250,000 reset cycles and 500,000 idle poll cycles | 30 writes, 1,084 reads and 53 MDIO transfers |

Frame totals count payload comparisons. Intentionally discarded frames have separate outcome checks. AXI counts are the completed test transactions before the final reset check. Tested buffer depths demonstrate selected boundary and wrap cases.

## What the checkers observe

### Packet and wire data

The reference model computes the Ethernet CRC independently with a left-shifting implementation. It checks the nine ASCII digits `123456789` against `0xCBF43926`. The RTL uses the reflected polynomial. The wire model drives individual two-bit RMII symbols. The checker compares preamble, delimiter, payload, zero padding, FCS, transmit gap and pair repetition at both rates. It checks every accepted RX byte, final byte mask, packet boundary and response to downstream stalls. The deterministic stall sequence starts from `0x5A17`.

Two distinct streams exercise simultaneous TX and RX with 60 to 63 body bytes, TX storage saturation, variable RX stalls and a 96-bit gap. The stall seed is 26,713. Separate overflow cases exhaust RX room before the final word and at the final word.

### Error cases and recovery

| Stimulus | Checked behavior |
| --- | --- |
| Missing or invalid final byte mask, undersized TX header, oversized TX input | Reject the offending frame, discard its buffered data and recover for the next packet |
| Short or malformed preamble, leading idle pairs, toggling CRS_DV at the tail | Accept supported encoding and reject malformed input |
| RX_ER during the packet, between 10 Mb/s sample enables or in idle after FCS | Classify active errors without rejecting a completed frame for an idle pulse |
| Incorrect FCS, runt, overlength, misaligned ending | Drop before stream visibility and account for the correct error |
| Destination mismatch, broadcast and promiscuous modes | Apply the selected acceptance rule |
| Link or speed change, reset and buffer overflow | Observe the packet boundary, recovery state and event counts |

### Management and registers

The PHY model checks 1 MHz MDC timing, management header and address, data, read turnaround and output ownership. Tests cover missing acknowledgement, masked revision bits, unsupported speed resolution, latched link loss and request arbitration. A regression checks restart during PHY discovery so a completed stale transaction cannot restore the old state.

AXI4-Lite tests exercise AW-first, W-first and simultaneous writes, backpressured responses, byte strobes, invalid accesses, link control, counters and interrupt behavior. The default-timer case repeats the checks using the hardware timer settings.

## Negative control

A separate run forces the TX data pair low. The checker reported a mismatch on preamble byte -8, pair 0, at 490 ns and returned exit code 1. A missed injection would return 2. Both original and clean runs detected the injected error. This deliberate failure is outside the merged coverage figures.

## Coverage

The merged full-profile report gives **92.49% total code coverage by file** using the simulator's filtered view. The individual categories below are totals over the eight RTL files.

| Metric | Hit | Active | Missed |
| --- | ---: | ---: | ---: |
| Statements | 432 | 434 | 2 |
| Branches | 280 | 282 | 2 |
| FSM states | 23 | 23 | 0 |
| FSM transitions | 39 | 55 | 16 |
| FEC condition terms | 102 | 106 | 4 |
| FEC expression terms | 23 | 25 | 2 |
| Toggle bins | 2,316 | 2,808 | 492 |

The uncovered statement and branch pairs are the invalid-count fallback of the byte-mask function and an inner host-command case handled earlier by the response decoder. Valid stored byte counts range from one through four. State coverage is complete. Transition, toggle, condition and expression coverage remain incomplete. The metric does not measure protocol compliance.

## Board-specific simulation

The Questa board bench runs the native datapath, responder, management and pin registers with a digital PHY model. It compares returned frames of 60, 61, 62, 63, 128, 513 and 1,514 bytes at both speeds. It also checks suppressed replies, a bad FCS, station filtering, counter clearing, link loss and advertisement selection. Modeled return delays were 18.2 ns at 100 Mb/s and 6 ns at 10 Mb/s, relative to an ideal reference. The management timers were shortened for this bench.

A separate XSim test uses the board top and UNISIM primitives with an observer in place of VIO. It checks startup, idle outputs and the advertisement switch. The 100 observed reference periods were 20 ns with 10 ns high time. The modeled MAC edge followed the reference output edge by 2.9 ns.

The [routed timing report](timing.md) covers the implementation constraints. The [physical validation record](validation.md) covers the real PHY, peer and cable.
