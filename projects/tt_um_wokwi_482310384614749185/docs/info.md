<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The circuit detects when a door remains open and starts counting the elapsed time. If the door stays open after the selected time interval, an intermittent alarm is activated and remains active until the door is closed.

## How to test

The desired delay is selected using a 4-position DIP switch (10, 30, 60, or 120 seconds). Once configured, the system operates automatically upon detecting that the door has been opened.

## External hardware

- Door-opening sensor (magnetic reed switch or equivalent).
- 4-position DIP switch for time configuration.
- Buzzer for audible alerts.
- Power supply.
- External 1 Hz clock signal generator.
