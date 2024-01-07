# Translation Process
1. Let _a_ be satp.PPN * 2^12, and i = 1. satp must be active i.e. the system is in S-mode or U-mode)
2. Let _pte_ be the value of PTE at address a + (va.vpn[i] * 4). If accessing PTE violates a PMA (physical memory attributes) or PMP (physical memory protection) check, raise an access-fault exception corresponding to the original access type.
3. If pte.V = 0 (not a valid PTE) or if pte.R = 0 and pte.W = 1 (violates writable pages must also be readable), stop and raise a page-fault exception corresponding to the original access type.
4. Here, we know that the PTE is valid. If pte.R = 1 or pte.X = 1, go to step 5. Otherwise, this PTE is a pointer to the next level of the page table. Decrement i. If i < 0, stop and raise a page-fault exception corresponding to the original access type. Otherwise, let a be pte.PPN * 2^12 and go to step 2.
5. At this step, a leaf PTE has been found. Determine if the requested memory access is allowed by the pte.r, pte.w, pte.x, and pte.u bits, given the current privilege mode and the value of the SUM and MXR fields of the mstatus register. If not, stop and raise a page-fault exception corresponding to the original access type.
6. If _i_ = 1 and pte.PPN[0] != 0, this is a misaligned superpage; stop and raise a page-fault exception corresponding to the original access type.
7. If pte.a = 0, or if the original memory access is a store and pte.d = 0, either raise a page-fault exception corresponding to the original access type.
8. The translation is successful.
    - pa.pgoff = va.pgoff
    - If _i_ = 1, this is a superpage translation and pa.PPN[0] = va.PPN[0] and pa.PPN[1] = pte.PPN[1]
    - Else, pa.PPN[1:0] = pte.PPN[1:0]