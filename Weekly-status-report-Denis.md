`06-oct-24`:

- Investigated BPU structure and algorithms
- Build LLVM
- Quick look at main LLVM passes
- Investigated adding new options to LLVM and checking them inside passes

`20-oct-24`:

- Look at LLVM-related tests
- Trying to right code snippets
- Looking at LLVM IR
- Looking at RISCV asm
- Investigating Hot Cold splitting pass in scope of BPU fuzzing

`10-nov-24`:

- Continuing rewriting nope insertion pass
- Looking at RISCV L1I cache in scope of fuzzing variants
- Investigating possibilities of dynamic basic blocks movement for L1I cache fuzzing purposes

`24-nov-24`:

- Implemented NoopInsertionPass (merged)
- Investigated bounderies and limitations of dynamic basic blocks movement
- Explored ways of extraction basic blocks from function

`08-dec-24`:

- Investigated ways of generating code without relative addressing
- Implemented passing `-relocation-model=static` and `-code-model=large` options to llvm
- Looked at possibilities of generating OS specific functions (`mmap`) from LLVM IR
- Started implementing pass for copying BBs into dynamically allocated buffer

`22-dec-24`:

- Started implementing BB Copying pass based on latest investigations

`12-jan-25`:

- Implemented BB copying pass (merged)
- Investigated ways of fuzzing L1D (fake allocations, dynamically allocate local variables)
