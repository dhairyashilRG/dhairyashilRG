## Dhairyashil R. Ghatage

Performance engineer in Bangalore. Senior Member of Technical Staff at AMD, on the uProf profiler
team.

Outside work, I contribute to MLIR and LLVM (I am an LLVM committer) and study how far the work of
coding agents can be trusted. That work is personal and not part of my AMD role.

Website: [dhairyashilrg.dev](https://dhairyashilrg.dev)

### Personal work

- **Masking and bounds in MLIR.** How MLIR's vector code generation handles reads and writes that
  may run past the end of a buffer. I wrote the
  [RFC](https://discourse.llvm.org/t/91649) that led to removing the `in_bounds` attribute,
  [audited](https://github.com/llvm/llvm-project/issues/227821#issuecomment-6664834723) the code
  that reads it, and keep the
  [tracking issue](https://github.com/llvm/llvm-project/issues/240114) for the masking bugs it
  turned up.
- **GPU code generation.** Block-scaled matrix multiply (FP4, FP6 and FP8 with per-block scales)
  in MLIR's NVGPU dialect, and fixes in NVVM lowering and Triton.
- **Checking work done by coding agents.**
  [When "done" isn't done](https://github.com/dhairyashilRG/when-done-isnt-done)
  ([DOI](https://doi.org/10.5281/zenodo.23977014)), a pre-registered study of whether agent-written
  tests and reports can be trusted.

My pull requests, grouped by area, are on [dhairyashilrg.dev/work](https://dhairyashilrg.dev/work).

### Writing

- [Measuring a compiler change honestly](https://github.com/dhairyashilRG/mlir-inbounds-harness/blob/main/ARTICLE.md),
  with the [harness](https://github.com/dhairyashilRG/mlir-inbounds-harness) to re-run it
- More on [dhairyashilrg.dev/writing](https://dhairyashilrg.dev/writing)

### Previously

- SankhyaSutra Labs, 2018 to 2024: built and later led a C++/MPI particle simulator (DSMC).
- Indian Institute of Science, PhD 2018: multiscale simulation of fluid flows.
  [Google Scholar](https://scholar.google.co.in/citations?user=40V2yM8AAAAJ) ·
  [ORCID](https://orcid.org/0000-0003-4516-4415)

### Contact

[hello@dhairyashilrg.dev](mailto:hello@dhairyashilrg.dev) ·
[LinkedIn](https://www.linkedin.com/in/dhairyashilrg)
