_This page documents the behavior of all the CSRs in our implementation_

### sstatus
0x100
- Supervisor status register
- This register is a restricted view (subset) of the mstatus register
- sie[23:20, 17, 12:11, 7, 3] are restricted (read-only 0)
- See mstatus for what the fields mean

### sie
0x104
- Supervisor interrupt-enable register
- Interrupt cause number _i_ corresponds to bit _i_ in sie
- sie[31:16] is for custom/platform use, we will make these read-only 0
- sie[15:0]: standard interrupt cause
- An interrupt _i_ will trap to S-mode if both are true:
    - Either the current privilege mode is S and the SIE bit in sstatus (mstatus) is set or the current privilege mode is U and
    - Bit _i_ is set in both sip and sie

### stvec
0x105
- Supervisor trap handler bass address
- Holds trap vector configuration
- stvec[31:2]: BASE (Trap vector base address)
    - The base address (in decimal) is 4
- [1:0]: MODE
    - This field will be read-only 0b01 (vectored)
    - All synchronous exceptions into supervisor mode will cause the pc to be set to the the address in the BASE field, whereas interrupts cause the pc to be set to the address in the BASE field plus four times the interrupt cause number (scause shifted left by 2).
- This register will be read-only 0x00000011









