# Ethernet MAC verification

[Overview](../README.md) · [Board results](validation.md) · [Reproduction](reproduction.md)

**v1.0.0 passed in QuestaSim 10.7c and Vivado XSim 2023.2 on 30 December 2026.** All ten regression cases and the board bench passed in both simulators. QuestaSim compiled the RTL as VHDL-93 and the self-checking benches as VHDL-2008. All runs use 1 ps resolution and a 20 ns clock period.

## Regression matrix

The quick profile runs the first six cases with directed frame lengths. The full profile adds exhaustive length sweeps, other buffer depths and the production management timers.

| Case | Configuration and checks | Observed |
| --- | --- | --- |
| `mac` | 1,024 words per buffer. Both speeds, all TX input lengths from 14 through 1,514 bytes, boundaries, stalls, errors and resets | 3,191 TX and 3,225 RX frame comparisons |
| `duplex100` | Concurrent independent data streams, 100 Mb/s, 96-bit TX gap | 128 frames each way |
| `duplex10` | Concurrent independent data streams, 10 Mb/s, ten samples per pair | 128 frames each way |
| `phy` | ID revision, missing device, invalid advertisement, short polls, manual commands, restart and reset | All checks passed |
| `axil` | 64 reset cycles and 1,000 idle poll cycles | 54 writes, 114 reads and 72 MDIO transfers |
| `fifo` | A discarded frame overlapping reads of an earlier frame | 64 overlaps and 1,600 words |
| `minimum` | 512 words per buffer | 125 TX and 157 RX comparisons |
| `odd` | 517 words per buffer | 125 TX and 157 RX comparisons |
| `maximum` | 16,384 words per buffer | 125 TX and 241 RX comparisons |
| `timers` | 1,250,000 reset cycles and 500,000 idle poll cycles | 54 writes, 1,093 reads and 59 MDIO transfers |

Frame totals count payload comparisons. Intentionally discarded frames have separate outcome checks. AXI counts are the completed test transactions before the final reset check.

## What the checkers observe

### Packet and wire data

The reference model computes the Ethernet CRC independently with a left-shifting implementation. It checks the nine ASCII digits `123456789` against `0xCBF43926`. The RTL uses the reflected polynomial. The wire model drives individual two-bit RMII symbols. The checker compares preamble, delimiter, payload, zero padding, FCS, transmit gap and pair repetition at both rates. It checks every accepted RX byte, final byte mask, packet boundary and response to downstream stalls. The deterministic stall sequence starts from `0x5A17`.

Two distinct streams exercise simultaneous TX and RX with 60 to 63 body bytes, TX storage saturation, variable RX stalls and a 96-bit gap. The stall seed is 26,713.

### Error cases and recovery

| Stimulus | Checked behavior |
| --- | --- |
| Missing or invalid final byte mask, partial word before the last, undersized TX header, oversized TX input | Reject the offending frame, discard its buffered data and recover for the next packet |
| Short or malformed preamble, leading idle pairs, toggling CRS_DV at the tail | Accept supported encoding and reject malformed input |
| RX_ER during the packet, between 10 Mb/s sample enables or in idle after FCS | Classify active errors without rejecting a completed frame for an idle pulse |
| Incorrect FCS, runt, overlength, misaligned ending | Drop before stream visibility and account for the correct error |
| Destination mismatch in each of the 48 address bits, broadcast and promiscuous modes | Apply the selected rule. The setting is sampled at the start of a frame |
| Buffer overflow before the final word, at the final word, and with room returning before the end of the frame | Drop the frame, count one overflow and deliver later frames intact |
| One-clock reset at 64 points of a looped frame, with and without an unfinished input packet | No leftover data, length or counts. The next frame passes, including the maximum length |
| Link or speed change | Observe the packet boundary, recovery state and event counts |

### Management and registers

The PHY model checks 1 MHz MDC timing, management header and address, data, read turnaround and output ownership. Tests cover the settling time after PHY reset, missing acknowledgement, a wrong identifier in either ID register, masked revision bits, unsupported speed resolution, a brief link loss latched by the PHY and request arbitration. A regression checks restart during PHY discovery so a completed stale transaction cannot restore the old state.

