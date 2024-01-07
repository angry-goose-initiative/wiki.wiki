# Translation Process
1. Let _a_ be satp.PPN * 2^12, and i = 1. satp must be active i.e. the system is in S-mode or U-mode)
2. Let _pte_ be the value of PTE at address a + (va.vpn[i] * 4). If accessing PTE violates a PMA (physical memory attributes) or PMP (physical memory protection) check, raise an access-fault exception corresponding to the original access type.