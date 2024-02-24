Conductor will be a tool that facilitates sending commands from a connected computer to LETC.

# Requirements
- A CLI tool that runs on a computer and can communicate using a serial port
- Logic on LETC that receives commands and performs the specified operation (likely implemented on the ARM core)
## Command ideas
- Reset and pause execution
- Pause execution
- Step instruction (This may be difficult RTL-wise)
- Read from a memory location
- Write a memory location
- Load a binary/kernel from the host/the sd card
- Read from the register file (This may be difficult RTL-wise)
- Read the pc (This may be difficult RTL-wise)
- Read the current instruction (This may be difficult RTL-wise)
- Potentially option to reprogram the PL with a new bitstream on the fly? So we don't have to reload conductor or anything, enabling faster iteration/testing