# AnadoLogic 10/100 Ethernet MAC release notes

## 1.0.0 · 30 December 2026

First commercial release. It replaces the engineering previews below.

- **RTL.** The logic is that of the corrected preview, which passed the board tests. Nine ports of the AXI4-Lite wrapper are now declared as `std_logic_vector`. The preview used an equivalent subtype, which the Vivado IP packager rejects. The native MAC, the PHY manager and all other sources of the [tested board image](reports/reproduction.md#tested-image) are unchanged.
- **Verification.** The regression now passes in Vivado XSim 2023.2 as well as QuestaSim. New checks cover all 48 address bits, filter changes during a frame, resets at 64 points of a frame, overflow with room returning before the end of the frame, a wrong PHY identifier, the PHY settling time, a brief link loss, reserved register bits and an interrupt event that coincides with its clear. The RTL already behaved correctly in each case. See the [verification report](reports/verification.md#injected-rtl-faults).
- **Vivado IP Catalog.** The AXI4-Lite wrapper is supplied as a packaged IP with a configuration dialog and AXI4-Lite, AXI4-Stream, clock, reset and interrupt interfaces. See the [package checks](reports/reproduction.md#ip-catalog-package).
- **License.** Individuals and organizations can purchase the IP and use it with no limit on projects, products, units, sites or locations. Redistribution, resale and sharing are prohibited. The [license](LICENSE) is published with the public documentation so it can be read before purchase.

## Receive FIFO correction · 29 December 2026

Rebuild earlier integrations to correct read accounting when a frame is discarded during an active read. No port or register changes. The corrected MAC passed the new post-synthesis regression and Nexys A7 mixed-traffic tests at 10 and 100 Mb/s. See [results and limits](reports/fifo_fix.md).

## Engineering preview · 29 December 2026

The first public documentation set described the full-duplex 10/100 RMII MAC, its optional LAN8720A manager, the AXI4-Lite control wrapper and the Nexys A7-100T example.

### Integration notes

- Packet data always moves on AXI4-Stream. A memory-mapped system needs its own packet source and sink.
- Full duplex requires a compatible link partner. Keep the 50 MHz reference running during reset and at 10 Mb/s.
- The station filter supports exact unicast, optional broadcast and promiscuous mode. A VLAN tag takes space inside the existing size limit.
- The demo uses a local test MAC and EtherType. Assign a unique address before integrating into a network.
- Functional cable results do not establish line-rate performance or electrical compliance. The board test did not include the AXI4-Lite wrapper or an external processor.

The previews had no commercial release number.
