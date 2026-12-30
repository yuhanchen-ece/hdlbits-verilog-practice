# Edge Capture Register Simulation

## Objective

The goal of this experiment was to simulate a 32-bit edge capture register. The circuit detects when an input bit changes from `1` to `0`. After a falling edge is captured, the matching output bit stays at `1` until the register is reset.

## Tools

- Icarus Verilog
- GTKWave

## Test Cases

1. **Synchronous reset**

   At the beginning of the simulation, `out` was unknown because the register had not been reset. When `reset` was high at the 25 ns rising clock edge, `out` changed to `00000000`.

2. **Full falling-edge capture**

   The input was set to `FFFFFFFF` and then changed to `00000000`. At the 55 ns rising clock edge, the register captured all 32 falling edges, so `out` became `FFFFFFFF`.

3. **Sticky output**

   The input remained at `00000000` for another clock cycle. At the 65 ns rising edge, `out` was still `FFFFFFFF`. This showed that captured bits stay set until reset.

4. **Partial falling-edge capture**

   The input changed from `000000FF` to `0000000F`. At the 95 ns rising edge, `out` became `000000F0` because only bits 7 through 4 had falling edges.

5. **Accumulated capture**

   The input was changed to `0000F00F` and sampled by the circuit. It was then changed back to `0000000F`. At the 115 ns rising edge, the new falling edges were added to the previous result, so `out` became `0000F0F0`.

6. **Final reset**

   Reset was asserted again at 120 ns. The output did not clear immediately. It changed to `00000000` at the next rising clock edge, showing that the reset is synchronous.

## Waveform

![Edge Capture Register Waveform](edge_capture_register_waveform.png)

## Observations

At 95 ns and 115 ns, `in` had the same value of `0000000F`, but `out` was different. At 95 ns, `out` was `000000F0`, and at 115 ns, it was `0000F0F0`.

## What I Learned

I used `last` to store the previous input and `~in & last` to detect falling edges. At 115 ns, `~in & last` was `0000F000`. By using `out | (~in & last)`, I kept the bits that were already captured at 95 ns.