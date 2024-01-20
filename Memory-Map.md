_This page documents the physical memory map of our implementation_

| Region | Start (inclusive) | End (inclusive) | Size |
| - | - | - | - |
| RAM | 0x00000000 | 0x03FFFFFF | 64 MiB |
| RAM | 0xC0000000 | 0xC3FFFFFF | 64 MiB |
| Mem Mapped CSR's | 0xFFFFFFE0 | 0xFFFFFFEF | 16 B |
| 16550 UART | 0xFFFFFFF0 | 0xFFFFFFF7 | 8 B |
| IRVE debug output | 0xFFFFFFFF | 0xFFFFFFFF | 1 B |

Note that the physical address space is actually 34 bits, but an address outside the 32-bit range can only be accessed using virtual memory. We won't place anything at any of these addresses.