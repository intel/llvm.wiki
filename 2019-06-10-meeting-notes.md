## Agenda
- Opens
- Integration header: pro and cons
- Missing optimization opportunities for device code. E.g. accessor offset, ND-range global offset
- libcxx declares `__global()` function which conflicts with OpenCL keyword (see https://github.com/intel/llvm/issues/186)
- SYCL device code outlining attributes (https://reviews.llvm.org/D60455)
  - Discuss blockers and next steps
