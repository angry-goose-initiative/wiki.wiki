This page details the LETC/Conductor boot flow.

# Explanation

Shortly after the board powers on, its 50MHz crystal oscillator starts up. Soon after the Ethernet PHY's PLL (on the board) locks onto this clock and generates a 125MHz clock output, which is connected to a PL clock pin.

Additionally the 50MHz clock is fed directly into the PS clock input and, once a computer is attached, it can program the OCM with Conductor ARM.

Conductor ARM begins and performs basic init, in particular setting up UART 0. It then waits for Conductor CLI to handshake and attach to it. Shortly after the Conductor CLI will boot and also look for Conductor ARM. The two will handshake and PL and main peripheral configuration will begin.

Conductor CLI is mostly idle during this time, save from servicing Conductor ARM requests and potentially prompting the user for files to load. On the other hand, Conductor ARM is busy at work configuring additional peripherals, the DRAM controller and PHY, and programming the PL with a bitstream. Once the DRAM subsystem is initialized it programs DRAM with the appropriate memory contents for LETC to use.

Now comes the tricky bit: managing LETC clocks and resets, and configuring PS-PL interfaces. **The order of operations here is VITALLY IMPORTANT to avoid issues**. TODO

# Timing Diagram

![wavedrom](https://github.com/angry-goose-initiative/wiki/assets/40674968/db4aa0fe-e968-4ed0-9716-278f4383c5fc)

## Software State Legend

### Conductor CLI

|Letter|State Description|
|-|-|
|A|Wait for CLI and handshake|
|B|Wait for ARM to perform init, printing status as we go. May require input from user to specify files to load for example.|
|C|"Running mode" state with relevant commands now accepted.|

### Conductor ARM

|Letter|State Description|
|-|-|
|A|Wait for CLI and handshake|
|B|Configure NON-PS-PL peripherals and controllers, and the PL itself. Also program DRAM.|
|C|Start PL clock and assert PL reset.|
|D|Configure PS-PL interfaces, including AXI|
|E|De-assert PL reset|
|F|"Running mode"|