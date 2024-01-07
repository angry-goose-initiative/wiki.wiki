1. Clone the [RISC-V GNU Compiler Toolchain](https://github.com/riscv/riscv-gnu-toolchain)
```
git clone https://github.com/riscv/riscv-gnu-toolchain
```

2. Install the dependencies for your system specified in the toolchain's readme

3. Run this command at the root of the toolchain:
```
./configure --prefix=/opt/riscv --with-arch=rv32ima --with-abi=ilp32
```