# Testing: pLayer state

Tested using cocotb. The resulting output, implemented and integrated with the rest of the system (including spi, absorb, lfsr, sbox), was tested and compared against [an existing Python implementation](https://github.com/joostrijneveld/readable-crypto).

The pLayer implementation was rather simple, and did not need an isolated testing setup like absorb - if pLayer worked as intended, it would apply the pLayer on the state registers after sBox, and the state registers would be identical to that if we used the existing python implementation and performed the exact same steps.

Tests against pLayer also served as an overall system integration test; seeing if all the components worked together and behaved as expected. This allowed us to test multiple known-value inputs, random value inputs, as well as attempt a full permutation (45 rounds for a single permutation).

Meanwhile, we also used and tested the new breakpoint feature, as well as the 4 different commands (read_data, read_status, write_data, write_control) that can be sent to the device.

All of this was verified against the python implementation of SPONGENT.

Refer to `player` branch regarding pLayer specific python testbench.