# AnadoLogic 10/100 Ethernet MAC

**Full-duplex RMII Ethernet with 32-bit AXI4-Stream frame ports and optional AXI4-Lite control**

`anl_ethernet_10_100` · Engineering preview · 29 December 2026

[**Open the datasheet (PDF)**](docs/anl_ethernet_10_100_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [Release notes](CHANGELOG.md)

Connect FPGA logic directly to a 10 or 100 Mb/s Ethernet PHY. Supply a destination address, source address, length or EtherType and payload. The VHDL-93 MAC adds the preamble, minimum-frame padding, frame check sequence (FCS) and interframe gap. On receive, it verifies each complete frame before presenting it to your logic.

![Separate transmit and receive packet buffers connect AXI4-Stream logic to RMII. An optional PHY manager negotiates link speed over MDIO.](docs/images/architecture.svg)

## Choose an interface

| | Native MAC | AXI4-Lite wrapper |
| --- | --- | --- |
| Control | Synchronous inputs from FPGA logic | 32-bit register bank with byte enables |
| Packet data | Independent 32-bit TX and RX streams | Same two streams. Software configures the data paths separately. |
| PHY management | Supply link and speed, or add the LAN8720A manager | Integrated LAN8720A manager with host MDIO commands |
| Status | Eight event pulses and ten 32-bit counters | Ten counters and eleven sticky interrupt sources on one level output |
| Startup | Both directions enabled by default | Configure the station address, then enable TX and RX |

Both interfaces use a continuous 50 MHz clock at either speed. The default buffers provide 4 KiB per direction. TX accepts 14 to 1,514 bytes. RX returns 60 to 1,514 bytes including padding and excluding FCS.

![A 61-byte frame takes 16 transfers. The last transfer carries one byte and remains stable during backpressure.](docs/images/timing.svg)

This core handles raw Layer 2 frames. It does not implement Gigabit Ethernet, half duplex, jumbo frames, PAUSE processing, DMA, ARP, IP, UDP or TCP offload.

## What was tested?

**58,200 of 58,200 replies matched byte for byte** in the final two-speed cable run. A Nexys A7-100T with an onboard LAN8720A connected directly to a PC. The host and FPGA independently checked the link speed and counted frames.

| Final test | 10 Mb/s full duplex | 100 Mb/s full duplex |
| --- | ---: | ---: |
| Verified replies | 29,100 | 29,100 |
| Reply bytes | 22,901,700 | 22,901,700 |
| Lengths excluding FCS | 60–1,514 bytes | 60–1,514 bytes |
| Passes per length | 20 | 20 |
| PHY, length, FCS, overflow and TX rejection counts | All zero | All zero |

The native design also recovered after a physical cable disconnect and passed 11 more transfers. The [board report](reports/validation.md) includes an earlier PC capture timeout and the successful replay. AXI4-Lite was simulated and synthesized. Hardware measurements cover the native design with one link partner. No sustained throughput figure is claimed.

<p align="center">
  <a href="docs/images/nexys-a7.png"><img src="docs/images/nexys-a7.png" width="330" alt="Nexys A7-100T with USB-JTAG and Ethernet connected and the link indicators illuminated."></a><br>
  <em>Nexys A7-100T validation setup. Select the photograph for the full-resolution view.</em>
</p>

## Inspect the evidence

| Report | What to look for |
| --- | --- |
| [Utilization](reports/utilization.md) | The separately synthesized AXI4-Lite design used 1,230 LUTs, 1,151 registers and two RAMB36 blocks. See the routed native and debug counts separately. |
| [Post-route timing](reports/timing.md) | Setup and hold slack on all seven RMII data and control pins, clock phase and board assumptions. |
| [Verification](reports/verification.md) | QuestaSim test matrix, independent frame checks, negative controls and 92.49% total RTL code coverage by file. |
| [Hardware validation](reports/validation.md) | Board photograph, counter reconciliation, recovery and [measured results in CSV](reports/nexys_a7_20261229.csv). |
| [Reproduction](reports/reproduction.md) | Input fingerprints, fresh builds and steps for repeating the measurements with the implementation. |

## Commercial IP

The synthesizable source, self-checking benches, build scripts, board design and PC tests are part of the private engineering project. This public repository contains documentation and measured results. [Contact AnadoLogic](mailto:info@anadologic.com) for commercial access and license terms.

[AnadoLogic](https://www.anadologic.com/) · [Documentation notice](NOTICE.md)
