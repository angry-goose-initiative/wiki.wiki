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

## Conductor UART Protocol
### Command Steps
- Controller sends full command
- Subordinate sends ACK and any needed data or sends NACK
### Command structure
- Start of transmission byte
- Command byte
- Any command specific data
- End of transmission byte

### Response structure
- Start of transmission byte
- Echo command byte
- Ack/Nack byte
- If Nack, the Nack reason byte
- If Ack, any command specific data
- End of transmission byte

### Commands
#### SYNC

