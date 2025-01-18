`15-jan-25` (Syntacore):
- Transferred current context to Anton
- Anton thinks that the idea with artificial `new` operators will most likely not perform
- In final presentation we should pay attention to statistics and results reproducibility

`14-jan-25`:
- Postgres was successfully compiled (for now, for x86). All tests run approximately 5 minutes
- Stress-ng runs on timer is in process
- BB copying pass is ready and working!

`09-jan-25`:
- Next meetings: `14-jan-25` - 20:00, `19-jan-25` - 17:00
- Dmitry Sokolov should cross-compile Postgres and run benchmarks on LicheePi
  - Then we should transfer found options to CI
- CI should utilize seed!
- Dmitry Zubakhin will run stress-ng massively using builds from CI and report to [this ticket](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/21)
- Core for BB copying pass is ready, pass needs some polishing and will be published in a few days
- Global data extraction is almost done (needs some adjustments and tests on LicheePi)
  - All other L1D passes will be unlocked once BB copying pass lands

`29-dec-24`:
- We had concerns about L1D ideas from Anton, so decided to think about other ways:
  - Convert statically allocated variables to dynamically allocated variables
    - Pass for it the beginning of the optimization pipeline
    - Don't forget to delete!
    - Denis can take it
  - Artificial `operator new`s between allocations. Take a look at https://llvm.org/docs/LangRef.html#call-instruction
    - `ret attrs`? so no opt for artificial calls
  - *Note*: two passes above are quite similar to BB copying pass, so their addition can be cheap
  - Global objects extraction/shuffling to sections
- Arseny will also need to take a look at the seed and stats dumping
- We need to use our seed for BB shuffling
- Transfered some CI context:
  - Syntacore's resources are used
  - Currently only Arseny and Dmitry Zubakhin can trigger the build
  - Artifacts are on Syntacore's servers
  - Telegram bot signalizes Dmitry Zubakhin about build result

`23-dec-24` (Syntacore & ITMO):
- Tentative schedule for January (14 on request)
- L1D: indirection is the key:
  - scalar replacement of aggregates
  - devirtualization
  - GOT-like actions in middle-end: replace single `alloca` with pointer, after which goes another `alloca` to an object itself
- We need to verify everything is seed-dependent (that is, reproducible with seed)
  - CI/CD should generate seed, and dump it with run result
- We can take a look at `elf_diff` tool to compare differences in ELF files
- Outer statistics for generated binary:
  - Code size differences
  - Sections alignment (sections positioning)
  - Radars (tentative)

`22-dec-24`:
- `29-dec-24` looks like ok date for full-day coding for project. We need to see if everyone's available
- Linux build fails with `HOSTCC  scripts/basic/fixdep error: unknown target triple 'unknown'`
- L1D research has [started](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/22)
- Issues in MBB shuffling are fixed, need to do a sanity-check and merge
- BB copying issues are [resolved](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/14) as the libc links properly
- We need to ask Anton on LLVM modifications and possible projects to build
- CI/CD pipeline is on the way: we know how to dump the sources into docker image, and now we need to build them on staging

