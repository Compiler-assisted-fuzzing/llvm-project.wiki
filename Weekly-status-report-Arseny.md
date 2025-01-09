Use riscv64-unknown-linux-gnu-objdump -s -j .custom1 ./GlobalVarTest.out to get data (not `-d`!)

`09-jan-25`:
- [Fixed](https://github.com/Compiler-assisted-fuzzing/llvm-project/tree/ArsenyBochkarev/stats-dump-fix) stats dumping
- Investigated how to add *our* seed to noop insertion and mbb shuffling passes
- [Added](https://github.com/Compiler-assisted-fuzzing/llvm-project/tree/ArsenyBochkarev/l1d-addition) L1D fuzzing component
- [Added](https://github.com/Compiler-assisted-fuzzing/llvm-project/tree/ArsenyBochkarev/extract-global-data) global data extraction to unique sections

`22-dec-24`:
- Tried to build Linux using our Clang (unsuccessfully)
- Run stress-ng with different options
- Investigated on BB copying issue, now everything is resolved
- Prepared slides for ITMO sprint

`16-dec-24`:
- Investigated more on stress-ng cross-compilation using Clang
  - [Faced](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/13#issuecomment-2543305046) compilation with flags issue
- Investigated more on BB copying issue
  - Concerns on how our custom library should be used
  - We need to search for examples

`09-dec-24`:
- Connected & run sanity-check tests for BB extraction pass on LicheePi
  - Merged the BB extraction pass
- Reviewed changes from [this](https://github.com/Compiler-assisted-fuzzing/llvm-project/pull/20) PR
- [Investigated](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/14#issuecomment-2523724988) a lot on BB copying into buffer

`01-dec-24`:
- Organised face-to-face workshop with Syntacore in Times
- Prepared slides & held talk on workshop
- Prepared slides & held talk on ITMO Software Engineering course sprint

`24-nov-24`:
- Reviewed random noops-insertion pass (merged)
- Introduced BasicBlocksExtraction pass for task [15](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/15)
  - Essentially it is cut version of HotColdSplitting
  - Each extracted function in its own section

`17-nov-24`:
- Reviewed the MBB-placement pass (everything's OK)
- Created and ran the simple test on LicheePi for my changes

`10-nov-24`:
- [Scraped](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/9) a lot of information for instruction caches
- Investigated possible LLVM changes for L1I: unconditional HotColdSplitting pass

`03-nov-24`:
- [Fuzzed](https://github.com/Compiler-assisted-fuzzing/llvm-project/pull/8) the HotColdSplitting pass

`20-oct-24`:
- Did an initial investigation for relaxation elimination fixes
- Opened a PR for relaxations elimination
- Got the needed results, see the issue

`13-oct-24`:
- Investigated more on no-op insertion, found [this](https://reviews.llvm.org/D3392) pass (which was reverted)
- Investigated more on relocations relaxations elimination, see the initial [BPU issue](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/1)
- Found additional tests for BPU

`06-oct-24`:
- Investigated BPU structure and algorithms
- Found article with code snippets for BPU testing
- Investigated verification framework
- Found and investigated passes for basic block placement
