todo introduction

F1/2, E1/2 TLB/cache brainstorming:

Vivado SRAM has address registers at input, no registers at output. Synth tool recommends that there are output flops as well (making it two cycles of latency).

Possible solution: concede flop-based TLBS, keep SRAM-based cache. Address register of SRAM becomes output flop of F1/E1, output register of SRAM is output register of F2/E2.

# Top LETC Core Diagram

![letc_core_top-v0 6 0 drawio](https://github.com/angry-goose-initiative/wiki/assets/40674968/c56e9117-f1b0-4bbb-811a-abd3418e4382)

# Register File

![letc_core_rf drawio](https://github.com/angry-goose-initiative/wiki/assets/40674968/10645ca3-9462-46cc-9556-72977485a25a)

# AXI FSM

![letc_core_axi_fsm drawio](https://github.com/angry-goose-initiative/wiki/assets/40674968/429d4236-9ddd-46e0-a68d-a2c4d7bdfd8b)
