# IRVE

TODO

# LETC

TODO improve this

Path | Description
-----|-------------
/rtl | SystemVerilog RTL files (synthesizable)
/rtl/common | Generally useful IP (not LETC specific, but used in LETC)
/ide | IDE-specific files (ex. Vivado, Quartus)
/verif | Files for verifying RTL (non-synthesizable)
/verif/lib | Reusable SystemVerilog files in testbenches / for UVM purposes
/verif/nonuvm | Designer (non-uvm) testbenches (for immediate testing and debugging purposes)
/verif/uvm | Proper UVM testing framework
/synth | Files to synthesize LETC
/synth/subblock | Files to synthesize individual LETC sub-blocks and IP (out of context synthesis)