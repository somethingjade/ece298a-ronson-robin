# Testbench setup and usage

This directory contains cocotb tests for `tt_um_spongent88_top`. The tests exercise the SPI interface and SPONGENT-88 behavior in simulation. Their scenarios and expected results can also guide testing with a demo board; the cocotb test itself requires a simulation environment.

## Simulation setup

The tests require the [existing Python implementation](https://github.com/joostrijneveld/readable-crypto), which we have manually copied into the file named SPONGENT.py. All credits go to the original author.
The simulation workflow needs Python 3, GNU Make, a simulator supported by the cocotb setup, and the packages listed in [`requirements.txt`](requirements.txt). Install the Python packages using the environment and package manager appropriate for your platform. For example, from this directory:

```sh
python -m pip install -r requirements.txt
```

The provided Makefile supplies the standard cocotb entry point. From this directory, run:

```sh
make -B
```

The testbench uses SPI mode 1, MSB-first 16-bit frames, and a 10 MHz SPI clock. It exercises reset, status and control commands, state reads, breakpoints, permutation rounds, a known hash vector, and randomized messages checked against the Python SPONGENT model. Test progress and results are reported by the test environment.

The testbench requests a waveform file named `tb.fst`; whether it is generated depends on the configured simulator. If generated, open it with a compatible waveform viewer.

## Demo-board testing

For board-level testing, use a host or test setup that can act as an SPI master. The relevant signals are chip select on `uio_in[0]` (active low), MOSI on `uio_in[1]`, SCK on `uio_in[3]`, and MISO on `uio_out[2]`. Use SPI mode 1, MSB-first 16-bit frames, and an SCK frequency no greater than 10 MHz. MISO output is enabled on `uio_oe[2]` while chip select is active.

Board-specific power, logic-level, clock, reset, and connection requirements depend on the demo board. Follow that board's documentation. The test scenarios in [`test.py`](test.py) and the [full test plan](../docs/testing/full_test_plan.md) can be adapted to a board-side SPI host.

See the [Tiny Tapeout testing guide](https://tinytapeout.com/hdl/testing/) for more about the cocotb workflow.
