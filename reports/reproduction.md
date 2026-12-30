# Reproducing the Ethernet results

[Overview](../README.md) · [Verification](verification.md) · [Implementation](timing.md) · [Board records](validation.md)

Version 1.0.0 was packaged and checked on 30 December 2026. The board tests ran on 29 December with the corrected engineering preview. This report records the [input set](#inputs), the [package checks](#v100-package-checks), the [tested image](#tested-image) and the [procedure](#procedure).

## Inputs

For each group, sort the relative file paths in ascending order with forward slashes. Feed the UTF-8 path, one zero byte and the file contents with CRLF normalized to LF into a single SHA-256 digest.

| v1.0.0 input set | Files | SHA-256 |
| --- | ---: | --- |
| RTL only | 8 | `52feb5e2920e57f681d3c29610a24ecf8334c4637e95a505d2ea2dd2d1516d18` |
| RTL, simulation and benches | 24 | `a9b057c9dbdb8d5e50af7990e079e13456e98fda172d890eff8c425c9a238b1f` |
| Build, examples, RTL, simulation and benches | 36 | `274465366037d936db2ec7f638fdddbb524c8dd4a7de2724fbc276571db49cae` |
| Vivado IP package | 10 | `81de2c14be3035aa888458bacf3c0247d033a7457800295fdf505d613a5ac647` |

The only RTL difference from the corrected preview is in `anl_ethernet_10_100_axil`. Nine ports of that entity are now declared as `std_logic_vector`. The preview used an equivalent subtype, which the Vivado IP packager rejects. The board image does not contain that file.

These rows use whole-file SHA-256, with LF line endings for the CSV files.

| Evidence | SHA-256 |
| --- | --- |
| [Current board measurements](fifo_nexys_a7.csv) | `2a52a3023e87cd09380dd129d1de262dc43b073147c9dc222a2faf80abbfa945` |
| [Earlier board measurements](nexys_a7_20261229.csv) | `2dc869eb39bc0c9e324c2d093c7c5b459688bde0254197c9fa4d18a2bb1b9d74` |
| [Board photograph](../docs/images/nexys-a7.png) | `0f8f380fae1ac9394652cf8eddf39e7a3db0494ed9785ef14ff69bb4287b52e6` |

## v1.0.0 package checks

Run with QuestaSim 10.7c, Vivado 2023.2 and Python 3.13.5 on the development PC, from a fresh extraction of the customer ZIP.

| Check | Result |
| --- | --- |
| File integrity | All 64 listed files matched the manifest. |
| Quick and full Questa regressions | Passed with zero errors and warnings. All ten full-profile cases ran. |
| Board bench in Questa | Passed at both speeds. |
| Full Vivado XSim regression | Passed, with the same pass messages as Questa. |
| Buffer netlist and board clock checks in XSim | Passed. |
| Negative control | Failed as intended with exit code 1 at 490 ns. |
| Fault detection | The benches rejected 96 of 99 RTL copies with one injected fault each. The other three do not change the function of the MAC. See the [verification report](verification.md#injected-rtl-faults). |
| PC client self-test | Passed. |

### IP Catalog package

The IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. The catalog entry was instantiated, synthesized, placed and routed out of context at 50 MHz for one part in each listed family, with default parameters.

| Family | Part | LUTs | Registers | RAMB36 | Setup slack (ns) | Hold slack (ns) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 1,185 | 1,151 | 2 | +11.670 | +0.097 |
| Zynq-7000 | `xc7z020clg484-1` | 1,188 | 1,151 | 2 | +11.319 | +0.104 |
| Spartan-7 | `xc7s50csga324-1` | 1,187 | 1,151 | 2 | +11.425 | +0.112 |
| Kintex-7 | `xc7k70tfbv676-1` | 1,185 | 1,151 | 2 | +14.120 | +0.073 |
| Virtex-7 | `xc7vx485tffg1157-1` | 1,186 | 1,151 | 2 | +13.602 | +0.067 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 1,173 | 1,150 | 2 | +15.648 | +0.056 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 1,176 | 1,150 | 2 | +17.197 | +0.042 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 1,173 | 1,150 | 2 | +16.613 | +0.039 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 1,175 | 1,150 | 2 | +16.589 | +0.041 |

These runs contain the AXI4-Lite wrapper alone. They cover paths between registers and exclude paths through the ports, so slack in a complete design will differ. The RMII pins need board constraints. The runs make no claim about hardware behavior. Only the native MAC and PHY manager have run on a board, on Artix-7.

The configuration dialog accepted buffer depths of 512, 517 and 16,384 words and PHY addresses 0 and 31. It rejected depths of 511 and 16,385 words, PHY addresses -1 and 32, zero timer values and text.

The catalog IP was also placed in a Vivado block design behind an AMD SmartConnect, with an AMD AXI4-Stream Data FIFO that returned received frames to the transmit stream. Validation rejected a 100 MHz clock and accepted 50 MHz. In XSim, a separate bench used the PHY model to negotiate 100 Mb/s and then 10 Mb/s through the register interface. All 13 frames, 5,329 bytes in total, returned byte for byte with a correct FCS. The counters matched and the interrupt was raised and cleared. This is a behavioral simulation, and the block design is not part of the delivery.

## Tested image

The [current board measurements](fifo_nexys_a7.csv) used one image, built on 29 December 2026 from the corrected preview.

| Artifact | SHA-256 |
| --- | --- |
| Bitstream | `0e4238b5dc219a2eacb40331cd721d14c53207fdd09e41d50104a4338da23d14` |
| VIO probes | `b7a089d9ceec9801a2e39b400ed23fb866794cf3b01a2cb6da7555433b5f5766` |

Version 1.0.0 leaves all VHDL sources and constraints of this image unchanged. Its build script now accepts folder names with spaces. A rebuild with the released files on 30 December 2026 gave the same 3,825,788 bytes of FPGA configuration data, with SHA-256 `7ac60c7894a49f07e3b7e177b8cfbd42184c7d5055181247aa3447e4b0f54318` after the BIT header, and an identical probe file. The board was not programmed again. The [timing](timing.md) and [resource counts](utilization.md) come from the original build.

### Rebuild comparison on the first preview

Before the buffer correction, a second build ran from an independent extraction on the same workstation. Timing and resources matched. The two 3,825,894-byte BIT files differed only in the timestamp fields of the header. From the sync word `AA995566` through end of file they were identical, with SHA-256 `7600a1650d50dee53bac3b3c0a1022021e62da6070b12ed83881cc38000202fd`. The original file had SHA-256 `4025965433a5b6ba1acd63b5e98d3d64a37edee18bb6450286d3d24b1b8ad584`. It produced the [earlier board measurements](nexys_a7_20261229.csv). The corrected image was compared in the same way [above](#tested-image).

## Procedure

Run these commands in the root of the extracted customer package. Use Vivado 2023.2, Python 3 and QuestaSim 10.7c with vcover. Either simulator can run the regression. Run the strict package check before creating files.

```powershell
python -I -B verify_package.py --strict
vivado -mode batch -source sim/xsim.tcl
vsim -c -do "do sim/run.do full"
vsim -c -do "do sim/nexys_a7.do"
vsim -c -do "do sim/run.do fault"
.\sim\fifo_netlist.cmd
.\sim\nexys_clock.cmd
python examples/nexys_a7/test/check_echo.py --self-test
vivado -mode batch -source build/synth.tcl
```

The `fault` run is the negative control and returns exit code 1. All other commands return 0. The two `.cmd` files take the Vivado `bin` directory as an optional argument.

The board project is built separately. Use a short local path on Windows. The script generates the VIO IP, completes implementation, writes the reports and exports the matched BIT and LTX after its checks pass. It does not contact a board.

```powershell
New-Item -ItemType Directory -Force out/build | Out-Null
Push-Location out/build
try {
    vivado -mode batch -notrace -source ../../build/nexys_a7.tcl
    if ($LASTEXITCODE) { throw 'Implementation failed' }
} finally {
    Pop-Location
}
```

Matching results here do not guarantee a particular placement with other tool versions or build settings.

### Repeating the board test

1. Use one Nexys A7-100T, the USB-JTAG connection and a direct Ethernet cable to a dedicated PC port. Set SW0 down. Leave the PC on auto-negotiation. Use Windows with Python 3.9 or later and a compatible packet driver.
2. Follow the board guide to run the automated two-speed test with 20 passes. It programs volatile FPGA memory, sets one advertisement at a time, sends the traffic with seed `0xE101` and compares the counters on both sides.
3. Compare the result with the [published CSV](fifo_nexys_a7.csv). The destination filter count also includes background traffic from the host.
4. Test link loss by removing only the Ethernet cable for five seconds. Check the counter reset, reconnect and run the 11-length recovery set.
5. Record the image hashes, link partner, software versions and both host and FPGA counts. Preserve failed attempts separately from passing replays.
