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