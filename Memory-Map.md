_This page documents the physical memory map of our implementation_

| Region | Start (inclusive) | End (inclusive) | Size |
| - | - | - | - |
| RAM (Intended for M-Mode) | 0x00000000 | 0x03FFFFFF | 64 MiB |
| RAM (Intended for S-Mode) | 0xC0000000 | 0xC3FFFFFF | 64 MiB |
| ACLINT | 0xF0000000 | 0xF000BFFF | 48 KiB |
| 16550 UART | 0xF1000000 | 0xF1000007 | 8 B |
| IRVE Debug Address (Output) | 0xFFFFFFFF | 0xFFFFFFFF | 1 B |

Note that the physical address space is actually 34 bits, but an address outside the 32-bit range can only be accessed using virtual memory. We won't place anything at any of these addresses.