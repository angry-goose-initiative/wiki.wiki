LETC is the Little Engine That Could (Run Linux).

We are targeting a Zync 7000 series Xilinx FPGA, specifically the one on the Digilent Cora Z7.

TODO add more to description

# Top Level Block Diagram

![letc_fc drawio](https://github.com/angry-goose-initiative/wiki/assets/40674968/6629c00e-93e2-4735-9911-9f51e2992cd5)

# Requirements/Goals

- LETC Core
  - 30MHz performance target with average CPI of 1.5 (assuming cache and TLB hits)
  - RV32IMAZicsrZifencei, but leniency of implementing certain CSRs and instructions in M-mode code.
    - We should strive to at least do multiplication in hardware. See the EEI for what we finally end up doing
  - Single hart, very basic branch prediction (static even)
  - L1 instruction and data caches, x KiB each
  - ITLB and DTLB, x entries each, (shared?) hardware page table walker
  - AXI4 manager, single port

- LETC Matrix
  - todo

todo others
  