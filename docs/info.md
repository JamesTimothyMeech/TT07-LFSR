## How it works

This is a 32-bit linear feedback shift register (LFSR) that makes one pseudo-random bit per clock. A small Wishbone-style bus loads the seed, so the design fits in Tiny Tapeout's pins.

On each rising edge of `clk` the LFSR shifts by one, and the new bit is `ff[31] ^ ff[6] ^ ff[5] ^ ff[1]`. Its polynomial, x^32 + x^30 + x^26 + x^25 + 1, is primitive, so every nonzero seed gives a sequence that repeats only after 2^32 - 1 = 4,294,967,295 bits. A seed of 0 is the one exception: the LFSR stays at 0.

### Writes

A write happens on a rising edge of `clk` while `cyc`, `stb` and `we` (uio[0], uio[1], uio[2]) are all 1. The address is on uio[5:3] and the data on ui[7:0].

| Address | Data | Effect |
| --- | --- | --- |
| 0 to 3 | one seed byte | address 0 is bits 7 to 0, address 3 is bits 31 to 24 |
| 4 | 1 | hold the LFSR at 0 |
| 4 | 2 | load the seed (the LFSR sits at the seed) |
| 4 | 0 | run |
| 5 to 7 | anything | clear the seed to 0 |

At address 4 only data bits 0 (hold at 0) and 1 (load seed) are used. If both are 1, hold at 0 wins.

### Reads

While `cyc` = 1, `stb` = 1 and `we` = 0, each rising edge of `clk` puts the LFSR's next bit on uo[1]. The LFSR runs whether or not you read it, so you only see the bits made during a read. Outside a read, uo[1] keeps its last value.

uo[2] (ack) is 1 on the clock after any clock where `stb` is 1, for reads and writes. uo[0] (stall) is always 0. uo[7:3] are always 0. All uio pins are inputs.

### Clock

Use up to 10 MHz. The design was built for 50 MHz and meets timing there, so 10 MHz leaves margin. Slower is fine, including stepping the clock by hand.

### Reset

`rst_n` only clears ack. The seed, the control register at address 4 and the LFSR are not reset and start undefined. Write 1 to address 4 first.

## How to test

The TT07 demoboard is all you need: its RP2040 drives the bus and the clock and reads uo[1].

1. Write 1 to address 4 to hold the LFSR at 0.
2. Write the four seed bytes to addresses 0 to 3. Use any value except 0.
3. Write 2 to address 4 to load the seed, then 0 to address 4 to run.
4. Hold a read cycle (`cyc` = 1, `stb` = 1, `we` = 0) and read uo[1] after each clock.
5. Check that each bit equals the XOR of the bits 2, 6, 7 and 32 places before it.

The script test/chip/test_on_chip.py in the project repository does these steps in the board's MicroPython REPL. The cocotb testbench in test/test.py does the same in simulation.

## External hardware

None. The TT07 demoboard on its own is enough.
