<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a logical comparator for 2-bit unsigned magnitude. Its function is to compare two 2-bit binary numbers called A (corresponding to A1, A0) and B (corresponding to B1, B0), which represent values from 0 to 3.

## How to test

Use the first four input switches (ui_in[3:0]) to enter the binary values of A (A1, A0) and B (B1, B0). Watch the first three output pins or LEDs (uo_out[2:0]) to make sure that only the correct result lights up: LESS test (A < B): Set A = 01 and B = 10. Only uo_out[0] should light up. EQUAL test (A == B): Set A = 10 and B = 10. Only uo_out[1] should light up. GREATER test (A > B): Set A = 11 and B = 01. Only uo_out[2] should light up. Test all 16 possible combinations from the truth table (from 0000 to 1111) to make sure that never two outputs light up at the same time and that none stay off.

## External hardware

No external hardware is required. The entire circuit works and is tested using only the input switches (ui_in) and the outputs (uo_out) built into the Wokwi simulation and the Tiny Tapeout board.

