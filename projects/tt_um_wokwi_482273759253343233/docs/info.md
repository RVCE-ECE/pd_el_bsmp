<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a 4-bit digital magnitude comparator designed using basic combinational logic gates (NOT, AND, NOR, and OR)
The circuit takes two 4-bit binary numbers (A_3A_2A_1A_0 and B_3B_2B_1B_0) from the 8 input pins (`ui_in[7:0]`). First, it compares each corresponding bit pair using NOT, AND, and NOR gates to detect bit-by-bit equality (A_i = B_i) as well as individual greater-than (A_i > B_i) and less-than ($A_i < B_i$) conditions. Then, cascading combinational logic evaluates the bits from the most significant bit (MSB) to the least significant bit (LSB) to determine the overall relationship between the two numbers (A > B, A < B, or A = B).
Finally, the result is routed to the output pins (`uo_out`) to drive the 7-segment display, visually indicating the comparison outcome.

## How to test

1. **Start Simulation:** Click the green play button (▶) in Wokwi to start the simulation.
2. **Set Inputs:** Use the 8-position DIP switch connected to the input pins (`ui_in`) to enter two 4-bit binary numbers:
   * Switches 1–4 represent the first 4-bit number (A), where Switch 1 is the LSB ($A_0$) and Switch 4 is the MSB (A_3).
   * Switches 5–8 represent the second 4-bit number (B), where Switch 5 is the LSB ($B_0$) and Switch 8 is the MSB (B_3).
3. **Observe Output:** Because this is a purely combinational circuit, the output updates immediately without needing clock pulses. Look at the 7-segment display connected to the output pins (`uo_out`):
   * **Top segment (`A` / `uo_out[0]`):** Lights up when A > B.
   * **Middle segment (`G` / `uo_out[6]`):** Lights up when A = B.
   * **Bottom segment (`D` / `uo_out[3]`):** Lights up when A < B.

## External hardware

No external hardware is required beyond the standard Tiny Tapeout demo board components (DIP switches for inputs and the onboard 7-segment LED display for outputs).
