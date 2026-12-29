# AnadoLogic 10/100 Ethernet MAC

**Full-duplex RMII Ethernet with 32-bit AXI4-Stream frame ports and optional AXI4-Lite control**

`anl_ethernet_10_100` · Engineering preview · 29 December 2026

[**Open the datasheet (PDF)**](docs/anl_ethernet_10_100_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [Release notes](CHANGELOG.md)

**[Receive FIFO correction and retest](reports/fifo_fix.md)** · Rebuild earlier integrations. The PDF covers the original preview. Use the retest report for current hardware and resource figures.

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

The corrected design filtered 14,560 interleaved foreign frames per speed plus a final negative test and passed 11 more transfers after reset and renegotiation. The [earlier board report](reports/validation.md) records a separate physical cable disconnect on the original image. AXI4-Lite was simulated and synthesized. Hardware measurements cover the native design with one link partner. No sustained throughput figure is claimed.

<p align="center">
  <a href="docs/images/nexys-a7.png"><img src="docs/images/nexys-a7.png" width="330" alt="Nexys A7-100T with USB-JTAG and Ethernet connected and the link indicators illuminated."></a><br>
  <em>Nexys A7-100T validation setup. Select the photograph for the full-resolution view.</em>
</p>

## Inspect the evidence

| Report | What to look for |
| --- | --- |
| [FIFO correction and retest](reports/fifo_fix.md) | Fault reproduction, synthesis regression, implementation and hardware scope. |
| [Nexys A7 results](reports/fifo_nexys_a7.csv) | Corrected native MAC at both speeds, destination filtering, reset and recovery. |
| [Earlier implementation](reports/timing.md) | Clock phases, pin model and original board assumptions. |
| [Earlier board tests](reports/validation.md) | Setup photograph, original cable pull and earlier test history. |

## Commercial IP

The synthesizable source, self-checking benches, build scripts, board design and PC tests are part of the private engineering project. This public repository contains documentation and measured results. [Contact AnadoLogic](mailto:info@anadologic.com) for commercial access and license terms.

[AnadoLogic](https://www.anadologic.com/) · [Documentation notice](NOTICE.md)
