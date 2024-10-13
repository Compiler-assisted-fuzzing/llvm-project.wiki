Guidelines on how to add new fuzzing component:

- Add it to list in `Clang.cpp` (`CorrectOpts` vector)
- Create it in LLVMCompilerAssistedFuzzing library (basically add it to `FuzzInfo.*` files). Make sure to add it to `Components` array!
- Additionally add it to `--fuzz` option's Values in `Options.td`
- You're good to go

Guidelines on how to fuzz anything:

- Use the `--fuzz=<component's name>` option
- For reproducibility please set the `--fseed=<number>` flag, making the fuzzer use the same seed for all files in the project you're fuzzing 

*TODO: Refactor seed and statistics a bit so that we don't have to set this up*

Guidelines on how to write code snippets:

- See [this](https://riscv.org/wp-content/uploads/2018/12/14.25-Tao-Liu-Richard-Ho-UVM-based-RISC-V-Processor-Verification-Platform.pdf) presentation

