This document briefly describes errors that may occur during LLVM/Clang usage for RISC-V target.

### Missing headers
One may encounter error for standard library headers missing when cross-compiling:
```
fatal error: 'iostream' file not found
    1 | #include <iostream>
      |          ^~~~~~~~~~
1 error generated.
```
The error means that the system doesn't see GCC cross-compiler from x86 to RISC-V (yes, even if you're using clang the GCC dependency is still there). You should either:
1. Somehow install cross-compiler GCC in your system: set it in your `$PATH`, OR
2. [Download](https://syntacore.com/tools/development-tools) or build GCC cross-compiler from x86 to RISC-V and pass two options for clang: `--gcc-toolchain=<path to GCC folder>` and `--sysroot=<path ot GCC folder>/sysroot`. Your build command will look like:
`./build/bin/clang++ --target=riscv64-unknown-linux --gcc-toolchain=/home/<путь до гцц>/ --sysroot=<путь до гцц>/sysroot/ ./test.cpp`

GCC folder should contain `sysroot` and `riscv64-unknown-linux-gnu` -- precompiled system libraries (for example `libstdc++.so`)

### llc usage
One may need to use llc to trigger certain pass, and then compile it to ELF format. To do so the following actions should be performed:
1. Emit bitcode with clang: `./build/bin/clang --target=riscv64-unknown-linux-gnu -march=rv64g -emit-llvm -c ~/test.cpp`
2. Use llc, but with some additional options: `./build/bin/llc -march=riscv64 -mcpu=generic-rv64 -mattr=+d -filetype=asm test.bc`. Note that it is not always necessary to add these attributes.
3. Use clang again: `./build/bin/clang --target=riscv64-unknown-linux-gnu test.s`

*Note*: it is possible you'll need to specify the `--gcc-toolchain` and `--sysroot` for clang in steps 1 and 3 above

### GLIBC version
GCC 13 introduced new GLIBC, which may work poorly on some of the systems. In case of such an error, try to compile with different (previous) GCC toolchain.
