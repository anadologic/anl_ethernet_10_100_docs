# Native Ethernet MAC integration

[Overview](../README.md) · [Datasheet](anl_ethernet_10_100_datasheet.pdf) · [AXI4-Lite guide](axil.md) · [Board results](../reports/validation.md)

Use `anl_ethernet_10_100` for a processor-free datapath. Connect the link and speed inputs to your own controller or add `anl_eth_phy` for the LAN8720A. For register control, the `anl_ethernet_10_100_axil` wrapper includes both blocks. The packet streams and RMII signaling have the same format in either case.

![Two streaming packet paths and optional MDIO management.](images/architecture.svg)

## Compile order

Use one VHDL-93 library for the synthesizable files.

1. `anl_eth_pkg`
2. `anl_eth_frame_fifo`
3. `anl_eth_tx` and `anl_eth_rx`
4. `anl_ethernet_10_100`
5. For LAN8720A management, add `anl_eth_mdio` and `anl_eth_phy`.
6. For AXI4-Lite control, add `anl_ethernet_10_100_axil`.

The register-controlled version is also packaged for the [Vivado IP Catalog](axil.md#vivado-ip-catalog). Use the native MAC as a VHDL entity.

## Clock and reset

Drive `clk` continuously at 50 MHz. All control inputs, streams, counters and link-management signals use the rising edge. Assert the synchronous active-low `rstn` through at least one rising edge. Synchronize reset release to this clock. Reset clears operations, packet visibility and statistics. The unused contents of RAM are unspecified.

A CPU or packet source in another clock domain needs an appropriate bridge. For RMII pin timing, define the external reference clock and the actual I/O paths. See the [clock and delay calculations](../reports/timing.md).

## Buffer configuration

| Generic | Range | Default | Unit |
| --- | ---: | ---: | --- |
| `C_TX_WORDS` | 512–16,384 | 1,024 | 32-bit TX words |
| `C_RX_WORDS` | 512–16,384 | 1,024 | 32-bit RX words |

Each direction has its own packet buffer. The default size provides 4 KiB of frame storage per direction. Each entry also stores three metadata bits. The output has a separate one-word register. Each frame starts on a word boundary, so a frame of N bytes occupies `ceil(N / 4)` words. A 1,514-byte frame takes 379 words. Two such frames fit in an empty default buffer, leaving 266 RAM words before accounting for any readout.

A packet is visible only after its final word is committed. The writer reports full if every RAM slot was occupied at the start of the cycle. Plan for bursts and for the worst time the downstream logic can stall.

## Native port reference

Directions are relative to the MAC. Widths are in bits. Input defaults refer to optional VHDL port associations.

| Signal | Direction | Use |
| --- | --- | --- |
| `clk`, `rstn` | In | 50 MHz clock and synchronous active-low reset |
| `link_up_i` | In | Assert for a usable full-duplex link |
| `speed_100_i` | In | High for 100 Mb/s, low for 10 Mb/s |
| `station_i[47:0]` | In | Local unicast address. Bits 47–40 are the first address byte. |
| `tx_enable_i`, `rx_enable_i` | In | Enable the respective path. Both default high. |
| `broadcast_i` | In | Admit all-ones destinations. Defaults high. |
| `promiscuous_i` | In | Bypass the destination filter. Defaults low. |
| `clear_stats_i` | In | Pulse for one clock to start a new count interval. Defaults low. |
| `tx_busy_o` | Out | Active transmission or interframe gap |
| `events_o[7:0]` | Out | One-clock outcome flags. See [bit meanings](axil.md#counters-and-interrupts). |
| `stats_o(0 to 9)` | Out | Ten 32-bit unsigned counters in the same order as the register map |
| `rmii_txd_o[1:0]`, `rmii_tx_en_o` | Out | Data pair and transmit enable |
| `rmii_rxd_i[1:0]`, `rmii_crs_dv_i`, `rmii_rx_er_i` | In | Receive pair, carrier sense / data valid and receive error |

## Packet interface

| TX input stream | RX output stream | Width | Meaning |
| --- | --- | ---: | --- |
| `s_axis_tx_tdata` | `m_axis_rx_tdata` | 32 | Four consecutive frame bytes, low byte first |
| `s_axis_tx_tkeep` | `m_axis_rx_tkeep` | 4 | One bit per valid byte lane |
| `s_axis_tx_tlast` | `m_axis_rx_tlast` | 1 | Last word of this frame |
| `s_axis_tx_tvalid` | `m_axis_rx_tvalid` | 1 | Producer has a word to transfer |
| `s_axis_tx_tready` | `m_axis_rx_tready` | 1 | Consumer can accept the word. MAC output for TX and input for RX. |

A word transfers at a rising edge when both `TVALID` and `TREADY` are high. The producer must hold `TVALID`, `TDATA`, `TKEEP` and `TLAST` stable through a stall. Never wait for `TREADY` before asserting `TVALID`. The first transfer after reset or after an accepted `TLAST` starts a frame.

### Byte order and the last word

Byte 0 is the first destination octet in `TDATA[7:0]`. The next three bytes occupy bits 15–8, 23–16 and 31–24. For destination `02:03:04:05:06:07`, source `10:11:12:13:14:15`, EtherType `0x88B5` and payload starting `A7 01`, the first transfers are as follows.

| Word | Bytes in transfer order | TDATA | TKEEP |
| ---: | --- | --- | --- |
| 0 | `02 03 04 05` | `0x05040302` | `1111` |
| 1 | `06 07 10 11` | `0x11100706` | `1111` |
| 2 | `12 13 14 15` | `0x15141312` | `1111` |
| 3 | `88 B5 A7 01` | `0x01A7B588` | `1111` |

Use `1111` on every nonfinal transfer. On the final transfer use `0001`, `0011`, `0111` or `1111` for one, two, three or four bytes respectively. For example, 61 bytes need 16 transfers. The final word has `TKEEP=0001` and `TLAST=1`.

![A final one-byte transfer stalls for one clock before the consumer accepts it.](images/timing.svg)

### Transmit

1. Supply 14 to 1,514 bytes from destination address through payload, including the source address and the length or EtherType. Leave out the preamble, start delimiter and FCS.
2. The MAC buffers the complete frame. It rejects an invalid byte mask, short header or overlength input once per packet, rolls back the partial frame and drains input through `TLAST`. Always terminate a malformed packet. Reset clears an unterminated packet.
3. With TX enabled and link up, the MAC samples speed at launch. It sends seven `55` bytes, `D5`, the supplied bytes, zero padding up to 60 bytes if needed, and a four-byte FCS, least significant byte first.
4. The MAC enforces a 96-bit gap before the next launch. This takes 48 reference clocks at 100 Mb/s or 480 at 10 Mb/s. `tx_busy_o` includes the gap. Completion records transmission to the PHY, with no end-to-end delivery acknowledgement.

TX can accept data while link is down if TX is enabled and the buffer has space. Disabling TX pauses acceptance and prevents a new launch. An active transmission completes at its original rate even if the link or enable input changes.

### Receive

The receiver tolerates leading zero pairs and a shortened preamble with at least three `01` pairs followed by `11`. It qualifies data on the second pair of each nibble to handle a toggling `CRS_DV` at the tail. The station and filter controls are sampled at the start delimiter. Enable RX while the interface is idle.

The MAC checks frame alignment, 64 to 1,518 bytes including FCS, CRC and destination. Exact station matches pass. Broadcast and promiscuous acceptance are individually selectable. Promiscuous mode leaves integrity checks enabled. No EtherType or payload-length consistency check is performed. Tagged frames must fit the same size limit.

Accepted frames contain 60 to 1,514 bytes including padding and excluding FCS. Unused final lanes are zero. The receiver cannot stall its PHY. If the buffer fills, the current frame is discarded in full. Error classification is ordered by PHY fault, length, FCS, destination filter and overflow. Count overflow events when sizing RX storage.

### Link changes and counters

Loss of link, RX disable or a speed change aborts an in-progress reception. Complete frames already queued remain available. TX also retains queued packets across link loss. If the application must discard stale frames, reset the MAC and associated streaming logic together. The Nexys A7 example does this on detected link loss, clearing its traffic counters at the same time.

Each event updates its counter on the next clock edge. A simultaneous clear and event counts the event in the new interval. Values wrap modulo 2³². Byte totals include headers and padding. See [counter offsets and event bits](axil.md#counters-and-interrupts).

## RMII and LAN8720A management

Keep the RMII reference at 50 MHz for both speeds. At 100 Mb/s the PHY exchanges one two-bit pair per clock. At 10 Mb/s each pair occupies ten clocks. The bare MAC expects synchronous link and speed inputs. The optional manager supplies these from the LAN8720A.

| Manager generic | Default | Meaning at 50 MHz |
| --- | ---: | --- |
| `C_PHY_ADDR` | 1 | PHY strap address, 0–31 |
| `C_RESET_CYCLES` | 1,250,000 | 25 ms of hardware reset. Positive integer. |
| `C_POLL_CYCLES` | 500,000 | 10 ms idle interval between polls. Positive integer. |

| Manager signal | Direction | Purpose |
| --- | --- | --- |
| `clk`, `rstn` | In | Shared MAC clock and reset |
| `advertise_i[1:0]` | In | Bit 1 enables 100 full duplex and bit 0 enables 10 full duplex. Default `11`. |
| `restart_i` | In | Pulse to reload the advertisement and restart negotiation |
| `link_up_o`, `speed_100_o` | Out | Drive the corresponding native inputs. Use speed only while linked. |
| `fault_o` | Out | Automatic management fault, such as no read response, unexpected ID or empty advertisement |
| `phy_rstn_o`, `mdc_o` | Out | Active-low PHY reset and 1 MHz management clock during transactions |
| `mdio_o`, `mdio_oe_o`, `mdio_i` | Out, out, in | Output data, active-high drive enable and sampled input. Supply the bidirectional pad in the board top. |
| `cmd_valid_i`, `cmd_ready_o` | In, out | Submit a manual Clause 22 command when both are high |
| `cmd_write_i`, `cmd_reg_i[4:0]`, `cmd_data_i[15:0]` | In | Write selection, register index and write data |
| `cmd_done_o`, `cmd_error_o`, `cmd_data_o[15:0]` | Out | Completion pulse, read turnaround failure and read result |

After PHY reset, allow a further 50,000 clocks for settling. The manager checks IDs `0x0007` and `0xC0Fx`, accepting revision variations in the low nibble. It programs the advertisement and restarts negotiation. During polling it reads basic status twice to handle a latched link loss, then checks register 31 for a supported full-duplex resolution. A missing cable can leave link low with no management fault.

Hold manual command inputs stable until accepted. A command can wait behind automatic traffic. Sample the result on completion and use a timeout. Writes provide no PHY acknowledgement. Use readback where appropriate. A restart waits for an outstanding transfer before refreshing the advertisement.

### MDIO pad

The controller releases MDIO for reads. Implement the bidirectional pad in the board top and provide the pull-up specified for the PHY.

```text
eth_mdio <= mdio_o when mdio_oe_o = '1' else 'Z';
mdio_i   <= eth_mdio;
```

With an AMD `IOBUF`, drive its `T` input with the inverse of `mdio_oe_o`.

## Integration checklist

- Select the PHY address and reset duration for the board. Keep the clock continuous, release MDIO on reads and provide the specified pull-up.
- For the Nexys A7, forward a 50 MHz reference from the FPGA. Check the [board schematic, sheet 5](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7-sch.pdf#page=5) and [LAN8720A timing data](https://ww1.microchip.com/downloads/aemDocuments/documents/UNG/ProductDocuments/DataSheets/LAN8720A-LAN8720Ai-Data-Sheet-DS00002165.pdf#page=61).
- Check link resolution at each speed. Confirm a known unicast frame, an RX stall, a filtered destination and cable recovery before connecting the application.
- Start from the Nexys A7 example. It generates and forwards the 50 MHz reference and puts the pad primitives in the board top. Its constraints use estimated PCB delays. Recalculate the delays and the capture phase for each board.
- For test configurations and commands, see [reproduction](../reports/reproduction.md).
