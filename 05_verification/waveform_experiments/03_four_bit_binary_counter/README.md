# Four-Bit Binary Counter Simulation

## Objective

The goal of this experiment was to simulate a four-bit binary counter. The counter increases by one at each rising clock edge when reset is low. Because it has four bits, it can count from `0` to `15` before returning to `0`.

## Tools

- Icarus Verilog
- GTKWave

## Test Cases

1. **Initial synchronous reset**

   At the beginning of the simulation, `q` was unknown because the counter had not reached a clock edge yet. Reset was high, so `q` changed to `0` at the first rising clock edge. This showed that the reset is synchronous.

2. **Basic counting**

   Reset was released, and the counter increased from `0` to `5`. The value of `q` changed only at rising clock edges.

3. **Reset during counting**

   Reset was asserted again after the counter reached `5`. The value did not change immediately. At the next rising clock edge, `q` returned to `0`.

4. **Full four-bit count and overflow**

   After reset was released again, the counter continued through the hexadecimal values `9`, `A`, `B`, `C`, `D`, `E`, and `F`. At the next rising clock edge, it returned from `F` to `0`. This verified the four-bit overflow behavior.

5. **Final reset**

   Reset was asserted one more time near the end of the simulation. At the next rising clock edge, `q` returned to `0` and stayed there for another clock cycle so the result was easy to see in the waveform.

## Waveform

[![Four-Bit Binary Counter Waveform](four_bit_binary_counter_waveform.png)](four_bit_binary_counter_waveform.png)

## Observations

At 65 ns, `q` went from `5` to `0` because reset was high. At 225 ns, `q` went from `F` to `0` even though reset was low.

## What I Learned

I didn't need to add a condition to reset the counter when it reached `15`. Adding 1 to `1111` gives `10000`, but since `q` only has four bits, it stores `0000`.