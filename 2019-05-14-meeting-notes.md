## Agenda

- Opens
- New updates in the issue [#59](../issues/59) about reuse of "OpenCL device mode" in SYCL implementation.
  - Anastasia posted a number of questions she wants to be resolved before we start upstreaming SYCL patches https://github.com/intel/llvm/issues/59#issuecomment-488620434.
  - SYCL math built-in functions implementation: SPIR-V vs OpenCL built-ins.

## Meeting minutes

**Participants**: Alexey Bader, Hal Finkel, Nevin Liber

It was a short meeting as most of the regular participants were at IWOCL.
We briefly talked about how OpenMP compiler handles calls to C/C++ standard library in the offloaded code (e.g. math functions).