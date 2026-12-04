<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works
Is a proposed digital integrated circuit designed to compensate for impedance mismatch in microstrip patch antennas by selecting one of seven external reactive tuning configurations.
Its main purpose is to improve antenna matching when environmental conditions modify its electromagnetic response

## How to test
Defines how MicroMatch-8 makes decisions based on four digital inputs and generates eight digital outputs to control an external antenna impedance matching network.
Each pair of bits represents one of four reflection levels.
For example:
if the antenna has a reflection of −25 dB at 2.40 GHz and −3 dB at 2.50 GHz, the inputs would be:
A_1 A_0=00
B_1 B_0=11
Therefore, the complete input combination is 0011.

## External hardware
External hardware	Quantity	
1	Microstrip patch antenna (2.45 GHz)	
2	RF directional coupler or reflection bridge	
3	RF signal generator	
4	RF power detector	
5	2-bit ADC or comparator-based quantizer	
6	External measurement sequencer and registers	
7	RF switches	
8	RF capacitors (0.5, 1 and 2 pF)	
9	RF inductors (2, 4 and 8 nH)	
10	RF switch driver and protection circuit	
11	LEDs	
12	Current-limiting resistors	
13	DC power supply	
14	SMA connectors and 50 Ω coaxial cables	

