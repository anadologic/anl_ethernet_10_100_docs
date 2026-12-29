# Reproducing the Ethernet results

> **Historical build.** This is the original engineering record. See the [FIFO correction and retest](fifo_fix.md) for the current bitstream, measurements and regression results.

On 29 December 2026 a second build used an independent extraction of the implementation inputs on the same Windows workstation. No generated projects, bitstreams, compiled libraries or cached reports were copied into the extraction. The physical measurements use the original image. The new build was checked offline.

These instructions apply to the implementation project. This public repository contains documentation and measurement records only.

## Input set

The snapshot contains 30 tracked files across `build`, `examples`, `rtl`, `sim` and `tb`. The extraction matched the source files after normalizing line endings. To reproduce a fingerprint, sort the selected relative paths in ascending order with forward slashes. For each file, feed the UTF-8 path, one zero byte and the file contents with CRLF converted to LF into the same SHA-256 digest.

| Input group | Files | SHA-256 |
| --- | ---: | --- |
| All five directories | 30 | `e69cf0ac36595d4d505246a81496c1aeb031611c59fd8ff0c8e1d641806fd906` |
| RTL, simulations and benches | 19 | `a0beb75ad84087bac837e405ef481a42b28872410d9dfd98075234cca1cbbfff` |
| RTL only | 8 | `22cf24b42386348f4fb70000620037e68d804bde7a36cf1d967184979b3cb9d2` |

The first fingerprint includes the board guide and PC tooling as of the validation snapshot. Documentation and client updates can change that digest independently of the RTL.

### Compile order

Use a single VHDL-93 work library. First compile `anl_eth_pkg` and `anl_eth_frame_fifo`. Compile `anl_eth_tx`, `anl_eth_rx` and `anl_ethernet_10_100` next. Add `anl_eth_mdio` before `anl_eth_phy` for management. Compile `anl_ethernet_10_100_axil` last for the register interface. The synthesizable MAC does not require the board's vendor debug library.

## Simulation

From the implementation root with QuestaSim-64 10.7c and vcover on PATH, run the profiles separately.

```powershell
vsim -c -do "do sim/run.do quick"
vsim -c -do "do sim/run.do full"
vsim -c -do "do sim/nexys_a7.do"
vsim -c -do "do sim/run.do fault"
.\sim\nexys_clock.cmd
```

| Check | Clean run |
| --- | --- |
| Quick and full regressions | Exit 0, no reported errors or warnings. All nine full-profile cases passed. |
| Full merged coverage summary | Byte-identical to the original, SHA-256 `00e84cf0e3770ccf7870de81e877599567276e49624d161f1af5d90ef29dd45f` |
| Board fixture | Exit 0. Both speeds, suppression, counters and disconnect checks passed. |
| Deliberate TX fault | Expected exit 1 at 490 ns on the first preamble pair. Exit 0 would not be a passing negative control. |
| XSim clock and pad check | Exit 0. Observed 20 ns reference periods and 2.9 ns modeled MAC edge offset. |

The [verification report](verification.md) includes case counts, stimulus and coverage gaps.

## Build and timing

Run Vivado 2023.2 for the XC7A100T in a fresh directory. Use a short local path on Windows. The script generates a project and VIO IP, completes implementation, writes timing and design reports and exports the matched BIT and LTX after the checks pass. It does not contact a board.

```powershell
New-Item -ItemType Directory -Force out/build | Out-Null
Push-Location out/build
try {
    & 'C:\Xilinx\Vivado\2023.2\bin\vivado.bat' -mode batch -notrace -source ../../build/nexys_a7.tcl
    if ($LASTEXITCODE) { throw 'Implementation failed' }
} finally {
    Pop-Location
}
```

For the separate AXI4-Lite out-of-context synthesis, use the same command sequence with `out/synth` and `../../build/synth.tcl`. The independent routed comparison below covers the native board project.

| Board design | Setup | Hold | LUTs | FFs | RAMB36 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Board-tested image | +2.338 ns | +0.015 ns | 2,598 | 4,230 | 2 |
| Offline rebuild | +2.338 ns | +0.015 ns | 2,598 | 4,230 | 2 |

Review the [clock and I/O constraints](timing.md). Matching results here do not guarantee a particular placement with other tool versions or build settings.

## Image identification

| Artifact | SHA-256 |
| --- | --- |
| Original BIT used on the board | `4025965433a5b6ba1acd63b5e98d3d64a37edee18bb6450286d3d24b1b8ad584` |
| Offline rebuild BIT | `2f977adf5035f71748c8b68b77fa7074f3fe291cae3085d01b3d0798653ca64c` |
| Both matching LTX probe files | `b7a089d9ceec9801a2e39b400ed23fb866794cf3b01a2cb6da7555433b5f5766` |
| Both BIT files from sync word `AA995566` through EOF | `7600a1650d50dee53bac3b3c0a1022021e62da6070b12ed83881cc38000202fd` |

The two 3,825,894-byte BIT files differ only in the timestamp fields of the header. The LTX files are identical. Always use the probe file generated with the image under test.

## Repeat the physical test

1. Use one Nexys A7-100T, the USB-JTAG connection and a direct Ethernet cable to a dedicated PC port. Set SW0 down. Leave the PC on auto-negotiation. Use Windows with Python 3.9 or later and a compatible packet driver.
2. Program the generated FPGA image into volatile memory. Load its matching probes and check the VIO status signature `0xE101`. The PHY address is 1. Confirm a valid link with no management fault.
3. Run the directed frame test at each speed. For each mode select a single full-duplex advertisement during fixture reset. Check both the PC and PHY link indication before transmitting.
4. For the measured sweep use 20 passes, seed `0xE101` and groups of up to 16. Compare the returned bytes with the expected response for each length. Exercise the three suppression cases and compare the VIO counters to the [recorded totals](validation.md#final-two-speed-run).
5. Restore the switch-selected mode. Test link loss by removing only the Ethernet cable for five seconds. Check the counter reset, reconnect, confirm the speed and run the 11-length recovery set.
6. Record the image hashes, link partner, software versions and both host and FPGA counts. Preserve any failed attempts separately from passing replays. The [published CSV](nexys_a7_20261229.csv) provides a comparison.

The current implementation tools also provide `hardware.tcl` and `sweep.py` for automated VIO and Windows NIC checks. They are separate from the public evidence files.
