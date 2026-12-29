# Nexys A7-100T Ethernet validation

> **Historical build.** This is the original engineering record. See the [FIFO correction and retest](fifo_fix.md) for the current bitstream, measurements and regression results.

**Final two-speed test passed on 29 December 2026.** The PC verified 58,200 replies byte for byte. Both the PC and FPGA reported the negotiated speed. All measured MAC error counters, NIC error and discard deltas, and capture-driver drops were zero during the final traffic windows.

[Download the 13 test records (CSV)](nexys_a7_20261229.csv) · [Build and repeat the tests](reproduction.md) · [Review the earlier timeout](#earlier-timeout-and-replay)

## Hardware setup

<a href="../docs/images/nexys-a7.png"><img src="../docs/images/nexys-a7.png" width="420" alt="Powered Nexys A7-100T on the bench with the USB programming and Ethernet cables connected. Green link LEDs are visible at the RJ45 jack."/></a>

*AnadoLogic bench photograph. The USB and RJ45 cables are connected and the link indicators are lit. The packet counts come from the host checker and FPGA counters.*

| Component | Configuration |
| --- | --- |
| FPGA board | Digilent Nexys A7-100T, Artix-7 XC7A100T. PCB revision was not recorded. |
| PHY | Onboard LAN8720A, address 1, 50 MHz reference from the FPGA |
| Link partner | Realtek PCIe GbE Family Controller, direct cable, automatic negotiation |
| Host | Windows, Python 3.13.5, WinPcap 4.1.3 |
| Instrumentation | Vivado 2023.2, USB-JTAG and VIO. The [tested image](reproduction.md#image-identification) was loaded into volatile FPGA memory. |
| Datapath | Native MAC, autonomous PHY manager and hardware responder. No processor in the packet path. |

The board runs the native interface. AXI4-Lite has separate [simulation](verification.md) and [synthesis](utilization.md) evidence.

## Test protocol

The PC sends raw, untagged frames addressed to `02:00:00:00:00:01` with EtherType `0x88B5` and payload marker `A7 01`. The responder swaps the two addresses, changes the marker to `A7 02`, preserves the remaining bytes and transmits a new frame. The MAC regenerates the FCS. The host verifies complete returned bytes and ordering. No IP assignment, ping or transport protocol is involved.

All reported lengths run from destination address through the end of the payload or padding. The PC adapter handles FCS. A 60-byte host frame therefore occupies 64 bytes on the wire before accounting for preamble, delimiter and gap.

The first check covered 11 lengths of 60, 61, 62, 63, 64, 128, 256, 512, 1,024, 1,280 and 1,514 bytes. One round totals 5,024 bytes. The 100 Mb/s snapshot includes an initial round followed by 100 more rounds. The 10 Mb/s snapshot includes 100 rounds. The MAC and PC agreed on 1,111 and 1,100 replies respectively.

## Final two-speed run

The runner set one full-duplex advertisement at a time through VIO, reset the fixture and confirmed the resulting link on both endpoints. In each pass the PC shuffled all 1,455 lengths from 60 through 1,514 bytes. The client used seed `0xE101`, generated new payload bytes, sent groups of up to 16 frames and checked every expected response before proceeding.

| Measurement | 10 Mb/s | 100 Mb/s |
| --- | ---: | ---: |
| Passes at each length | 20 | 20 |
| PC unicast frames sent | 29,103 | 29,103 |
| Accepted RX frames at the MAC | 29,102 | 29,102 |
| Accepted RX bytes | 22,901,820 | 22,901,820 |
| Frames ignored by the responder | 2 | 2 |
| Replies queued and TX frames completed | 29,100 | 29,100 |
| PC replies checked / expected | 29,100 / 29,100 | 29,100 / 29,100 |
| Verified reply bytes | 22,901,700 | 22,901,700 |
| RX PHY, length, FCS and overflow errors | 0 | 0 |
| TX rejections | 0 | 0 |
| NIC RX and TX errors or discards | 0 | 0 |
| Packet capture drops | 0 | 0 |

### Why the frame counts differ

One pass contains `1,455 × (60 + 1,514) / 2 = 1,145,085` bytes. Twenty passes produce 22,901,700 bytes per direction. The host then sends three additional 60-byte frames at each speed.

| Deliberate input | Expected result | Observation at both speeds |
| --- | --- | --- |
| Reply marker instead of request | MAC accepts, responder ignores | No reply |
| EtherType `0x88B6` | MAC accepts, responder ignores | No reply |
| Unrelated unicast destination | MAC filters the packet | No reply |

This accounts for 29,103 transmitted requests and tests, 29,102 accepted frames and 29,100 replies. The two extra accepted frames add 120 bytes. The filter count also includes background traffic from the host. An increment alone cannot identify an individual filtered packet.

## Physical cable recovery

The operator disconnected only Ethernet, leaving USB and power attached. The link dropped, the PHY remained out of reset, and all fixture counters cleared. After reconnection both endpoints again indicated 100 Mb/s full duplex. All 11 recovery replies matched without reprogramming the FPGA or requesting a reset.

| State | VIO status | Observation |
| --- | --- | --- |
| Before unplugging | `0xE101C18E` | Full-duplex link at 100 Mb/s |
| Cable removed | `0xE101C002` | Link down, PHY released, no management fault, counters zero |
| Link restored | `0xE101C10F` | 100 Mb/s resolved again |
| After traffic | `0xE101C18E` | 11 RX, 11 TX and 5,024 bytes each way |

The board example deliberately resets its packet path on detected link loss. The [standalone MAC](../docs/native.md#link-changes-and-counters) retains complete queued frames unless the integrator resets it.

At the end of the final two-speed test, the runner restored SW0 control and verified another 11 replies at 100 Mb/s. Recovery checks are separate from the 58,200 replies above.

## Earlier timeout and replay

The first extended 100 Mb/s attempt timed out waiting for a 1,094-byte response on pass 19. That attempt **failed the PC check**. VIO showed 27,438 RX frames and 27,438 TX frames with 21,592,181 bytes in each direction. The cumulative PC receive totals at that point matched the combined earlier FPGA counts at 61,681 packets and 47,803,923 bytes. Four cumulative PC transmit errors were visible after multiple link changes. That run lacked per-window error measurements, so the error times are unknown.

The PC client then requested prompt delivery on its [WinPcap capture handle](https://www.winpcap.org/docs/docs_412/html/group__wpcapfunc.html), collected driver drops and compared NIC counters at the beginning and end of each traffic window. The same 100 Mb/s sequence passed on replay. The final run then passed at both speeds with the same FPGA image. The initial timeout is consistent with a host capture issue. The evidence cannot determine the precise cause.

## Reading the CSV

- Each row is a recorded test stage or checkpoint. Rows are in run order. Use only `final_10` and `final_100` to reproduce the headline totals.
- `expected_replies` is the planned count. The timed-out row has no complete host verification count. Blank counter fields mean the measurement was unavailable. Zero is an observed value.
- `mac_rx_accepted` counts committed packets. `ignored` counts accepted frames discarded by the responder. `filtered_total` is a snapshot since the last reset, including unrelated traffic. NIC columns are deltas within instrumented traffic windows.
- `vio_status` contains signature `0xE101` and the 16 LED bits. Bits 2 and 3 indicate link and 100 Mb/s. Bit 4 indicates a management fault. Bits 9–13 show sticky RX and TX errors. Bit 0 changes with the heartbeat.
- The CSV preserves the failed attempt separately. The `host_replay_100` FPGA snapshot was taken before the next fixture reset.

## Scope

This is a functional test with one board, one PHY and one directly connected NIC. Host packet grouping does not determine wire throughput or minimum spacing. The tests do not establish electrical compliance, long-duration endurance, operation across temperature and voltage corners or interoperability with other link partners. Bad-FCS injection and precise gap checks are covered in [RTL simulation](verification.md).
