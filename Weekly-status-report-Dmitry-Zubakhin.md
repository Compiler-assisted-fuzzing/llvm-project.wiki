06-oct-24:

* Build LLVM by manual https://llvm.org/docs/GettingStarted.html#getting-the-source-code-and-building-llvm
* Discover [Advanced Branch Prediction presentation](https://course.ece.cmu.edu/~ece740/f15/lib/exe/fetch.php?media=18-740-fall15-lecture05-branch-prediction-afterlecture.pdf)

20-oct-24:

* Learn article Writing and LLVM Pass(https://llvm.org/docs/WritingAnLLVMPass.html)
* Try to Integrate Noop pass

Already: 
* Integrate generic approach
* x86

`26 nov 2024`
- Prepare VPN network server
- Bringup LicheePi4A (Boot Debian, Add VPN network 10.8.0.2)
Was some troubles with BSP TH1520
- Investigate stress-ng, found options for l1i, bpu, cache coherency
- TODO: CICD

`23 dec 2024`
- Investigate Linux Image boot changing(in U-Boot)
- Investigate CI Pipeline
- Add GitHub scripts to build Docker Image
- Reconfigure board setup to access uart
- Working on (pulling image to build server)