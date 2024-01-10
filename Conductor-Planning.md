Conductor will be a tool that facilitates sending commands from a connected computer to the LETCE SOC.

# Requirements
- A CLI tool that runs on a computer and can communicate using a serial port
- Logic on the board that receives commands and performs the specified operation (likely implemented on the ARM core)
## Command ideas
- Reset and pause execution
- Pause execution
- Step instruction
- Read from a memory location
- Read from the register file
- Read the pc
- Read the current instruction