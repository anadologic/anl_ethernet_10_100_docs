# Nexys A7-100T Ethernet validation

[Overview](../README.md) · [Current records (CSV)](fifo_nexys_a7.csv) · [Earlier records (CSV)](nexys_a7_20261229.csv) · [Implementation](timing.md) · [Reproduction](reproduction.md)

**Passed at 10 and 100 Mb/s on 29 December 2026.** The PC verified 58,200 replies byte for byte while unrelated frames were mixed into the traffic. The FPGA counters and the PC agreed on every directed frame. All MAC error counters, NIC error and discard counts and capture drops were zero.

The tested image contains the engineering preview with the [receive FIFO correction](fifo_fix.md). Version 1.0.0 leaves every source file of that image unchanged, so these results apply to it. The board tests were not repeated for version 1.0.0.

## Hardware setup

<a href="../docs/images/nexys-a7.png"><img src="../docs/images/nexys-a7.png" width="420" alt="Powered Nexys A7-100T on the bench with the USB programming and Ethernet cables connected. Green link LEDs are visible at the RJ45 jack."/></a>

*AnadoLogic bench photograph. The USB and RJ45 cables are connected and the link indicators are lit. The packet counts come from the host checker and FPGA counters.*

| Component | Configuration |
| --- | --- |
| FPGA board | Digilent Nexys A7-100T, Artix-7 XC7A100T. PCB revision was not recorded. |
| PHY | Onboard LAN8720A, address 1, 50 MHz reference from the FPGA |
| Link partner | Realtek PCIe GbE Family Controller, direct cable, automatic negotiation |
| Host | Windows, Python 3.13.5, WinPcap 4.1.3 |
| Instrumentation | Vivado 2023.2, USB-JTAG and VIO. The [tested image](reproduction.md#tested-image) was loaded into volatile FPGA memory. |
| Datapath | Native MAC, autonomous PHY manager and hardware responder. No processor in the packet path. |

The board runs the native interface. The AXI4-Lite wrapper contains the same MAC and PHY manager. It has [simulation](verification.md) and [implementation](utilization.md) evidence and has not run on a board.

## Test protocol

The PC sends raw, untagged frames addressed to `02:00:00:00:00:01` with EtherType `0x88B5` and payload marker `A7 01`. The responder swaps the two addresses, changes the marker to `A7 02`, preserves the remaining bytes and transmits a new frame. The MAC regenerates the FCS. The host verifies complete returned bytes and ordering. No IP assignment, ping or transport protocol is involved.

All reported lengths run from destination address through the end of the payload or padding. The PC adapter handles FCS. A 60-byte host frame therefore occupies 64 bytes on the wire before accounting for preamble, delimiter and gap.

The runner sets one full-duplex advertisement at a time through VIO, resets the fixture and confirms the resulting link on both endpoints. Each of 20 passes shuffles all 1,455 lengths from 60 through 1,514 bytes. The client sends groups of up to 16 requests and checks every expected response before proceeding. Each pass inserts 728 frames addressed to another station.

## Mixed-traffic results

| Measurement | 10 Mb/s | 100 Mb/s |
| --- | ---: | ---: |
| PC replies checked / expected | 29,100 / 29,100 | 29,100 / 29,100 |
| Verified reply bytes | 22,901,700 | 22,901,700 |
| PC unicast frames sent | 43,663 | 43,663 |
| Accepted RX frames at the MAC | 29,102 | 29,102 |
| Accepted RX bytes | 22,901,820 | 22,901,820 |
| Frames ignored by the responder | 2 | 2 |
| TX frames completed | 29,100 | 29,100 |
| Destination drops required / measured | 14,561 / 14,688 | 14,561 / 14,615 |
| RX PHY, length, FCS and overflow errors | 0 | 0 |
| TX rejections | 0 | 0 |
| NIC RX and TX errors or discards | 0 | 0 |
| Packet capture drops | 0 | 0 |

After both sweeps the fixture was reset. It returned to automatic negotiation at 100 Mb/s, and another 11 replies matched. These recovery transfers are separate from the 58,200 replies.

### Why the frame counts differ

One pass contains `1,455 × (60 + 1,514) / 2 = 1,145,085` bytes. Twenty passes produce 22,901,700 bytes per direction. The host also sends 14,560 interleaved foreign frames and three final 60-byte frames at each speed, which gives `29,100 + 14,560 + 3 = 43,663`.

| Deliberate input | Expected result | Observation at both speeds |
| --- | --- | --- |
| Interleaved foreign unicast destination | MAC filters the packet | No reply |
| Reply marker instead of request | MAC accepts, responder ignores | No reply |
| EtherType `0x88B6` | MAC accepts, responder ignores | No reply |
| One final foreign destination | MAC filters the packet | No reply |

The two accepted extra frames add 120 bytes. The measured filter count also includes background traffic from the host.

## Earlier tests on the original image

The first campaign, also on 29 December 2026, used the image from before the FIFO correction. Its traffic contained few foreign frames, and it did not expose that defect. Its [13 records](nexys_a7_20261229.csv) remain available for the physical cable test, which was not repeated on the corrected image.

### Physical cable recovery

The operator disconnected only Ethernet, leaving USB and power attached. The link dropped, the PHY remained out of reset, and all fixture counters cleared. After reconnection both endpoints again indicated 100 Mb/s full duplex. All 11 recovery replies matched without reprogramming the FPGA or requesting a reset.

| State | VIO status | Observation |
| --- | --- | --- |
| Before unplugging | `0xE101C18E` | Full-duplex link at 100 Mb/s |
| Cable removed | `0xE101C002` | Link down, PHY released, no management fault, counters zero |
| Link restored | `0xE101C10F` | 100 Mb/s resolved again |
| After traffic | `0xE101C18E` | 11 RX, 11 TX and 5,024 bytes each way |

The board example deliberately resets its packet path on detected link loss. The [standalone MAC](../docs/native.md#link-changes-and-counters) retains complete queued frames unless the integrator resets it.

### Two-speed sweep and an earlier timeout

The final run of that campaign also verified 58,200 replies without errors. Before it, the first extended 100 Mb/s attempt timed out waiting for a 1,094-byte response on pass 19. That attempt **failed the PC check**. VIO showed 27,438 RX frames and 27,438 TX frames with 21,592,181 bytes in each direction. The cumulative PC receive totals at that point matched the combined earlier FPGA counts at 61,681 packets and 47,803,923 bytes. Four cumulative PC transmit errors were visible after multiple link changes. That run lacked per-window error measurements, so the error times are unknown.

The PC client then requested prompt delivery on its [WinPcap capture handle](https://www.winpcap.org/docs/docs_412/html/group__wpcapfunc.html), collected driver drops and compared NIC counters at the beginning and end of each traffic window. The same 100 Mb/s sequence passed on replay with the same FPGA image. The timeout is consistent with a host capture issue. The evidence cannot determine the precise cause. The timeout did not recur in the later runs of either image.

## Reading the CSV files

- Each row is a recorded test stage. In the [current records](fifo_nexys_a7.csv), use the two `mixed` rows for the headline totals. `filtered_delta` counts drops during the traffic window and `filtered_min` is the number the PC caused.
- In the [earlier records](nexys_a7_20261229.csv), rows are in run order. The timed-out row has no complete host verification count. `filtered_total` is a snapshot since the last reset, including unrelated traffic.
- `expected_replies` is the planned count. Blank counter fields mean the measurement was unavailable. Zero is an observed value. NIC columns are deltas within instrumented traffic windows.
- `mac_rx_accepted` counts committed packets. `ignored` counts accepted frames discarded by the responder.
- `vio_status` contains signature `0xE101` and the 16 LED bits. Bits 2 and 3 indicate link and 100 Mb/s. Bit 4 indicates a management fault. Bits 9–13 show sticky RX and TX errors. Bit 0 changes with the heartbeat.

## Scope

This is a functional test with one board, one PHY and one directly connected NIC. Host packet grouping does not determine wire throughput or minimum spacing. The tests do not establish electrical compliance, long-duration endurance, operation across temperature and voltage corners or interoperability with other link partners. Bad-FCS injection and precise gap checks are covered in [RTL simulation](verification.md).
