<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The four digital inputs represent vibration characteristics obtained from external sensors, such as MEMS accelerometers: amplitude, frequency, impact detection, and vibration persistence.

## How to test
Can be used as a hardware-based neural classifier for vibration monitoring in mechanical, automotive, and industrial systems.
Once the input signals are applied, the eight artificial neurons automatically process the binary information using fixed synaptic weights and activation thresholds. The classification results are represented by eight digital outputs, which can be connected to LEDs, a logic analyzer, or an external monitoring system.
For initial testing, users can apply the 16 possible input combinations and compare the corresponding output states against the reference truth table. Because the circuit uses combinational logic, no dedicated clock, programming interface, or external memory is required for neural inference.
## External hardware
The project requires four digital switches and eight LEDs with current-limiting resistors for basic functional testing and output visualization. For practical vibration monitoring applications, an external MEMS accelerometer, such as the ADXL355, and a signal-processing unit can generate the four digital input signals representing vibration amplitude, frequency, impact detection, and persistence.
A Tiny Tapeout demonstration PCB provides the interface to the fabricated ASIC. Neural inference itself requires no external memory, dedicated clock generator, PMOD module, or microprocessor.
