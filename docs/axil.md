# AXI4-Lite registers and interrupts

[Overview](../README.md) · [Datasheet](anl_ethernet_10_100_datasheet.pdf) · [Native packet interface](native.md#packet-interface) · [Verification](../reports/verification.md)

`anl_ethernet_10_100_axil` combines the MAC, LAN8720A manager and register bank. The CPU programs the station address, link advertisement, event masks and host PHY commands. Both 32-bit AXI4-Stream frame ports remain active interfaces to the application. A CPU that reads or writes packet memory needs separate data movement logic.

## Bus contract

- Use a continuous 50 MHz `s_axi_aclk` and synchronous active-low `s_axi_aresetn`. Hold reset through at least one rising edge. The streams, RMII logic and MDIO controller share this clock.
- Use the same `C_TX_WORDS`, `C_RX_WORDS`, `C_PHY_ADDR`, `C_RESET_CYCLES` and `C_POLL_CYCLES` settings as the [native blocks](native.md). The wrapper exposes RMII, PHY reset, MDC and the three split MDIO signals.
- Slave channels use the `s_axi_` prefix. Address ports are 8 bits, data ports 32 bits, `WSTRB` 4 bits and protection fields 3 bits. Protection inputs are ignored. Allocate a 256-byte region and use word-aligned byte offsets.
- One read and one write may be outstanding independently. AW and W are accepted in either order. Read data is sampled at the AR handshake and remains stable through a stalled response. A concurrent write commit returns the old value to the reader.
- A set `WSTRB` bit selects the corresponding byte. Unselected writable bytes retain their values. Reserved read bits return zero. Writes to reserved bits are ignored.
- Successful accesses return `OKAY`. An unaligned, unmapped or wrong-direction access returns `SLVERR`. Check both read and write responses. Illegal advertisements and invalid MDIO launches also return `SLVERR`.

## Vivado IP Catalog

The customer package includes this wrapper in its `ip/` folder as `anadologic.com:ip:anl_ethernet_10_100_axil:1.0`. Add that folder as an IP repository in Vivado. It appears in the IP Catalog and in block designs as **AnadoLogic 10/100 Ethernet MAC**.

- The `s_axi`, `s_axis_tx` and `m_axis_rx` interfaces share the clock `s_axi_aclk`. The IP declares this clock as 50 MHz, so a block design reports an error when another frequency is connected. Use an AMD SmartConnect or clock converter to reach a faster processor bus.
- `irq_o` is an active-high level interrupt.
- The RMII, PHY reset and split MDIO signals are plain ports. Connect them to pads in the board top as described in the [native guide](native.md#mdio-pad).
- The dialog limits the buffer depths to 512–16,384 words and the PHY address to 0–31. Both timer values must be positive.

The package lists nine AMD families. All were [placed and routed](../reports/reproduction.md#ip-catalog-package) for one part each. Only Artix-7 has run on a board, with the native interface.

## Bring-up

| Step | Operation | Expected effect |
| ---: | --- | --- |
| 1 | Read `0x00` | Verify ID `0x414E4C31`. The PHY manager starts after reset. |
| 2 | Write `0x04050607` to `0x10` and `0x00000203` to `0x14` | Program example station `02:03:04:05:06:07` while RX is disabled. Assign a unique address for deployment. |
| 3 | Keep `CONTROL=0x304` or select an alternative below | Default advertises both full-duplex rates with broadcast allowed. |
| 4 | Poll `0x08` with a timeout | Check bit 2 for a fault. Wait for link bit 0 before interpreting speed bit 1. |
| 5 | Set `CONTROL[1:0]` to `11` | With both rates and broadcast enabled, write `0x307`. Supply frames through the stream ports. |
| 6 | Clear stale interrupt flags and enable selected sources | For example, enable accepted RX, link changes and management faults with `IRQ_ENABLE=0x304`. |

The station register controls receive filtering. It does not insert the source address into outgoing packets. The source application supplies all 14 Ethernet header bytes.

## Register map

All values and offsets in the register tables are hexadecimal. R means read-only, W means write-only, RW means read/write and W1C means write one to clear. The default status values apply during reset. Link management changes status after reset.

| Offset | Name | Access | Reset | Function |
| --- | --- | --- | --- | --- |
| `00` | `ID` | R | `414E4C31` | Identification word |
| `04` | `CONTROL` | RW | `00000304` | TX, RX, destination filtering and advertisement |
| `08` | `STATUS` | R | `00000000` | Link, speed, fault, TX busy and host MDIO busy |
| `0C` | `COMMAND` | W | — | Bit 0 clears statistics. Bit 1 reloads the advertisement and restarts negotiation. Both are pulse requests. |
| `10` | `MAC_LO` | RW | `00000001` | Station address bits 31–0 |
| `14` | `MAC_HI` | RW | `00000200` | Station address bits 47–32 in bits 15–0 |
| `18` | `MDIO_CMD` | W | — | Launch one manual PHY operation |
| `1C` | `MDIO_RESULT` | R | `00000000` | Bit 16 reports a missing read acknowledgement. Bits 15–0 hold read data. |
| `20` | `IRQ_ENABLE` | RW | `00000000` | One enable per source in bits 10–0 |
| `24` | `IRQ_STATUS` | R / W1C | `00000000` | Sticky flags in bits 10–0, independent of mask |
| `40–64` | Counters | R | `00000000` | Ten 32-bit statistics at four-byte intervals |

### CONTROL and STATUS

| Bit | CONTROL at 0x04 | STATUS at 0x08 |
| ---: | --- | --- |
| 0 | Enable TX acceptance and launch | Full-duplex link available |
| 1 | Enable reception | High for 100 Mb/s, low for 10 Mb/s when linked |
| 2 | Admit broadcast | Automatic PHY management fault |
| 3 | Bypass destination filter | TX busy, including interframe gap |
| 4 | Reserved | Host MDIO request pending or executing |
| 8 | Advertise 10 Mb/s full duplex | Reserved |
| 9 | Advertise 100 Mb/s full duplex | Reserved |

The speed field retains the previous resolution during link loss. Always gate its use with the link bit. A link-down indication with fault clear can mean an unplugged cable.

Changing the advertisement requires a restart. The following values assume broadcast enabled, promiscuous mode off and TX/RX disabled during reconfiguration.

| Allowed rates | Write CONTROL | Write COMMAND | CONTROL after link up |
| --- | --- | --- | --- |
| 10 Mb/s | `0x104` | `0x2` | `0x107` |
| 100 Mb/s | `0x204` | `0x2` | `0x207` |
| Both | `0x304` | `0x2` | `0x307` |

A control write that would leave both speed bits zero returns `SLVERR` and leaves the register unchanged. A management restart does not flush packet storage. Quiesce the application or reset the datapath if the application cannot tolerate old queued frames.

## Host MDIO commands

| MDIO_CMD bits | Field | Meaning |
| --- | --- | --- |
| 31 | START | Launch when written high. A write with no effective START does nothing. |
| 30 | WRITE | High for write, low for read |
| 20–16 | REG | Clause 22 register index, 0–31 |
| 15–0 | DATA | Write payload |

The PHY address is fixed by `C_PHY_ADDR`. Automatic polling shares the management bus. Use a timeout that allows for reset, discovery and a transaction already in progress.

1. Wait for `STATUS[4]` to clear.
2. To read advertisement register 4, write `0x80040000` to `0x18`. Use both upper byte strobes or a full word. All four strobes are required for a write command.
3. Wait for host busy to clear or use interrupt 10. Read `0x1C`. If bit 16 is high, discard the value and investigate PHY addressing, reset, clock and turnaround.
4. For writes, read back a readable register where practical. Clause 22 has no PHY write acknowledgement. Use CONTROL and COMMAND for negotiation changes to avoid conflicting with the automatic manager.

Starting while busy or starting with insufficient strobes returns `SLVERR`. Reading MDIO_RESULT while busy can return a prior result.

## Counters and interrupts

The first eight interrupt bits also identify native `events_o` pulses. All counters wrap modulo 2³² and use the same indices as native `stats_o`. Byte counts include the Ethernet header and padding. They exclude preamble, delimiter, FCS and gap.

| Offset | Index | IRQ bit | Increments on |
| --- | ---: | ---: | --- |
| `40` | 0 | 0 | Frame completed on the TX RMII interface |
| `44` | 1 | 1 | TX packet rejected for size or invalid byte mask |
| `48` | 2 | 2 | RX packet committed to the receive buffer |
| `4C` | 3 | 3 | PHY error, malformed preamble or interrupted reception |
| `50` | 4 | 4 | Runt, overlength or misaligned RX frame |
| `54` | 5 | 5 | RX FCS failure |
| `58` | 6 | 6 | Destination filter rejection |
| `5C` | 7 | 7 | Receive buffer overflow |
| `60` | 8 | — | Number of bytes in a completed TX frame |
| `64` | 9 | — | Number of bytes in an accepted RX frame |

Additional sticky sources are bit 8 for a link transition or speed change while linked, bit 9 for the rising edge of a management fault and bit 10 for completion of a manual MDIO request. These bits do not correspond to byte counters.

`irq_o` is high whenever `IRQ_STATUS AND IRQ_ENABLE` is nonzero. Read the pending enabled bits, service them, write their bit mask to `IRQ_STATUS` and recheck before leaving the handler. A simultaneous event takes priority over a clear. Repeated events can coalesce in a flag. Use counter deltas when the exact count matters.

Writing `COMMAND[0]` clears counters independently of interrupt flags. The native counter update occurs one clock after the event pulse. A simultaneous clear and count starts the new interval with that event. For a consistent multi-counter snapshot, quiesce traffic before reading.

## Evidence

The [AXI4-Lite simulations](../reports/verification.md) exercise both write orders, stalls, partial writes, interrupt masking, MDIO traffic and recovery. [Synthesis results](../reports/utilization.md) cover the integrated wrapper. The [physical board run](../reports/validation.md) used the native interface.
