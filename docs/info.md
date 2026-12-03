<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a single-tile, SPI-controlled SPONGENT-88 hash accelerator. The SPI controller synchronizes the host's MOSI and SCK signals to the design clock, detects SPI clock edges, and passes received bits to the hash core. The core absorbs message bytes into its 88-bit state and performs the SPONGENT-88 permutations as necessary. It returns an 11-byte digest over MISO.

The SPI interface uses mode 1 (CPOL = 0, CPHA = 1), MSB-first 16-bit frames, and supports an SCK frequency up to 10 MHz. Commands write message data, configure the core, or read status and state data. The control register also supports software reset and FSM breakpoints for debugging.

The SPI pins are `uio_in[0]` (active-low chip select), `uio_in[1]` (MOSI), and `uio_in[3]` (SCK). MISO is on `uio_out[2]` and is enabled on `uio_oe[2]` while chip select is active. The remaining outputs are tied low.

![High-level functional diagram](./embed/high_level_system_diagram.JPG)

This is a brief overview of the design. For significantly more details, see the [interface specification](./spec.md), [SPI controller design](./spi_controller.md), and [SPONGENT-88 core design](./spongent_core_design.md).

## How to test

Run the cocotb Verilog testbench from the repository root:

```sh
cd test
make -B
```

The testbench exercises SPI status and control commands, resets, state reads, FSM breakpoints, and SPONGENT permutations. It also checks a known hash vector and compares randomized messages against [an existing Python implementation](https://github.com/joostrijneveld/readable-crypto). See the [full test plan](./testing/full_test_plan.md) and [testbench instructions](../test/README.md) for more information.

## External hardware

No external peripherals are required. On hardware, an SPI master is needed to send commands and message data and to read the digest.
