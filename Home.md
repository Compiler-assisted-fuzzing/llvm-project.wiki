Welcome to the Compiler-assisted fuzzing project wiki!

## What is it
Compiler-assisted fuzzing is a non-commercial research project aiming to add a new way for hardware verification. We are intended to use compiler's inner information to generate semantically-invariant code, which will put more pressure on different CPU components. The "fuzzer" (as we call it) is essentially just the upstream LLVM with our small patches.

## How it works
We do a small modifications of LLVM passes which affect different CPU components somehow. For example: when we ask the compiler to "fuzz" a branch prediction unit, passes for [machine block placement](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineBlockPlacement.cpp) or [hot cold splitting](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp) will work a bit differently, creating a contexts which were unreachable before, with complete semantic correctness.

## How to use it
Just pass the `--fuzz=<CPU component>` option when compiling your project, and the binary generated will be different comparing to usual compilation. For further guidelines and constraints see the [wiki page](https://github.com/Compiler-assisted-fuzzing/llvm-project/wiki/Compiler%E2%80%90assisted-fuzzing-guidelines).