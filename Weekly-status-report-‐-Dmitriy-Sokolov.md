# Hi

`28 sep 2024`
- Quick look at LLVM IR

`06 oct 2024`

- LLVM building
- Quick look at list of passes

`13 oct 2024`
- Checking BPU related passes
- Reading on MBB placement/alignment

`20 oct 2024`
- Trying to trigger machine block placement during compilation
- Checking llvm related tests
- Getting familiar with riscv asm (few registers, instructions)
- Getting familiar with llvm ir, mir
- Compiling synthetic samples for riscv

`27 oct 2024`
- Trying to trigger `MachineBlocPlacement

`3 nov 2024`
- Indirect modifications in `MachineBlockPlacement` by changing logics of branch probability and block frequency passes

`10 nov 2024`
- Looking more precisely at llvm profile-guided optimization (PGO), what kind of data collected and how they are used
- Continuing `MachineBlockPlacement` modifications

`17 nov 2024`
- Analysis of the requirements on the pass that shuffles machine basic blocks
- `MachineBasicBlockPlacement` probabilities and frequencies localization

`24 nov 2024`
- Begin machine basic block shuffling pass
- Checked `CSmith` C-program generator as a way to generate suitable tests for our tool

`1 dec 2024`
- Created MBB shuffling skeleton

`8 dec 2024`
- Finished MBB shuffling pass (no configurable random)

`23 dec 2024`
- MBB shuffling pass refactoring, enable for I1L fuzzing

`14 jan 2025`
- PostgresQL build + regression tests. Going to crosscompile it
- Resolving issues with mbb shuffling: options conflicts