AXI4-Lite tests exercise AW-first, W-first and simultaneous writes, backpressured responses, byte strobes, invalid accesses, reserved bits, filter settings, link control, counters and interrupt behavior. They include an event that coincides with its own clear. The default-timer case repeats the checks using the hardware timer settings.

## Vivado XSim regression

The XSim script runs the same ten cases and the board bench. Every pass message matched Questa, including the frame and transaction counts. XSim supplies no coverage figure here.

Run `vivado -mode batch -source sim/xsim.tcl` from the implementation project root, or add `-tclargs quick` for the first six cases. Look for `ETHERNET XSIM PASS`. XSim itself can exit with code 0 after a failed assertion, so the script checks the transcript of each case and sets the exit code.

## Injected RTL faults

For v1.0.0, 99 isolated copies of the RTL each received one fault. The quick Questa profile rejected 96 of them with exit code 1.

| Source | Faults | Examples |
| --- | ---: | --- |
| Packet buffer | 10 | Read accounting during a discard, room limit off by one, rollback of a rejected frame, state kept after reset |
| Transmitter | 19 | Preamble, padding, FCS and gap length, size limits, byte masks, link and speed sampling, state kept after reset |
| Receiver | 24 | Preamble, size, alignment, FCS and address checks, RX_ER, overflow, missing discard, state kept after reset |
| Counters | 3 | Event lost during a clear, wrong byte count |
| PHY management | 21 | Turnaround, sampling edge, acknowledgement, identifiers, mode selection, link latch, restart, reset and settling time |
| AXI4-Lite | 22 | Byte strobes, reserved bits, busy and access errors, interrupt mask and priority, filter controls, state kept after reset |

The three that passed do not change the function of the MAC. Two leave a sample delay counter running for up to nine clocks after a reset. The third changes a branch that no valid byte count can reach. The benches of the engineering preview missed 20 of the other 96. The new checks listed in the [release notes](../CHANGELOG.md) close those gaps. In each case the RTL already behaved correctly. These runs are outside the coverage results below.

`vsim -c -do "do sim/run.do fault"` is a separate negative control. It forces the TX data pair low. The checker reports a mismatch on the first preamble pair at 490 ns and returns exit code 1.

## Synthesized buffer test

Behavioral simulation did not expose the [buffer defect](fifo_fix.md) of the first preview. The netlist check therefore synthesizes the buffer in Vivado and repeats the `fifo` case on the resulting netlist in XSim. It passed for v1.0.0 with 64 overlaps and 1,600 words.

## Coverage

The merged full-profile report gives **93.45% total code coverage by file** using the simulator's filtered view. The individual categories below are totals over the eight RTL files.

| Metric | Hit | Active | Missed |
| --- | ---: | ---: | ---: |
| Statements | 431 | 433 | 2 |
| Branches | 287 | 289 | 2 |
| FSM states | 23 | 23 | 0 |
| FSM transitions | 41 | 55 | 14 |
| FEC condition terms | 104 | 108 | 4 |
| FEC expression terms | 23 | 25 | 2 |
| Toggle bins | 2,441 | 2,828 | 387 |

The uncovered statement and branch pairs are the invalid-count fallback of the byte-mask function and an inner host-command case handled earlier by the response decoder. Valid stored byte counts range from one through four. State coverage is complete. Transition, toggle, condition and expression coverage remain incomplete. The metric does not measure protocol compliance.

## Board-specific simulation

The board bench runs the native datapath, responder, management and pin registers with a digital PHY model. It compares returned frames of 60, 61, 62, 63, 128, 513 and 1,514 bytes at both speeds. It also checks suppressed replies, a bad FCS, station filtering, counter clearing, link loss and advertisement selection. Modeled return delays were 18.2 ns at 100 Mb/s and 6 ns at 10 Mb/s, relative to an ideal reference. The management timers were shortened for this bench.

A separate XSim test uses the board top and UNISIM primitives with an observer in place of VIO. It checks startup, idle outputs and the advertisement switch. The 100 observed reference periods were 20 ns with 10 ns high time. The modeled MAC edge followed the reference output edge by 2.9 ns.

The [routed timing report](timing.md) covers the implementation constraints. The [physical validation record](validation.md) covers the real PHY, peer and cable.
