# Testing: SPI module

Tested using cocotb and cocotbext-spi python module. A slightly outdated but relatively accurate gtkwave form is shown below.

![GTKWave screenshot of SPI transaction](embed/spi_gtkwave.png)

The waveform shows general spi transactions where the host writes some values, and expected values are outputed. cs_n (`uio_in[0]`), mosi (`uio_in[1]`), miso (`uio_out[2]`), and sck (`uio_in[3]`) are shown.

Note that this was tested independently of the spongent88 module, and instead used a custom substitute module to replicate similar but simpler behavior of the spongent88 module. All external and internal wiring from the top level remained the same. The substitute module, named spi_test, read the message sent in from spi module, and was checked to send all 0's, all 1's, an alternating pattern of 1's and 0's, or a subset of the original message, back to spi and out to the python test bench.

Using the cocotbext-spi python module, data was sent to the tinytapeout, data was returned, and compared to expected values. A rather important characteristic to test was the time delay component used in the spi module to synchronize the driving output with the sck (spi_clock).

How fast can the spongent88 module react to the input on a spi_clock falling edge - can it perform all necessary internal state transitions and comb/seq logic before the next immediate spi_clock rising edge?

Our goal was to byte-align data coming out of the spongent88 module to simplifiy the interpretation of data on the host side, and so we introduced a shift register in the spi module for this purpose. When tested with the substitute module, spi_test, the output was functionally expected, but during integration with the actual spongent88 module, minor changes were made to accomodate for slight timing discrepancies.

The end conclusive test involved running what was already developed for absorb, lfsr, and sbox, now hooked up to the spi interface rather than directly wiring to the bidirectional pins, and compared against expected values generated from the python implementation of SPONGENT as was used when individually testing each component absorb, lfsr, sbox.

i.e. using cocotbext-spi, sending X through SPI should receive Y, where Y is the expected value of the state register after applying absorb, lsfr, and sbox.

Refer to the branch `spi-testing`, `spi-integration`, and even `player` for the python testbench.