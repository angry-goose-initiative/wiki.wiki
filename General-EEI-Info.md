To run the Linux kernel, we implement the base integer ISA (RV32I) as well as the M, A, Zifenci, and Zicsr extensions.

Using SV32 which is the only paging option for a 32-bit system

Since we only have a single hart, we support both RVWMO and RVTSO binaries

Details about CSRs are on [this page](https://github.com/angry-goose-initiative/wiki/wiki/Control-Status-Registers-(CSRs))