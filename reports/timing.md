# Nexys A7-100T timing

> **Historical build.** This is the original engineering record. See the [FIFO correction and retest](fifo_fix.md) for the current bitstream, measurements and regression results.

**All specified timing constraints passed** for the native validation design routed on 28 December 2026. Vivado 2023.2 build 4029153 targeted `xc7a100tcsg324-1`. The design includes the MAC, LAN8720A manager, board I/O, test responder, VIO and JTAG debug hub. The [image identifiers](reproduction.md#image-identification) link the measurements to the [physical board run](validation.md).

## Worst post-route slack

Positive values are remaining margins under the specified constraints. All values are in nanoseconds.

| Path | Setup | Hold |
| --- | ---: | ---: |
| Whole design including JTAG | +2.338 | +0.015 |
| RXD0 | +2.341 | +1.147 |
| RXD1 | +2.395 | +1.097 |
| CRS_DV | +2.376 | +1.116 |
| RX_ER | +2.338 | +1.149 |
| TXD0 | +4.781 | +7.527 |
| TXD1 | +4.771 | +7.536 |
| TX_EN | +4.795 | +7.513 |

The minimum hold margin is on a TCK path inside the generated JTAG debug hub. The tightest hold path among the seven RMII pins has +1.097 ns of slack. Total negative setup and hold slack were zero. Worst pulse-width slack was +3.000 ns. All four debug bus skew checks passed with at least +19.081 ns slack. All 5,429 routable nets were fully routed with zero routing errors.

## Clock generation and pin model

The [Digilent schematic, sheet 5](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7-sch.pdf#page=5) shows reference-clock input mode. The board design uses the 100 MHz oscillator, an MMCM with a 1 GHz VCO and two related 50 MHz clocks. The FPGA supplies a continuous reference at both link speeds. All 30 pin assignments were checked against the Nexys A7-100T master constraints.

| Nominal time | Event |
| ---: | --- |
| 0 ns | TX registers launch data and enable |
| 10 ns | [Forwarded ODDR reference](https://docs.amd.com/r/2023.2-English/ug903-vivado-using-constraints/Example-Six-Forwarded-Clock-Driven-by-ODDR) rises at the modeled output clock |
| 13 ns | MAC clock rises, 234° from the TX clock |
| 20 ns | Next TX launch |
| 30 ns | Next rising reference edge |
| 33 ns | MAC captures RX data launched by the PHY on the 10 ns edge |

The I/O model uses the [Microchip LAN8720A data sheet, DS00002165B](https://ww1.microchip.com/downloads/aemDocuments/documents/UNG/ProductDocuments/DataSheets/LAN8720A-LAN8720Ai-Data-Sheet-DS00002165.pdf#page=61). The PCB allowances below are estimates. They were not measured on this board.

### Receive

PHY clock-to-output is 3 to 14 ns. The model adds 0 to 1.2 ns for the combined outward clock and return data traces. Input delays are therefore 3.0 to 15.2 ns relative to the forwarded clock at the FPGA pin.

The first internal edge after an external launch is only 3 ns later. The valid sampling edge is one cycle later. The RX-only setup adjustment selects the 33 ns edge for a launch at 10 ns. Hold is checked against the next PHY launch at 30 ns. This gives a 23 ns setup edge separation and a 3 ns hold separation. The MAC still samples every 20 ns. The build checks both relationships on all four RX pins.

### Transmit

The PHY requires 4 ns setup and 1.5 ns hold. The model adds 0.5 ns of relative board skew in either direction. Output delay constraints are +4.5 ns and -2.0 ns. TX launches half a reference period before the PHY sampling edge. The checks verify +10 ns and -10 ns edge differences on TXD0, TXD1 and TX_EN.

### Management

The management engine supplies 1 MHz MDC during transfers. Registered outputs and the MDIO input to its first sampling register have separate 15 ns maximum datapath budgets.

| Path | Slack, ns |
| --- | ---: |
| MDC output | +8.111 |
| MDIO output data | +9.287 |
| MDIO tri-state control | +6.880 |
| MDIO input | +11.232 |
| PHY reset output | +7.653 |

These checks bound internal paths. A board integration also needs to account for pull-ups, trace loading, MDIO turnaround and the actual PHY timing.

## Diagnostics and limits

- Synthesis and implementation finished with zero critical warnings and zero errors. Timing checks found zero unclocked registers and zero unconstrained internal endpoints.
- CPU reset and SW0 use synchronizers. LEDs have no external capture clock. The reference output carries its generated clock. MDIO is reported with partial input delay because its first sampler uses a maximum-only datapath constraint. A second sampling stage follows.
- The clock-domain crossing report contained 11 informational CDC-3 entries and two informational CDC-9 entries. Post-route DRC listed three PDCN-1569 and one RTSTAT-10 warnings. Methodology reported four LUTAR-1 warnings. The listed cells and nets were in the generated debug hub.
- The RX hold adjustment is applied during implementation. Synthesis reports that it ignores this option. The FIFO stores valid byte count minus one in two bits, allowing synthesis to discard the redundant high bit of the one-to-four input count.

These results apply to this device and constraint model. Recalculate I/O delays and capture phase for each board. No maximum frequency sweep, analog clock measurement or post-route AXI4-Lite timing result is claimed.
