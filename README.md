# AnadoLogic 10/100 Ethernet MAC

**Full-duplex RMII Ethernet with 32-bit AXI4-Stream frame ports and optional AXI4-Lite control**

`anl_ethernet_10_100` · v1.0.0 · 30 December 2026

[**Open the datasheet (PDF)**](docs/anl_ethernet_10_100_datasheet.pdf) · [Download v1.0.0 documentation](https://github.com/anadologic/anl_ethernet_10_100_docs/releases/download/v1.0.0/anl_ethernet_10_100_docs_v1.0.0.zip) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [License](LICENSE) · [Release notes](CHANGELOG.md)

Connect FPGA logic directly to a 10 or 100 Mb/s Ethernet PHY. Supply a destination address, source address, length or EtherType and payload. The VHDL-93 MAC adds the preamble, minimum-frame padding, frame check sequence (FCS) and interframe gap. On receive, it verifies each complete frame before presenting it to your logic. The package includes synthesizable source, a Vivado IP Catalog package for the AXI4-Lite wrapper and self-checking tests for Vivado XSim and QuestaSim.

![Separate transmit and receive packet buffers connect AXI4-Stream logic to RMII. An optional PHY manager negotiates link speed over MDIO.](docs/images/architecture.svg)

## Choose an interface

| | Native MAC | AXI4-Lite wrapper |
| --- | --- | --- |
| Top level | `anl_ethernet_10_100` | `anl_ethernet_10_100_axil` |
| Control | Synchronous inputs from FPGA logic | 32-bit register bank with byte enables |
| Packet data | Independent 32-bit TX and RX streams | Same two streams. Software configures the data paths separately. |
| PHY management | Supply link and speed, or add the LAN8720A manager | Integrated LAN8720A manager with host MDIO commands |
| Status | Eight event pulses and ten 32-bit counters | Ten counters and eleven sticky interrupt sources on one level output |
| Startup | Both directions enabled by default | Configure the station address, then enable TX and RX |

Both interfaces use a continuous 50 MHz clock at either speed. The default buffers provide 4 KiB per direction. TX accepts 14 to 1,514 bytes. RX returns 60 to 1,514 bytes including padding and excluding FCS.

![A 61-byte frame takes 16 transfers. The last transfer carries one byte and remains stable during backpressure.](docs/images/timing.svg)

This core handles raw Layer 2 frames. It does not implement Gigabit Ethernet, half duplex, jumbo frames, PAUSE processing, DMA, ARP, IP, UDP or TCP offload.

## What passed on hardware?

**58,200 of 58,200 replies matched byte for byte** at two speeds while unrelated frames were mixed into the traffic. A Nexys A7-100T with an onboard LAN8720A connected directly to a PC. The host and FPGA independently checked the link speed and counted frames.

| Mixed-traffic test | 10 Mb/s full duplex | 100 Mb/s full duplex |
| --- | ---: | ---: |
| Verified replies | 29,100 | 29,100 |
| Reply bytes | 22,901,700 | 22,901,700 |
| Lengths excluding FCS | 60–1,514 bytes | 60–1,514 bytes |
| Passes per length | 20 | 20 |
| Interleaved frames for another station | 14,560 | 14,560 |
| PHY, length, FCS, overflow and TX rejection counts | All zero | All zero |

After a reset and renegotiation, 11 more transfers matched. The hardware results cover the native design with one link partner. The AXI4-Lite wrapper contains the same MAC and PHY manager. It was simulated and implemented and has not run on a board. No sustained throughput figure is claimed. See the [board report](reports/validation.md) and the [measurements](reports/fifo_nexys_a7.csv).

**Using a preview build?** Rebuild designs made before 29 December 2026 to pick up the [receive buffer correction](reports/fifo_fix.md).

<p align="center">
  <a href="docs/images/nexys-a7.png"><img src="docs/images/nexys-a7.png" width="330" alt="Nexys A7-100T with USB-JTAG and Ethernet connected and the link indicators illuminated."></a><br>
  <em>Nexys A7-100T validation setup. Select the photograph for the full-resolution view.</em>
</p>

## Inspect the evidence

| Report | Highlights |
| --- | --- |
| [Verification](reports/verification.md) | Ten regression cases and a board bench passed in QuestaSim and Vivado XSim. Includes a fault-injection study and code coverage. |
| [Utilization](reports/utilization.md) | Synthesis of the AXI4-Lite wrapper and the routed board design, itemized by block. |
| [Post-route timing](reports/timing.md) | The board design met 50 MHz. Review the clock phases, RMII pin timing and assumed board delays. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, the IP Catalog checks across nine AMD families and a procedure for repeating the board test. |
| [Receive buffer correction](reports/fifo_fix.md) | The defect in the first preview, its cause and the retest. |

## Commercial IP

The licensed package includes the VHDL-93 source, the Vivado IP Catalog package, self-checking tests, Vivado build scripts, the Nexys A7 design and the PC test programs. Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it.

The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law. This public repository contains documentation and test results. [Contact AnadoLogic](mailto:info@anadologic.com) to purchase.

[AnadoLogic](https://www.anadologic.com/) · [Documentation notice](NOTICE.md)
