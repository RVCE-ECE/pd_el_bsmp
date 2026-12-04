# Precision-Adaptive SIMD MAC Accelerator

## How it works

This project implements a configurable signed multiply-accumulate (MAC) accelerator in Verilog using GF180MCU technology.

The architecture supports three execution modes:

- INT8: one signed 8-bit multiplication.
- INT4: two parallel signed 4-bit multiplications.
- INT2: four parallel signed 2-bit multiplications.

The design supports manual mode selection or automatic precision selection. Automatic mode chooses a narrower precision only when both scalar operands can be represented exactly.

The default hardware configuration uses a 24-bit saturating accumulator, two processing stages, four supported lanes, and precision threshold 2.

## Input interface

The 8-bit ui_in port carries the command:

- Bits [7:5]: opcode.
- Bits [4:3]: requested precision mode.
- Bit [2]: packet_valid.
- Bit [1]: packet_last.
- Bit [0]: packet_start.

Precision modes:

- 00: INT8.
- 01: INT4.
- 10: INT2.
- 11: unsupported.

The bidirectional uio[7:0] bus carries operand bytes during LOAD operations and output data during READ responses.

## Commands

| Opcode | Operation | Description |
|--------|-----------|-------------|
| 000 | CONFIG | Set automatic precision enable using uio_in[0] |
| 001 | LOAD | Load operand A or B |
| 010 | EXEC | Execute MAC operation |
| 011 | READ | Read accumulator or status byte |
| 100 | CLEAR | Clear accumulator, operand flags, and error status |

For LOAD:

- Set packet_start=1 and packet_last=0 to load operand A.
- Set packet_start=0 and packet_last=1 to load operand B.

Both operands must be loaded before EXEC. Commands require packet_valid=1 and ready=1.

## Output interface

The uo_out port provides:

| Signal | Bit |
|--------|-----|
| ready | 0 |
| busy | 1 |
| mac_done | 2 |
| error | 3 |
| read_valid | 4 |
| overflow | 5 |
| mode_used[0] | 6 |
| mode_used[1] | 7 |

During a READ command, packet_start must be 0. The byte index is selected using packet_last and requested_mode[0]:

| Index | Response |
|-------|----------|
| 0 | Accumulator bits [7:0] |
| 1 | Accumulator bits [15:8] |
| 2 | Accumulator bits [23:16] |
| 3 | Status byte |

The status byte contains error_flag at bit 0, overflow at bit 1, and mode_used at bits [3:2].

READ includes a turnaround cycle before driving uio_out. The output bus is enabled only when read_valid is asserted.

## How to test

1. Apply clock and active-low reset.
2. Set ena=1.
3. Use CONFIG to enable or disable automatic precision.
4. Load operand A and then operand B using LOAD.
5. Issue EXEC and observe mac_done.
6. Issue READ commands to retrieve the signed accumulator value.
7. Use CLEAR to reset the accumulation.

The repository includes Verilog testbenches for multiplication, accumulation, precision selection, integrated MAC behavior, and the Tiny Tapeout wrapper.

## External hardware

No external hardware is required for simulation. The accelerator communicates through the standard Tiny Tapeout digital input, output, and bidirectional pins.

## Verification notes

Functional simulation and a 4,096-case adaptive-versus-INT8 benchmark passed with zero numerical error.

A GF180 physical layout has been generated. Maximum slew, fanout, and capacitance violations remain in the current physical implementation; complete electrical signoff is not claimed.
