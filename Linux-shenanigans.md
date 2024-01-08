This page documents how to compile and run the Linux kernel on IRVE and LETC

# Common initial steps

## Installing a toolchain

To compile the Linux kernel for a RISC-V platform, you need to install a toolchain.

We use https://github.com/riscv-collab/riscv-gnu-toolchain. Unlike with RVSW software,
you **must not** use the Newlib version of the toolchain, otherwise you will get
dynamic linking errors pertaining to "vDSO" (used to speed up certain system calls).

Thankfully though, you can have both toolchains installed simultaneously so you can
both compile the kernel/userspace programs and bare metal software!

1. Do `git clone https://github.com/riscv-collab/riscv-gnu-toolchain.git`

2. `cd` into the directory that was cloned

3. Do `./configure --prefix=/path/to/non/conflicting/prefix/dir --with-arch=rv32ima --with-abi=ilp32`

4. Do `make linux -j <number of threads here>` to actually compile and install the toolchain

5. Ensure all of the `riscv32-unknown-linux-gnu-` tools, contained within the `bin` subdirectory of your prefix, are in your PATH. The `riscv32-unknown-elf-` tools are the Newlib variants and, as stated previously **won't work for compiling the kernel**

With that we are ready to proceed!

## Clone the building helper repo

The repo https://github.com/angry-goose-initiative/build-linux contains helper thingamabobs to
aid in compiling the Linux kernel.

In preparation for the next steps, do the following:

1. Do `git clone https://github.com/angry-goose-initiative/build-linux.git`

2. `cd` into the directory that was cloned

# IRVE

## M-Mode Kernel

TODO

## S-Mode Kernel

TODO

# LETC

## M-Mode Kernel

TODO

## S-Mode Kernel

TODO
