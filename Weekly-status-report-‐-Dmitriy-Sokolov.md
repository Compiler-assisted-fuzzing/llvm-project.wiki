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
- indirect modifications in `MachineBlockPlacement` by changing logics of branch probability and block frequency passes

`10 nov 2024`
- Looking more precisely at llvm profile-guided optimization (PGO), what kind of data collected and how they are used
- Continuing `MachineBlockPlacement` modifications

`17 nov 2024`
- TODO: create pass that shuffles machine basic blocks
- TODO: Localize changes in branch prob pass to block placement pass directly