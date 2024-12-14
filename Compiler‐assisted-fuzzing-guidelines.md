## How to fuzz anything

- Use the `--fuzz=<component's name>` option
- For reproducibility please set the `--fseed=<number>` flag, making the fuzzer use the same seed for all files in the project you're fuzzing
- When breaking a patch:
  1. Use predicate `isFuzzed` with your component added. If random numbers are required, use `fuzzedIntRange`
  2. Add an `ALWAYS_ENABLED_STATISTIC` at the top of file you fuzz: it shows how many times a predicate was accessed

*TODO: Refactor seed and statistics a bit so that we don't have to set this up*

*Note*: it is also possible to dump the seed and stats from compiler-assisted fuzzer prototype. Just pass the `-fuzz-stats-dump` and `-fseed-dump` to the Clang when compiling

## How to add new fuzzing component

- Add it to list in `Clang.cpp` (`CorrectOpts` vector)
- Create it in LLVMCompilerAssistedFuzzing library (basically add it to `FuzzInfo.*` files). Make sure to add it to `Components` array!
- Additionally add it to `--fuzz` option's Values in `Options.td`
- You're good to go

## How to write code snippets for verification

- See [this](https://riscv.org/wp-content/uploads/2018/12/14.25-Tao-Liu-Richard-Ho-UVM-based-RISC-V-Processor-Verification-Platform.pdf) presentation

## Visualizing differences in generated assembly code

The main tool for reading generated assembly code is `objdump` with `-d` option. It should be available for RISC-V in any toolchain, for example, see [here](https://syntacore.com/tools/development-tools). The general use is something like `riscv64-unknown-linux-gnu-objdump -d output.o > output_objdump.txt`. For adding source code to the outputted assembly, use `-S` option. For source code to be added, the generated binary should contain debug information.

