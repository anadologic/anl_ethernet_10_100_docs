# Ethernet MAC utilization

> **Historical build.** This is the original engineering record. See the [FIFO correction and retest](fifo_fix.md) for the current bitstream, measurements and regression results.

The two builds answer different sizing questions. The separately synthesized wrapper retains programmable controls. The routed board design uses a fixed station address and includes debug logic. Use the row that matches the integration.

## AXI4-Lite synthesis

Vivado 2023.2 synthesized `anl_ethernet_10_100_axil` out of context on 28 December 2026 for `xc7a100tcsg324-1`. Both buffers were set to 1,024 words. This configuration includes both frame streams, the native MAC, counters, the control slave and the LAN8720A manager.

| Hierarchy | LUTs | Registers | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: |
| AXI4-Lite top with all children | 1,230 | 1,151 | 2 | 0 |
| Native MAC in this build | 947 | 781 | 2 | 0 |
| PHY manager in this build | 226 | 180 | 0 | 0 |

Both memories inferred block RAM. There were no black boxes. There are no board pads, clock generators, debug instruments, processor, DMA or external I/O constraints in this estimate. The component rows are included in the total.

## Native board design after routing

The Nexys A7-100T image used for [physical validation](validation.md) contains the native MAC, PHY manager, responder, board controls, VIO and debug hub. The 50 MHz clock is derived from the board's 100 MHz input.

| Routed hierarchy | LUTs | Flip-flops | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: |
| Complete board image | 2,598 | 4,230 | 2 | 0 |
| Fixture including MAC, manager and responder | 830 | 1,120 | 2 | 0 |
| Native MAC inside the fixture | 588 | 731 | 2 | 0 |
| PHY manager | 157 | 139 | 0 | 0 |
| Test responder | 85 | 164 | 0 | 0 |
| VIO | 1,302 | 2,362 | 0 | 0 |
| Debug hub | 448 | 741 | 0 | 0 |

The full image uses 4.10% of the target's LUTs, 3.34% of its registers, 1.48% of its block RAM tiles, 30 I/O pads, one MMCM and four global clock buffers. Hierarchical rows overlap. The VIO and hub together account for 1,750 LUTs and 3,103 flip-flops.

The 588-LUT MAC row reflects this specific integration. Constant controls, unused outputs, hierarchy optimization and implementation stage affect the count. A standalone design retaining runtime configuration may map differently. The difference between the two top-level builds does not isolate the cost of the register bank.

## Buffer sizing

TX and RX independently accept depths of 512 through 16,384 words, including non-power-of-two depths. Each RAM slot stores a 32-bit word plus three metadata bits. The output register sits outside that array. A 1,514-byte frame occupies 379 slots. Check both depth and downstream service latency. An RX source cannot be backpressured on the cable.

The two RAMB36 figures above apply to the default depths. Re-run synthesis for a different device, depth or feature selection. See [timing](timing.md) and [reproduction](reproduction.md).
