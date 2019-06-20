Current implementation includes patches to two LLVM projects: Clang and LLVM.

In addition to that there is SYCL standard library project, which probably can be contributed with a single patch, so SYCL runtime library patches are not tracked here.

### Clang patches

I used following command to create the list of SYCL patches to clang:
```bash
git log --before="09-Apr-19" --format=format:"| [%h](https://github.com/intel/llvm/commit/%H) | %an | %s | TBD | |" --no-merges --reverse origin/master..origin/sycl -- clang
```

To get a new entries for this tables, just update the date for `--before="09-Apr-19"` and add `--since="09-Apr-19"` to avoid duplicated entries.

| Commit hash | Author/Owner | Subject | Status | Comments |
| ----------- | ------ | ------- | ------ | -------- |
| [1e0b4966ba9](https://github.com/intel/llvm/commit/1e0b4966ba9a3a8d2dad5615c5baca8bf70e8284) | Vladimir Lazarev | Added documentation. | ✔️ | Added documentation is specific to GitHub project and not applicable for up-streaming to llvm.org. |
| [f509e63e64d](https://github.com/intel/llvm/commit/f509e63e64d9b7234ee006c273033696f5175541) | Podchishchaeva, Mariya | [SYCL] Add SYCL device compilation flow. | In progress | Partially up-streamed with https://reviews.llvm.org/rL354773. Clang driver `--sycl` option is not up-streamed. |
| [03354a29868](https://github.com/intel/llvm/commit/03354a29868b79a30e6fb2c8311bb409a8cc2346) | Podchishchaeva, Mariya | [SYCL] Add SYCL Kernel entry point generation. | TBD | |
| [1e60aa69cc1](https://github.com/intel/llvm/commit/1e60aa69cc14cd28e13dab0e92aea512582818ac) | Podchishchaeva, Mariya | [SYCL][NFC] Added SPIRSYCLDevice target. | TBD | |
| [f1a7138c3ef](https://github.com/intel/llvm/commit/f1a7138c3efae93e1843bbddf7ed0cabbab33c93) | Podchishchaeva, Mariya | [SYCL] Emit OpenCL/SPIR metadata and calling convention for SYCL device code. | TBD | |
| [9a282fb1d5d](https://github.com/intel/llvm/commit/9a282fb1d5d165735c1dd2b0e457d004ecbbd29d) | Podchishchaeva, Mariya | [SYCL] Added Implicit LValueToRValue cast to lambda () operator arguments | TBD | |
| [f29e1cd65c2](https://github.com/intel/llvm/commit/f29e1cd65c27429deab78d9bd76e792ad89e6569) | Podchishchaeva, Mariya | [SYCL] Make SYCL device compiler less dependent on SYCL accessor class implementation. | TBD | |
| [2f8d0801878](https://github.com/intel/llvm/commit/2f8d0801878db2a3db4e891b03a72036de85b449) | Podchishchaeva, Mariya | [SYCL] Emit SPIR-V specific OpenCL C++ metadata. | TBD | |
| [fa1ff0a84a6](https://github.com/intel/llvm/commit/fa1ff0a84a6843341e7b53420d1f0bd71a1928cc) | Podchishchaeva, Mariya | [SYCL] Add SYCL device code attribute to clang. | In progress | https://reviews.llvm.org/D60455 |
| [e8025185829](https://github.com/intel/llvm/commit/e8025185829718e840c8e06bc25e1d8c06ed5618) | Podchishchaeva, Mariya | [SPIR-V] Enable SPIR-V format emitter in clang. | TBD | |
| [f1d20ee2094](https://github.com/intel/llvm/commit/f1d20ee209450aea8c0a382e8312ffa0932d7003) | Podchishchaeva, Mariya | [SYCL] Add SYCL kernel attribute to clang. | In progress | https://reviews.llvm.org/D60455 |
| [120b4b509d7](https://github.com/intel/llvm/commit/120b4b509d758e27c17111eaa0398b4cecf7575a) | Podchishchaeva, Mariya |  [NFC][SYCL] Refactor kernel wrapper generation. | TBD | |
| [d35c08f8c89](https://github.com/intel/llvm/commit/d35c08f8c8907a9f0243112215c39ebce2acd335) | Podchishchaeva, Mariya | [SYCL] Add C++ standard header wrappers for sycl device compilation. | TBD | |
| [70774e80158](https://github.com/intel/llvm/commit/70774e8015800f04eeb09d23e59f47ae5743b50a) | Vladimir Lazarev | [SYCL] Disable dereferenceable attribute for SPIRV emitted from SYCL 1.2.1. | N/A | The bug which was work-arounded by this change has been fixed |
| [94c1d5662cf](https://github.com/intel/llvm/commit/94c1d5662cf7d7ed1137c8d1567ffa43d7144c0c) | Podchishchaeva, Mariya | [SYCL] Don't add SYCL stream class to kernel arguments list. | TBD | |
| [9e3fcc97fbb](https://github.com/intel/llvm/commit/9e3fcc97fbbc7dff14b9809db6c87864cfcc8f15) | Podchishchaeva, Mariya | [SYCL] Set address space to accessors-related kernel arguments in accordance with accessors targets. | TBD | |
| [124a88ac597](https://github.com/intel/llvm/commit/124a88ac597b2a1151ec62b835c53e01bfa56b1f) | Podchishchaeva, Mariya | [SYCL] Mark functions that the kernels call with SYCL device attribute. | TBD | |
| [2ad1d2018e7](https://github.com/intel/llvm/commit/2ad1d2018e73c4714bb8daa1a0d77598375035b2) | Podchishchaeva, Mariya | [SYCL] Add check that accessor class declared in cl::sycl namespace. | TBD | |
| [b7a122b0c01](https://github.com/intel/llvm/commit/b7a122b0c017e38a41bf16d7edda9d1e5f8ab30c) | Semenov, Sergey | [SYCL] Remove struct and class keywords from kernel names | TBD | |
| [bab1e6a6029](https://github.com/intel/llvm/commit/bab1e6a6029f73dadbe472c2fdd541a8508798c1) | Bader, Alexey | [NFC][SYCL] Minor refactoring/fixes. | TBD | |
| [f037419866a](https://github.com/intel/llvm/commit/f037419866a39f4daca64455c21b4958a44ae16c) | Podchishchaeva, Mariya | [SYCL] Add initialization captured lambda variables of built-in types. | TBD | |
| [a11308ac24c](https://github.com/intel/llvm/commit/a11308ac24c669e40af906ed2eafa98cb8e5f1e9) | Bobrovsky, Konstantin S | [SYCL] SYCL integration header emission by device compiler | TBD | |
| [76bcf3cc531](https://github.com/intel/llvm/commit/76bcf3cc531db694c736a6d732f812b43044fb6c) | Toguchi, Michael D | [SYCL] Enable support for generating LLVM-BC with spir target | TBD | |
| [f7d0f61098e](https://github.com/intel/llvm/commit/f7d0f61098e13826e4784e2291026351e7572b7d) | Toguchi, Michael D | [SYCL] add include/sycl_wrappers header search directory for sycl device target compilations | TBD | |
| [5a3040d16fd](https://github.com/intel/llvm/commit/5a3040d16fd5f7df5c7de9a814f86fbf1a1144ef) |Bobrovsky, Konstantin S | [SYCL] Implement kernel name type to name mapping in the integration header | TBD | |
| [effac359c41](https://github.com/intel/llvm/commit/effac359c41eec8607b50e75cd1c8464ccb2c79f) | Vladimir Lazarev | [SYCL] Update integration header format to match SYCL static library compilation flow. | TBD | |
| [c2785431004](https://github.com/intel/llvm/commit/c27854310048c83a9f3edb60076e595f142f3f82) | Keane, Erich | [SYCL] Implement SYCL address-space rules. | TBD | |
| [dd5ff0a9058](https://github.com/intel/llvm/commit/dd5ff0a905835821c77baba91bc06ca5a2b8e80d) | Podchishchaeva, Mariya | [SYCL] Add ASFixer pass. | TBD | |
| [51c2fd80989](https://github.com/intel/llvm/commit/51c2fd80989772024bf79735f2fb21a953002846) | Voronov, Alexey | [SYCL] Add __set_range call for accessor class | TBD | |
| [33ff936ed64](https://github.com/intel/llvm/commit/33ff936ed649e22fb2075433a9ed7a105ef40e72) | Bobrovsky, Konstantin S | [SYCL] Cumulative patch | TBD | |
| [08b20c157ce](https://github.com/intel/llvm/commit/08b20c157ce6196f22906039859f6d70da11da4c) | Keane, Erich | [SYCL] Implement virtual-table prohibit in SYCL device code. | TBD | |
| [ee585e92902](https://github.com/intel/llvm/commit/ee585e929022791c43275bc952f67a2c5afecc04) | Toguchi, Michael D | [SYCL] Add support for -fsycl -fsycl-targets and -Xsycl-target. | TBD | |
| [4e8c5b0945b](https://github.com/intel/llvm/commit/4e8c5b0945bce8c91a8a5495b0453a86d3d9a982) | Bobrovsky, Konstantin S | [SYCL] Fix integration header generator to handle anonymous namespace. | TBD | |
| [1fface95dfc](https://github.com/intel/llvm/commit/1fface95dfc4ae695163baa6abb0f1b1e802371b) | Keane, Erich | [SYCL] Tweak v-table suppress patch to work with virtual host calls | TBD | |
| [5e3005cc869](https://github.com/intel/llvm/commit/5e3005cc869ecdb5c48e3fa518e2d2bb17036d56) | Toguchi, Michael D | [SYCL] do not add -emit-reg-funcs=0 for offload-wrapper | TBD | |
| [d37cadccbc5](https://github.com/intel/llvm/commit/d37cadccbc5f01cd8b7cc9e24e7767b5ce83cdb5) | Toguchi, Michael D | [SYCL] break out offload-wrapper step to allow usage for all sycl devices. | TBD | |
| [d97c89d7eda](https://github.com/intel/llvm/commit/d97c89d7eda58b195aed3763c66cb00d6684ed92) | Semenov, Sergey | [SYCL] Remove noinline attribute from SPIRV | TBD | |
| [58a7b249921](https://github.com/intel/llvm/commit/58a7b249921f8e32abe81b8c47da0cb807813f03) | Vladimir Lazarev | [SYCL] Use kernel types with the global namespace specifier. | TBD | |
| [eae0f80c6d9](https://github.com/intel/llvm/commit/eae0f80c6d900a4ad88ca682fe96d416a76b1144) | Bader, Alexey | [SYCL] Add missing includes in SYCL stubs for C++ standard headers. | TBD | |
| [1c93c84add1](https://github.com/intel/llvm/commit/1c93c84add1d00e7cf060553e105b8b19a1ffe61) | Bobrovsky, Konstantin S | [SYCL] Support structures as kernel parameters (compiler part). | TBD | |
| [4095f94f70f](https://github.com/intel/llvm/commit/4095f94f70fbba3489a0a40c3929f20aaa78bb13) | Bobrovsky, Konstantin S | [SYCL] Support functors as SYCL kernels (compiler part). | TBD | |
| [3ca000ad321](https://github.com/intel/llvm/commit/3ca000ad321377072f720f385c203c53b259bc4c) | Bobrovsky, Konstantin S | [SYCL] Improve SYCL API class matching. | TBD | |
| [0bab53d9323](https://github.com/intel/llvm/commit/0bab53d93230a6838e6a07531bb9798eecf30a60) | Bobrovsky, Konstantin S | [SYCL] Refactor kernel object type fields traversal. | TBD | |
| [0a83bced310](https://github.com/intel/llvm/commit/0a83bced3109e4f0129131f74397cd29b53464bd) | Bobrovsky, Konstantin S | [SYCL] Some refactoring of integration header and fix one test | TBD | |
| [e2b3b46d499](https://github.com/intel/llvm/commit/e2b3b46d49925e3f8ac5d314a637afcc9e493a4f) | Romanov, Vlad | [SYCL] Run DCE + GDCE instead of DSE. | TBD | |
| [4609257fb3c](https://github.com/intel/llvm/commit/4609257fb3ca36e210c6c93f531552bec9305705) | Bobrovsky, Konstantin S | [SYCL] Initialize the offset of the accessor class | TBD | |
| [e1c447a069c](https://github.com/intel/llvm/commit/e1c447a069c22a58187c52ce64e6828874d1280d) | Blower, Melanie | [SYCL] Add SYCL diagnostics for device side code. | TBD | |
| [adddf4ed659](https://github.com/intel/llvm/commit/adddf4ed65929c059c96b12c9acdeb51374402ed) | Romanov, Vlad | [SYCL] Ignore inline assembler in host code. | TBD | |
| [71d613946ed](https://github.com/intel/llvm/commit/71d613946ed3eec425bd876278c7d593dbf29996) | Bader, Alexey | [SYCL] Remove external dependencies from CodeGenSYCL tests. | TBD | |
| [2260ff1ea61](https://github.com/intel/llvm/commit/2260ff1ea61329baf4b4d28553685ade64990122) | Klochkov, Vyacheslav N | [SYCL] Added a new CLANG pass that adapts the names of OclCXX classes and funcs for translation to SPIRV. | TBD | |
| [19e51686542](https://github.com/intel/llvm/commit/19e51686542f66ca80be665ef2239920822e8435) | Romanov, Vlad | [SYCL] Revert "[OpenCL] Enable address spaces for references in C++" | TBD | |
| [6ca8af6656b](https://github.com/intel/llvm/commit/6ca8af6656ba9468ad3110107d4fca1bd2f549a3) | Klochkov, Vyacheslav N | [SYCL] Allow pre-declared C++ classes to be used without being defined | TBD | |
| [9be56d571e4](https://github.com/intel/llvm/commit/9be56d571e4f7bd4a2ea5fc4a379acd566c8de38) | Vladimir Lazarev | [SYCL] Add component name to install targets of offload tools. | TBD | |
| [5c727bbaeeb](https://github.com/intel/llvm/commit/5c727bbaeeb1e8be918e1ecb8a977554d3de94fc) | Voronov, Alexey | [SYCL] Fix double definition of default values for template parameters. | TBD | |
| [ed3568d6aa3](https://github.com/intel/llvm/commit/ed3568d6aa39207d9fffc27a7b9a0a246589dc9b) | Toguchi, Michael D | [SYCL] Add support ahead of time compilation support via separate compilation | TBD | |
| [8963347eae8](https://github.com/intel/llvm/commit/8963347eae874bd14bfded0f4408d33ffe20be25) | Maksimova, Viktoria | [SYCL] Use mangled identifiers for SYCL kernel names | TBD | |
| [6adb425ca6c](https://github.com/intel/llvm/commit/6adb425ca6ca5b55ad096562bab845f7ba7c47e4) | Vladimir Lazarev | [SYCL] Temporarily XFAIL failing tests. | TBD | |
| [a36d83abd47](https://github.com/intel/llvm/commit/a36d83abd47b00bccf2fb301a5dfbccd3e29eb00) | Vladimir Lazarev | [SYCL] Fixed issues found by static code analysis. | TBD | |
| [4e38c234e30](https://github.com/intel/llvm/commit/4e38c234e305dd6dc4e5df9e7e6827dc14fdda91) | Ronan Keryell | [SYCL] Fix some typos | TBD | |
| [9b838d963a6](https://github.com/intel/llvm/commit/9b838d963a681a5634ce389451245d2f34599f63) | Ronan Keryell | [SYCL][NFC] Fix wrong end-of-line encoding | TBD | |
| [4efe9fcf2dc](https://github.com/intel/llvm/commit/4efe9fcf2dc6f6150b5b477b0f8320ea13a7f596) | Blower, Melanie | [SYCL] Language restrictions for SYCL kernel functions from 6.3 section | TBD | |
| [3ce5091397c](https://github.com/intel/llvm/commit/3ce5091397c318726d86bcb2eefb9b1638cd68b7) | Podchishchaeva, Mariya | [SYCL] Added constexpr specifier to standard functions declarations in sycl_wrapper to support c++14 sources | TBD | |
| [3e645878786](https://github.com/intel/llvm/commit/3e645878786926bfe61d054964fdab0ac62a2e74) | Wyma, Brock | [SYCL] Fix incorrect line information in SYCL device code debug info | TBD | |
| [e7219557e61](https://github.com/intel/llvm/commit/e7219557e61e03d59db89346cf43a53e103973ed) | Toguchi, Michael D | [SYCL] Add support for -fsycl-use-bitcode | TBD | |
| [bae2b751d83](https://github.com/intel/llvm/commit/bae2b751d83aab3bc819796350fcc086c14ba92a) | Vladimir Lazarev | [SYCL] Change license to Apache 2.0 with LLVM exceptions. | TBD | |
| [c4e068dfb52](https://github.com/intel/llvm/commit/c4e068dfb52e0678891964212c34880f87a9f470) | Ronan Keryell | [SYCL][NFC] Remove a compilation warning with GCC 8.2.0 | TBD | |
| [e878f1d0a80](https://github.com/intel/llvm/commit/e878f1d0a80691209d67418a354e635277cf17b0) | Blower, Melanie | [SYCL] Add option fsycl-allow-func-ptr which defaults to false | TBD | |
| [971fecdc316](https://github.com/intel/llvm/commit/971fecdc316930c0c1c79283d1094ee4c4ca41e0) | Blower, Melanie | [SYCL] fix MarkFunction ASTConsumer issue with delayed instantiations | TBD | |
| [afb4152a7b8](https://github.com/intel/llvm/commit/afb4152a7b8b92639c2a6bf719060417792686b1) | Michael D Toguchi | [SYCL] link in with -lsycl when -fsycl is used | TBD | |
| [0738099b4ab](https://github.com/intel/llvm/commit/0738099b4ab8ae7322f146fa96df5165c471c1c4) | Konstantin S Bobrovsky | [SYCL] Add multiple target binaries support. | TBD | |
| [fbffaab85da](https://github.com/intel/llvm/commit/fbffaab85dae36a6157dd40f4995b0d1e959c60a) | Viktoria Maksimova | [SYCL] Enable FPGA memory attributes | TBD | |
| [ff0f21dfed3](https://github.com/intel/llvm/commit/ff0f21dfed37a0c11312a206cf5ede54cee79260) | Michael D Toguchi | [SYCL] remove usage of SPIRV library and generate SPIRV binary via llvm-spirv | TBD | |
| [f0d1636d09d](https://github.com/intel/llvm/commit/f0d1636d09d38d3642544cf27e0fb7ec577b1ca3) | Mariya Podchishchaeva | [SYCL] Switch to use one definition of SYCL runtime classes in SYCL tests | TBD | |
| [873ad55c812](https://github.com/intel/llvm/commit/873ad55c8127a6b1ff5b90c44e2d51f2e94c8274) | Alexey Voronov | [SCYL] Revert SYCL __private address space value to 0. | TBD | |
| [7edf29c6834](https://github.com/intel/llvm/commit/7edf29c68344df4a06414a9ee3166a8f6b6b316d) | Mariya Podchishchaeva | [SYCL] Fix accessor to subset of buffer indexing (compiler part) | TBD | |
| [ed0ea4527a5](https://github.com/intel/llvm/commit/ed0ea4527a5172498b8fed55713b43f1a34bc211) | Melanie Blower | [SYCL] Captured enum variables are incorrect inside SYCL kernels for CPU device | TBD | |
| [78584744f77](https://github.com/intel/llvm/commit/78584744f77dfc32d0bceb72003ca826b4dd1ef6) | Konstantin S Bobrovsky | [SYCL] Don't force SPIRV format in device binary image. | TBD | |
| [1b8c0089ad7](https://github.com/intel/llvm/commit/1b8c0089ad79ee4765051ddfc722abc31d3ddac9) | Alexey Voronov | [SYCL] Enable ext_vector_type of boolean type for SYCL language. | TBD | |
| [d50139d65c7](https://github.com/intel/llvm/commit/d50139d65c7debad5647bd95ec87f5904dae69ad) | Michael Toguchi | [SYCL] Add driver support for fat archives | TBD | |
| [7e5a7aab09b](https://github.com/intel/llvm/commit/7e5a7aab09ba7502f1fc759839d0054348816c24) | Vyacheslav N Klochkov | [SYCL] Common Reference Semantics for accessor class | TBD | |
| [11c512cbedf](https://github.com/intel/llvm/commit/11c512cbedf263132375097b9db9d6a6d647aab2) | Melanie Blower | [SYCL] Restriction : cannot capture class static var in kernel code | TBD | |

### LLVM patches

| Commit hash | Author/Owner | Subject | Status | Comments |
| ----------- | ------ | ------- | ------ | -------- |
| [1e0b4966ba9](https://github.com/intel/llvm/commit/1e0b4966ba9a3a8d2dad5615c5baca8bf70e8284) | Vladimir Lazarev | Added documentation. | ✔️ | Added documentation is specific to GitHub project and not applicable for up-streaming to llvm.org. |
| [79a49d63504](https://github.com/intel/llvm/commit/79a49d63504e5d1fc45de552414a7f4897548f69) | Podchishchaeva, Mariya | [SYCL] Added SYCLDevice env to triple. | TBD | |
| [65f8c243c48](https://github.com/intel/llvm/commit/65f8c243c48391b6e336dc2a4a9580343917cf0b) | Add SYCL-specific address spaces fixer pass. | [SYCL] Add SYCL-specific address spaces fixer pass. | ❌ | This patch is supposed to be replaced with  another solution |
| [e8025185829](https://github.com/intel/llvm/commit/e8025185829718e840c8e06bc25e1d8c06ed5618) | Vladimir Lazarev | [SPIR-V] Enable SPIR-V format emitter in clang. | ❌ | This patch adds CMake configuration enabling LLVM-SPIRV-Translator project as "standard" LLVM project. Two line patch, which pending LLVM-SPIRV-Translator project to be added to LLVM monorepo. |
| [6509eb13a48](https://github.com/intel/llvm/commit/6509eb13a48795bb1315fe115639380838c8f823) | Vladimir Lazarev | [SYCL] Add initial drop for SYCL runtime. | ❌  | This patch adds CMake configuration enabling SYCL library project as "standard" LLVM project. Two line patch, which pending SYCL library project to be added to LLVM monorepo. |
| [a36d83abd47](https://github.com/intel/llvm/commit/a36d83abd47b00bccf2fb301a5dfbccd3e29eb00) | Vladimir Lazarev | [SYCL] Fixed issues found by static code analysis. | ❌ | LLVM patch is to ASFixer pass. ASFixer related changes are not going to be upstreamed |
| [4e38c234e30](https://github.com/intel/llvm/commit/4e38c234e305dd6dc4e5df9e7e6827dc14fdda91) | Ronan Keryell | [SYCL] Fix some typos | ❌ | This patch contributes to LLVM, Clang and SYCL runtime projects. LLVM fixes are done in ASFixer pass, which is not going to be upstreamed. |
| [bae2b751d83](https://github.com/intel/llvm/commit/bae2b751d83aab3bc819796350fcc086c14ba92a) | Vladimir Lazarev | [SYCL] Change license to Apache 2.0 with LLVM exceptions. | ❌ | Not for upstream |
| [ced972ae161](https://github.com/intel/llvm/commit/ced972ae1619d38e588fbb8bc614d63ce4eef63c) | Andrew Savonichev | [SYCL] Fix ASFixer build with cmake -DBUILD_SHARED_LIBS=ON | ❌ | ASFixer related changes are not going to be upstreamed |