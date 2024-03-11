_This page documents the behavior of all the CSRs in our implementation_

TODO add wavedrom register diagrams for this

### sstatus
0x100
- Supervisor status register
- This register is a restricted view of [mstatus](https://github.com/angry-goose-initiative/wiki/wiki/Control-Status-Registers-(CSRs)#mstatus)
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
- stvec[1:0]: MODE
    - This field will be read-only 0b01 (vectored)
- All synchronous exceptions into S-mode will cause the pc to be set to the the address in the BASE field, whereas interrupts cause the pc to be set to the address in the BASE field plus four times the interrupt cause number (scause shifted left by 2).
- This register will be read-only 0x00000011

### scounteren
0x106
- Supervisor counter enable
- This will be read-only 0
- Thus, reads of performance counters in U-mode will cause an exception

### senvcfg
0x10A
- Supervisor environment configuration register
- senvcfg[31:8]: WPRI (read-only 0)
- senvcfg[7:4]: Allocated for future extensions, we will make these read-only 0
- senvcfg[3:1]: WPRI (read-only 0)
- senvcfg[0]: FIOM

### sscratch
0x140
- Scratch register for supervisor trap handlers
- Holds software-controlled data, must be readable and writable
- Typically, sscratch is used to hold a pointer to the hart-local supervisor context while the hart is executing user code. At the beginning of a trap handler, sscratch is swapped with a user register to provide an initial working register

### sepc
0x141
- Supervisor exception program counter
- sepc[1:0]: read-only 0 since our IALIGN=32
- When a trap is taken into S-mode (from S or U-mode), sepc is written with the virtual address of the instruction that was interrupted or that encountered the exception
- If the virtual address is invalid and can’t be stored in the register, we can convert it so it fits (not sure when this would happen)
- Can also be written by software

### scause
0x142
- Supervisor (trap) cause register
- When a trap is taken into S-mode (from S-mode or U-mode), scause is written with a code indicating which event that caused the trap
- Can also be written by software
- scause\[31]: Interrupt bit, set if the trap was caused by interrupt
- scause[31:0]: Exception code
    - This field is required to hold values 0-31 so scause[4:0] must be writable but the other bits don’t have to be thus we will make scause[31:5] read-only 0

### stval
0x143
- Supervisor bad address or instruction
- When a trap is taken into S-mode (from S-mode or U-mode), stval is written with exception-specific information to assist software in handling the trap 
    - Seems like it’s mainly for storing faulting virtual addresses
- For traps where this isn’t explicitly set to a value, it will be set to 0. In our case, all traps taken into S-mode will set this reg to 0.
- Can also be written by software

### sip
0x144
- Supervisor Interrupt Pending
- Contains information on pending interrupts
- Interrupt cause number _i_ corresponds with bit _i_ in sip
- sip[31:16]: Custom/platform use, we will make these read-only 0
- sip[15:0]: Standard interrupt causes

### satp
0x180
- Supervisor address translation and protection
- satp\[31]: MODE
    - Selects the current address-translation scheme
    - 0 means bare (no translation or protection)
    - 1 means Sv32 (Page-based 32-bit virtual addressing)
- satp[30:22]: ASID
    - Address space identifier
    - Facilitates address-translation fences on a per-address-space basis
    - We will make this field read-only 0
- satp[21:0]: PPN
    - Physical page number of the root page table, i.e. its supervisor physical address divided by 4 KiB

### mstatus
0x300
- Machine status register (low)
- mstatus[31]: SD
    - Read-only and set if FS, VS, or XS is set to 11. Since those are read-only 0, this will also be read-only 0
- mstatus[30:23]: WPRI (read-only 0)
- mstatus[22]: TSR
    - Trap SRET
    - When this field is set, attempts to execute SRET while operating in S-mode will raise an illegal instruction exception
- 











