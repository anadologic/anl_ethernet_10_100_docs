# AnadoLogic 10/100 Ethernet MAC release notes

## Receive FIFO correction · 29 December 2026

Rebuild earlier integrations to correct read accounting when a frame is discarded during an active read. No port or register changes. The corrected MAC passed the new post-synthesis regression and Nexys A7 mixed-traffic tests at 10 and 100 Mb/s. See [results and limits](reports/fifo_fix.md).

## Engineering preview · 29 December 2026

The first public documentation set describes the full-duplex 10/100 RMII MAC, its optional LAN8720A manager, the AXI4-Lite control wrapper and the Nexys A7-100T example. The [datasheet](docs/anl_ethernet_10_100_datasheet.pdf) summarizes the stream contract, management interface and test evidence.

### Tested configurations

| Evidence | Scope |
| --- | --- |
| [QuestaSim](reports/verification.md) | VHDL-93 RTL and VHDL-2008 benches. Both speeds, concurrent TX and RX, packet sizes, errors, PHY control and AXI4-Lite. |
| [Implementation](reports/timing.md) | Vivado 2023.2, XC7A100T. Native design routed with a 50 MHz MAC clock. [Resource counts](reports/utilization.md) also cover AXI4-Lite synthesis. |
| [Physical board](reports/validation.md) | Native MAC, LAN8720A, full-duplex link at both speeds, directed Ethernet replies, filtering and physical cable recovery. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, independent offline checks and the procedure for repeating a cable test. |

### Integration notes

- Packet data always moves on AXI4-Stream. A memory-mapped system needs its own packet source and sink.
- Full duplex requires a compatible link partner. Keep the 50 MHz reference running during reset and at 10 Mb/s.
- The station filter supports exact unicast, optional broadcast and promiscuous mode. A VLAN tag takes space inside the existing size limit.
- The demo uses a local test MAC and EtherType. Assign a unique address before integrating into a network.
- Functional cable results do not establish line-rate performance or electrical compliance. The board test did not include the AXI4-Lite wrapper or an external processor.

This preview has no assigned commercial release number. See the [documentation notice](NOTICE.md).
