This page describes how to create run simulations in order to experiment with and test
LETC at full-chip, or a particular module/sub-block of LETC

# Verilator

## Prerequisites

1. You need to have Verilator installed with the relevant binaries in your PATH. See https://verilator.org/guide/latest/install.html on how to do this. Note you need a reasonably modern version of Verilator that has support for timing via C++ coroutines, since we depend on this to support pound delays in simulation.

2. If you want to actually view waves that are dumped, you likely want to install [GTKWave](https://gtkwave.sourceforge.net/) as well.

## Non-UVM Testbenches

TODO this flow may be improved in the future with makefiles potentially and better code reuse

Non-UVM testbenches can be found within the `verif/nonuvm` subdirectory of LETC.

There are three scripts present: `compile.sh`, `run.sh`, and `waves.sh`. These
compile the RTL and testbench into a simulator binary, run that binary, and open
the waves with GTKWave respectively.

In each directory you'll also find a `..._tb.sv` file containing the testbench itself,
an associated `.cpp` file used by Verilator to run the simulation, and potentially useful
GTKWave save files which will pull up many relevant signals for you to inspect.

If you want to create your own non-UVM testbench (which is really useful in particular for
quickly iterating on a design of a particular block) simply copy an existing one and modify
the files as appropriate.

## UVM Testbenches

Verilator does not support UVM at present.

# Vivado

## Non-UVM Testbenches

TODO

## UVM Testbenches

TODO