`15-dec-24`:
- Shared stress-ng [context](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/13#issuecomment-2543305046) with the team
- BB copying into buffer task:
  - Concerns on how custom library should be used
    - Arseny should look/ask for example
  - The work will continue on 
- CI/CD pipeline:
  - It should be easy to replace linux kernel for our custom one
    - It should be investigated whether we can use custom kernel instead of distributed one
  - The CI/CD pipeline will use docker image to push build, which will be pulled on our side, built and used for stress-ng cross-compilation
  - Dmitry Zubakhin will report on his CI/CD work more on thursday (`19-dec-24`)
- By thursday (`19-dec-24`) Denis's issue with connection to board should be resolved
- Arseny should compile and run stress-ng ASAP, as the ITMO deadline approaching
  - Dmitry Sokolov's branch will be used too
- BB shuffling: Dmitry Sokolov should run tests on LicheePi too

`09-dec-24` (Syntacore & ITMO):
- Shared current status
- We cay not wait for BB copying task to be completed, but launch stress-ng with current options now
- BB copying task:
  - Instead of instrumenting IR with system call, we can create a small shared library, which we will link to, and use it to allocate pages for us
- `21-jan-25` is the final sprint date
- Next meeting: `23-dec-24`, we'll need to think about 2025 schedule

`08-dec-24`:
- BB extraction pass was merged
  - Tests were run on LicheePi
- Dmitry Zubakhin continues to work on CI/CD, along with kernel swapping side-quest
- Dmitry Sokolov is almost done with MBB shuffling
  - All we can dump are some indirect facts about shuffling happened, the whole dump almost always will be too huge to understand
  - Sanity check test run on LicheePi remains
  - Possible future work (definetely not right now): more fuzzing settings
- BB copying is in progress:
  - Arseny's [concerns](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/14#issuecomment-2523724988) for BB copying into buffer are almost dispelled: we can simply declare `mmap` function as another symbols (as usual) and let the linker to do the job
  - Arseny will need to find and file the `WindowsMMap` utility in LLVM

`01-dec-24`:
- Dmitry Sokolov will need to:
  - Write notes on CSmith usage
  - Continue his work on MBB shuffling
- Dmitry Zubakhin will need to:
  - Write a tutorial for LicheePi connection on wiki page
  - Write an example of stress-ng usage
  - Continue his [work](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/19) on CI/CD pipeline
- Denis [investigated](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/14#issuecomment-2509780123) on code and relocations model
- Arseny will need to investigate on LLVM IR attributes inheritance
- Plan for BB copying pass:
   1. Add an artificial cumulative branch and do PRs there, until the whole task will be completed
   2. Add commit for code and relocation model passthrough
   3. Add pass for BB copying:
      1. Traverse LLVM module for `Function`s with `extracted` attributes
         - This should be done *after* `BasicBlocksExtraction` pass
         - Use seed to decide whether this BB should be copied
      2. Go to function call-site (see the LLVM's `use` API)
      3. Replace call with appropriate code (`mmap` + `memcpy` + `operator()`/`std::invoke`)
      4. Instrumentate extracted basic block for further size measurements somewhere near `AsmPrinter`
   4. Measure the size when the function size is almost known
- Arseny will need to test his pass on LicheePi ASAP

`28-nov-24` (ITMO):
- Shared feedback from Syntacore with ITMO curator
- We'll need to investigate whether it is possible to build Postgres with Clang at all

`26-nov-24` (Syntacore):
- Shared whole context and current tasks with Syntacore
- Copying BB into buffer task:
  - Addressed [concerns](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/14), need to investigate further:
    - Possibly take a look at how LLVM's JIT does it
    - Patch the addresses in compile-time? Looks too complex
    - Need to debug on why the C code with `-fPIC` option doesn't work: we need absolute addresses for `call`/`load`/`store`
    - If we're unable to fix the issue with PIC, we'll still need to do this task with constraints on no address-using instructions in copied BB
  - Don't postpone it, this task is possibly the most profitable one
- This sprint should be used to massively load the LicheePi board:
  - stress-ng with [lots](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/13#issuecomment-2499816257) of options
  - [CSmith](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/12) is most likely won't be somewhat effective: huge projects should be our main focus
  - Probably try out Postgres and its benchmarks too
- General quiestions:
  - CPU bugs detection: staying on binary way
  - Next CPU components to test: L1D, but right now we need to focus on the current tasks instead of widening the fuzzing components
  - Random test generations won't be effective: the CPU verifiers generate test most likely better than any open-source generator

`24-nov-24`:
- Arseny shared context of his work to the team
  - HotColdSplitting pass cut and added as BasicBlocksExtraction pass
  - We need to think about splitting global data into different section inside generated binary
- Investigation of copying BB into buffer:
  - Scenario we want to achieve with compiler methods: https://godbolt.org/z/Tzffn6GEE
  - There are major concerns about this task in general, see [here](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/14#issuecomment-2496106118)
  - If we're implementing it, this should be split in two passes:
    1. BB extraction, copying and instrumentation with custom metadata
    2. Approximate functions size calculation somewhere close to `AsmPrinter`
- MBB pass fuzzing is tested on LicheePi and ready to be merged
- CSmith investigation:
  - Not much of an effect for instruction caches/BPU: no `if` settings
  - Can be used for data caches
- MBB shuffling pass is being investigated by Dmitry Sokolov
- Dmitry Zubakhin is very close to adding SSH connection to board
- stress-ng building & usability pipeline is to be investigated

`21-nov-24` (ITMO):
- Shared current context to our curator
  - LLVM modifications for BPU are done. Next up: L1I caches
  - No huge projects for BPU, however, there are some for instruction caches
- We can try to use [CSmith](https://github.com/csmith-project/csmith) for test cases generation
- We should start playing around with [stress-ng](https://github.com/ColinIanKing/stress-ng)
- Discussed topics for face-to-face scheduled on `26-nov-24`
  - How to detect we've found a bug? Except non-returning programs
  - Any other CPU components to test
  - Present current solutions for L1I testing from LLVM side
  - Brainstorm on other ways of testing instruction caches
  - More profitable test generations

`17-nov-24`:
- Discussed future plans for face-to-face meeting with Syntacore
- Deepen team's expretise on Dmitry Sokolov on his PR (MBB-placement)
- Waiting for noop-insertion pass to land

`11-nov-24` (Syntacore & ITMO):
- Iterated with Anton on working pipeline:
  - We should run our tests ASAP
- Showed our changes to LLVM
- Decided to schedule next meeting at ITMO (Times):
  - Arseny will held talk about L1I investigation and LLVM tasks

`10-nov-24`:
- Aligned the team's expertise on L1I caches from the [issue](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/9)
- Discussed plans for L1I caches:
  - Denis can take the basic block copying to buffer
  - Dmitry Sokolov will continue his work on MBB placement: the next step is to shuffle basic blocks automatically
  - Arseny will take the function splitting: frequent function splitting (like an unconditional HotColdSplitting pass)
  - The CI and ssh is up to Dmitry Zubakhin

`03-nov-24`:
- Discussed the LicheePi bring-up:
  - The only thing that remains is an HDMI wire for Dmitry Zubakhin, so that he'll be able to boot Linux up
- Denis looked closely on `noop` insertion pass and the work on it is almost done
  - Discussed different instruction combinations which can be treated as a `noop`
  - Decided to stick with the default ones: `nop`, `add t0, t0, 0`, etc.
- Dmitry Sokolov was able to fuzz the MBB placement pass, the results are in the [issue](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/2)
- Iterated with the team on L1I cache ideas:
  - Copying a *basic block* into buffer and execute code inside the buffer looks like a great task
  - We'll need to think on how this can be done: generally it is not expressible in LLVM IR

`27-oct-24`:
- Discussed the LicheePi bring-up:
  - Arseny will need to take the board from the office ASAP
  - Dmitry Zubakhin should bring it up by weekend
  - Dmitry also should research on whether it is possible to poll CSR registers while running the fuzzed project
- Discussed the MBB placement pass automation:
  - Concern: it may become a huge work
  - Arseny will need to iterate with Anton on it. Is it possible to postpone the automation until (if?) the project will show the results
  - Dmitry Sokolov will do a research on whether it is possible to do it cheaply somehow
- Denis wanted to revive the `noop` insertion pass
- Decided for Dmitry Zubakhin to focus on the bring-up, with Arseny catching the HotColdSplitting pass fuzzing then

`24-oct-24` (ITMO):
- We need to research whether it is possible to do passes fuzzing semi-automatically:
  - For example, shuffle the MBB placement *after* the pass itself, using the analysis the pass gives back
  - This implies writing a completely new pass
- We need to iterate with Syntacore on where to take a look in caches

`21-oct-24` (Syntacore & ITMO):
- Transferred whole context on what's going on in the project
- No-op insertion:
  - As a first iteration use regular `noop` instructions
  - Consider using compressed `noop`s?
- MBB placement:
  - Play with alignment maybe? > 4kb is next page so we can consider this as a option for fuzz
- Consider mutating LLVM IR in a specific pass:
  - It is more generic approach
  - We should balance this idea with our regular approach
  - Important meeting with Daniil is scheduled on `24-oct-24`
- Note that it is possible to **retrieve BPU counters from a CPU**
- Next meeting with Syntacore is to be scheduled (as `04-nov-24` is a day-off)
- RISC-V boards are not coming soon:
  - Boards from Polytech lab are actual
  - We need to iterate with Anton on bringing up his LeechiPi

`20-oct-24`:
- Deeply reviewed first PR to our compiler-assisted fuzzer, showed the team what is expected to be an output
- Iterated with Dmitry and Denis on how to "break" their passes
- Transferred context to Dmitry on what are relaxations
- Iterated on Machine Blocks alignment:
  - it is possible to align them excessively, emulating a `noop` insertion after branches

`13-oct-24`:
- Widened and transferred context for BPU to the team (see the [issue](https://github.com/Compiler-assisted-fuzzing/llvm-project/issues/1))
- Decided what to do next: we need to start working on LLVM
  - Denis takes the [HotColdSplitting](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp) pass
  - Dmitry Zubakhin will work on reviving the [`noop` insertion pass]() for RISC-V **and** on RISC-V boards bring-up
  - Arseny will work on [relocation relaxation elimination](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/RISCV/MCTargetDesc/RISCVAsmBackend.cpp)
  - So the [Machine Block placement](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineBlockPlacement.cpp) pass remains for Dmitry Sokolov
  - All tasks will be filed as Github issues

`10-oct-24` (ITMO):
- Transferred more context and plans to curator
- Asked for literature on CPU verification via fuzzing
- We should prepare for bring-up of automatic pipeline creation (which should start soon after the RISC-V boards arrive)
- Agreed on all-hands sync-up (ITMO & Syntacore): on a next monday sync (`21-oct-24`)

`07-oct-24` (Syntacore):
- Brainstormed on where the compiler can impact the BPU:
  - Reverse the PGO data: use the probabilities from profile and reverse them
  - MBB Placement pass: excessive branching
  - Try to break the short branches strategy
  - Try to break the alignment (to the allowed point)
  - Use `nop`s before-after branches
- LicheePi and Cyclon4 boards are on the way. ETA: next week
- Think about using the [GCC Compiler farm](https://gcc.gnu.org/wiki/CompileFarm)

`06-oct-24`:
- Aligned BPU and LLVM expertises with the team
- Investigated code snippets for BPU testing
- Introduced the verification guidelines

`03-oct-24` minutes (kick-off with ITMO):
- Transferred context to curator
- First step is to try out the flow on code-snippets (not full-sized projects), return back with feedback from Syntacore

`30-sep-24` minutes (kick-off with Syntacore):
- Look for literature on compiler-assisted fuzzing
- Courses/papers/tutorials on CPU components (ITMO chip design school, Harris & Harris, etc)
  - Check out Harris & Harris in TG chat
  - ITMO chip design school link: https://www.youtube.com/@chipdesignschool/videos
  - Same for CPU verification?
- Meetings with Syntacore: biweekly 13:30 msk
  - Next meeting scheduled on 07-oct-24
- CPU components to look at:
  - BPU first to test out the flow. Check out BPU algorithm, try to take a look at Gem5 simulator. Compiler components to fuzz: conditions, BB placement
  - Next up: memory
- RISC-V boards concern: FPGA from ITMO chip design school? Boards from Syntacore (T-head, Kendryte, Banana-Pi, Lichee-Pi, etc)? Contact Maksim