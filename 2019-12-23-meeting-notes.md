# Agenda
- Opens
- Address space handling in SYCL. I tried two approaches (both are still in progress):
  - Upload current implementation (with one minor change for `addres_space` attribute) - https://github.com/bader/llvm/pull/4
  - Re-use OpenCL handling – I think it’s useful experiment to understand the problems with using OpenCL address spaces for C++ code. https://github.com/bader/llvm/pull/5
