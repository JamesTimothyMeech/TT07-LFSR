[![gds](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/gds.yaml/badge.svg)](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/gds.yaml)
[![docs](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/docs.yaml/badge.svg)](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/docs.yaml)
[![test](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/test.yaml/badge.svg)](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/test.yaml)
[![fpga](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/fpga.yaml/badge.svg)](https://github.com/JamesTimothyMeech/TT07-LFSR/actions/workflows/fpga.yaml)

# LFSR

A 32-bit linear feedback shift register (LFSR) random bit generator for [Tiny Tapeout](https://tinytapeout.com) TT07. You load a 32-bit seed over a small Wishbone-style bus, then read one pseudo-random bit per clock. It uses one tile. The top module is `tt_um_lfsr`.

The datasheet page is [docs/info.md](docs/info.md).

## How it works

The LFSR has 32 flip-flops. On each rising edge of `clk` it shifts left by one, and the new bit 0 is `ff[31] ^ ff[6] ^ ff[5] ^ ff[1]`. This matches the polynomial x^32 + x^30 + x^26 + x^25 + 1, which is primitive. So any nonzero seed gives a sequence that repeats only after 2^32 - 1 bits. A seed of 0 stays at 0.

The bus logic is in [src/wb_lfsr.v](src/wb_lfsr.v) and the LFSR in [src/LFSR.v](src/LFSR.v). [src/tt_um_lfsr.v](src/tt_um_lfsr.v) connects them to the Tiny Tapeout pins.

### Writes

A write happens on a rising edge of `clk` while `cyc`, `stb` and `we` are all 1. The address is on `uio[5:3]` and the data on `ui[7:0]`.

| Address | Data | Effect |
| --- | --- | --- |
| 0 | seed byte | seed bits 7 to 0 |
| 1 | seed byte | seed bits 15 to 8 |
| 2 | seed byte | seed bits 23 to 16 |
| 3 | seed byte | seed bits 31 to 24 |
| 4 | control | bit 0 = hold the LFSR at 0, bit 1 = load the seed. Other bits are ignored. |
| 5, 6, 7 | anything | clear the whole seed to 0 |

The control register at address 4 works like this:

| Data | Effect |
| --- | --- |
| 1 (or 3) | The LFSR is held at 0. Bit 0 wins over bit 1. |
| 2 | The LFSR loads the seed on every clock, so it sits at the seed. |
| 0 | The LFSR runs. |

### Reads

While `cyc` = 1, `stb` = 1 and `we` = 0, each rising edge of `clk` copies the LFSR's next bit to `uo[1]`. The LFSR keeps running when no read is in progress, so bits made between reads are not seen. When no read is in progress, `uo[1]` keeps its last value.

`uo[2]` (ack) is 1 on the clock after any clock where `stb` is 1, for reads and writes. `uo[0]` (stall) is always 0.

### Clock

The design is built with a 20 ns (50 MHz) clock target, and the GDS build reports no setup or hold violations at the typical corner. `info.yaml` asks for 10 MHz to leave margin. Any slower clock works too, including stepping the clock by hand from the RP2040, which the on-chip test does.

### Reset

`rst_n` only clears `ack`. It does not reset the seed, the control register or the LFSR, and they have no defined value at power-up. Write 1 to address 4 before anything else.

### Pins

| Pin | Direction | Signal | Use |
| --- | --- | --- | --- |
| `ui[7:0]` | in | `i_wb_data` | write data |
| `uo[0]` | out | `o_wb_stall` | always 0 |
| `uo[1]` | out | `o_wb_data` | LFSR output bit |
| `uo[2]` | out | `o_wb_ack` | 1 the clock after `stb` |
| `uo[7:3]` | out | | always 0 |
| `uio[0]` | in | `i_wb_cyc` | bus cycle in progress |
| `uio[1]` | in | `i_wb_stb` | strobe |
| `uio[2]` | in | `i_wb_we` | 1 = write, 0 = read |
| `uio[5:3]` | in | `i_wb_addr[2:0]` | address |
| `uio[7:6]` | in | | not used |

All `uio` pins are inputs; the design never drives them.

## Hardware

The [Tiny Tapeout TT07 demoboard](https://tinytapeout.com/specs/pcb/) is all you need. Its RP2040 drives the bus pins and the clock, and reads `uo[1]`. No PMODs are needed.

## Testing

### Simulation

The cocotb testbench is [test/test.py](test/test.py), with [test/tb.v](test/tb.v) as the Verilog wrapper. It needs Icarus Verilog and the Python packages in [test/requirements.txt](test/requirements.txt).

```sh
pip install -r test/requirements.txt
cd test && make -B
```

There are two tests. `test_project` holds the LFSR in reset, writes a seed, loads it, runs it, and checks the first ten output bits. `test_lfsr_sequence` reads 300 bits from seed `0x87654321` and checks that each bit equals the XOR of the bits 2, 6, 7 and 32 places before it, then checks that a seed of 0 gives only zeros. It writes `tb.vcd`, which you can open with `gtkwave tb.vcd tb.gtkw`. See [test/README.md](test/README.md) for gate-level simulation.

The [test workflow](.github/workflows/test.yaml) runs the same test on every push.

### On silicon

[test/chip/test_on_chip.py](test/chip/test_on_chip.py) tests the real chip on the TT07 demoboard. It runs in the board's MicroPython REPL.

1. Turn the `ui_in` DIP switches off and unplug any PMODs.
2. Copy the file to the board: `mpremote cp test/chip/test_on_chip.py :`
3. In the REPL, where `tt` already exists, run `import test_on_chip` and then `test_on_chip.run(tt)`.

For three nonzero seeds it reads 1000 bits and checks that every bit equals the XOR of the bits 2, 6, 7 and 32 places before it, that about half the bits are 1, and that ack stays high. It also checks that a seed of 0 gives only zeros. It prints PASS or FAIL for each check.

## Files

- [info.yaml](info.yaml): Tiny Tapeout project settings and pinout
- [docs/info.md](docs/info.md): datasheet page
- [src/](src/): Verilog source
- [test/](test/): cocotb testbench and on-chip test
- [.github/workflows/](.github/workflows/): GDS, docs, test and FPGA builds

## Licence

Apache 2.0. See [LICENSE](LICENSE).
