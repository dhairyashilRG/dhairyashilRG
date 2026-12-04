## Dhairyashil R. Ghatage

Performance engineer in Bangalore. I find out where the time, the cost and the failures go in
compilers, parallel code and AI agents, and I publish the measurements so others can re-run them.

Senior Member of Technical Staff at AMD, on the uProf profiler. PhD, Indian Institute of Science (2018).

Website: [dhairyashilrg.dev](https://dhairyashilrg.dev)

### Upstream

Mostly MLIR's vector and affine dialects, plus NVVM lowering.

<!-- PRS:START -->
34 merged, 6 under review. The list updates itself from [the site](https://dhairyashilrg.dev/work).

- [llvm/llvm-project#247734](https://github.com/llvm/llvm-project/pull/247734) [mlir][nvgpu] Add nvgpu.mma.block_scale and its lowering to NVVM (open)
- [llvm/llvm-project#247728](https://github.com/llvm/llvm-project/pull/247728) [mlir][affine] Load the memref dialect in affine-super-vectorize (open)
- [llvm/llvm-project#247262](https://github.com/llvm/llvm-project/pull/247262) [mlir][linalg] Mask the insert_slice write with the slice sizes (open)
- [llvm/llvm-project#247261](https://github.com/llvm/llvm-project/pull/247261) [mlir][affine] Mask SuperVectorize writes past the trip count (open)
- [llvm/llvm-project#246463](https://github.com/llvm/llvm-project/pull/246463) [mlir][ArmSME] Do not legalize writes in `vector.mask` (open)
- [llvm/llvm-project#245326](https://github.com/llvm/llvm-project/pull/245326) [mlir][x86][NFC] Drop in_bounds that the AMX dot-product test does not need (merged)
- [llvm/llvm-project#245286](https://github.com/llvm/llvm-project/pull/245286) [mlir][ArmSME] Do not use the store loop for writes with out-of-bounds rows (merged)
- [llvm/llvm-project#245272](https://github.com/llvm/llvm-project/pull/245272) [mlir][ArmSME] Swap the in_bounds flags of transposed stores via ZA (merged)
- [llvm/llvm-project#245059](https://github.com/llvm/llvm-project/pull/245059) [mlir][bufferization] Fix deallocation with single-op regions like vector.mask (merged)
- [llvm/llvm-project#245014](https://github.com/llvm/llvm-project/pull/245014) [mlir][ArmSME] Do not lower masked scalable column reads to loops (merged)
- [llvm/llvm-project#245003](https://github.com/llvm/llvm-project/pull/245003) [mlir][x86] Do not lower masked or out-of-bounds reads to AMX (merged)
- [llvm/llvm-project#244895](https://github.com/llvm/llvm-project/pull/244895) [mlir][x86] Do not lower masked reads in VectorContractBF16ToFMA (merged)
- [llvm/llvm-project#243927](https://github.com/llvm/llvm-project/pull/243927) [mlir][linalg] Do not fold tensor.pad into a read inside vector.mask (merged)
- [llvm/llvm-project#243714](https://github.com/llvm/llvm-project/pull/243714) [mlir][VectorToSCF] Clamp the create_mask bound in the scalable transposed write (merged)
- [llvm/llvm-project#243710](https://github.com/llvm/llvm-project/pull/243710) [mlir][vector] Keep the vector.mask pass-thru when dropping unit dims of a read (merged)
- [llvm/llvm-project#243425](https://github.com/llvm/llvm-project/pull/243425) [mlir][affine] Mask transfers in SuperVectorize instead of using in_bounds (merged)
- [llvm/llvm-project#241398](https://github.com/llvm/llvm-project/pull/241398) [mlir][scf] Compare vector reads and writes fully in parallel loop fusion (merged)
- [llvm/llvm-project#239699](https://github.com/llvm/llvm-project/pull/239699) [mlir][vector] Don't drop out-of-bounds leading unit dims of transfers (merged)
- [llvm/llvm-project#239583](https://github.com/llvm/llvm-project/pull/239583) [mlir][ArmSVE] Scale the scalable dim index in LegalizeTransferRead (merged)
- [llvm/llvm-project#239288](https://github.com/llvm/llvm-project/pull/239288) [mlir][memref] Fix folding alias ops into transfers masked by vector.mask (merged)
- [llvm/llvm-project#235849](https://github.com/llvm/llvm-project/pull/235849) [mlir][vector][NFC] Merge the unit-dim helpers in LowerVectorTransfer (merged)
- [llvm/llvm-project#233244](https://github.com/llvm/llvm-project/pull/233244) [mlir][vector] Check the written dims when folding a write mask (merged)
- [llvm/llvm-project#233243](https://github.com/llvm/llvm-project/pull/233243) [mlir][vector] Mask a write that fills its dims but starts at a non-zero index (merged)
- [triton-lang/triton#12219](https://github.com/triton-lang/triton/pull/12219) [TritonGPU] Fix wrong results and crashes in batched tl.dot_scaled (open)
- [llvm/llvm-project#229852](https://github.com/llvm/llvm-project/pull/229852) [mlir][vector] Fix mask rank extension for TransferWriteNonPermutationLowering (merged)
- [llvm/llvm-project#229735](https://github.com/llvm/llvm-project/pull/229735) [mlir][bytecode] Reject dialect groups with more entries than declared (merged)
- [llvm/llvm-project#229073](https://github.com/llvm/llvm-project/pull/229073) [NVPTX] Handle vector splats nested in aggregate initializers (merged)
- [llvm/llvm-project#228852](https://github.com/llvm/llvm-project/pull/228852) [MLIR][NVVM] Pass an i32 exponent to libdevice when lowering math.fpowi (merged)
- [llvm/llvm-project#228668](https://github.com/llvm/llvm-project/pull/228668) [mlir][vector] Keep a write mask that does not cover the whole vector (merged)
- [vllm-project/vllm#58911](https://github.com/vllm-project/vllm/pull/58911) [Bugfix][Parser] Emit buffered post-reasoning text when no tool parser is configured (merged)
- [llvm/llvm-project#226761](https://github.com/llvm/llvm-project/pull/226761) [mlir][scf] Fix scf.for value bounds for empty and unsigned loops (merged)
- [llvm/llvm-project#226517](https://github.com/llvm/llvm-project/pull/226517) [mlir][vector] Add an eliminate-vector-masks pass (merged)
- [llvm/llvm-project#226490](https://github.com/llvm/llvm-project/pull/226490) [mlir][linalg] Fix rank-reducing insert_slice vectorization writing to wrong dims (merged)
- [llvm/llvm-project#224105](https://github.com/llvm/llvm-project/pull/224105) [MLIR][NVVM] Add SM version requirements to mbarrier Ops (merged)
- [llvm/llvm-project#222916](https://github.com/llvm/llvm-project/pull/222916) [MLIR][NVVM] Fix the lowering of legacy mbar.arrive_drop (merged)
- [llvm/llvm-project#221595](https://github.com/llvm/llvm-project/pull/221595) [mlir][vector] Support fixed-size masks in `eliminateVectorMasks` (merged)
- [llvm/llvm-project#219681](https://github.com/llvm/llvm-project/pull/219681) [mlir][vector] Don't fold in_bounds for negative constant indices (merged)
- [llvm/llvm-project#215340](https://github.com/llvm/llvm-project/pull/215340) [mlir][vector] Add a pass to infer the in_bounds attribute (closed, superseded by [#226517](https://github.com/llvm/llvm-project/pull/226517))
- [llvm/llvm-project#214614](https://github.com/llvm/llvm-project/pull/214614) [mlir][affine] Implement ValueBoundsOpInterface for affine.for (merged)
- [llvm/llvm-project#213506](https://github.com/llvm/llvm-project/pull/213506) [mlir][vector] Don't fold in_bounds for scalable vector dimensions (merged)
- [spack/spack-packages#4291](https://github.com/spack/spack-packages/pull/4291) ucx: add external package detection (merged)
<!-- PRS:END -->

Related discussion: [RFC on `in_bounds` versus masking](https://discourse.llvm.org/t/91649), with
measurements across targets. It settled the direction the later patches follow.

### Measurements you can re-run

- [mlir-inbounds-harness](https://github.com/dhairyashilRG/mlir-inbounds-harness): on PolyBench
  `jacobi-2d` (AArch64 NEON), removing the masked loads took `llvm.masked.*` calls from 14 to 0 and
  wall clock from 14.70 to 2.89 ms (median of 21, noise floor 0.45 %). Includes the benchmark,
  the correctness oracle and a write-up of what went wrong on the first attempt
  ([ARTICLE.md](https://github.com/dhairyashilRG/mlir-inbounds-harness/blob/main/ARTICLE.md)).
- [#214614](https://github.com/llvm/llvm-project/pull/214614): loop bounds checked against an
  independent simulation, 12,536 queries with 0 unsound results, plus two mutation controls.
- [#213506](https://github.com/llvm/llvm-project/pull/213506): an out-of-bounds read reproduced
  against a guard page on SVE hardware before the fix.

I use AI coding tools and label them as LLVM's policy asks. Review, testing and responsibility for
every change are mine.

### Background

- **2024 to now, AMD.** C/C++ for the uProf profiler: MPI and OpenMP tracing, and analysis of
  compiler-generated code with the compiler and architecture teams.
- **2018 to 2024, SankhyaSutra Labs.** Built and later led a C++/MPI particle simulator (DSMC),
  2× faster than Sandia's SPARTA on the same hardware in our benchmark, run on 100+ nodes.
- **2011 to 2018, IISc Bangalore.** MSc and PhD on multiscale simulation of fluid flows: molecular
  dynamics in LAMMPS coupled to a continuum solver. Three papers
  ([Google Scholar](https://scholar.google.co.in/citations?user=40V2yM8AAAAJ),
  [ORCID](https://orcid.org/0000-0003-4516-4415)).
- **2007 to 2011, College of Engineering, Pune.** B.Tech.

### Other work

- [agent-harnesses-2026](https://github.com/dhairyashilRG/agent-harnesses-2026): studies of the
  code around AI agents (context, prompt injection, LLM judges, local models), with run ledgers.
- [Cavity2D_BiCGStab_FVM](https://github.com/dhairyashilRG/Cavity2D_BiCGStab_FVM): incompressible
  Navier-Stokes solver with a BiCGStab pressure solve, in C++.
- [SmolLM2_GroundUp](https://github.com/dhairyashilRG/SmolLM2_GroundUp): a small language model
  written from scratch.

### Contact

[hello@dhairyashilrg.dev](mailto:hello@dhairyashilrg.dev) ·
[LinkedIn](https://www.linkedin.com/in/dhairyashilrg)
