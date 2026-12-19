# SOP CUDA 13.5

Scope: native CUDA C/C++ development, build, deployment, and upgrade work targeting
NVIDIA CUDA Toolkit 13.5 (including 13.5 Update 1). Apply together with
`SOP-CPP.md`, `SOP-Security.md`, and, for ML workloads, `SOP-MLOps.md` /
`SOP-LLMOps.md`. Facts below were verified against NVIDIA's official
documentation on 2026-12-20; re-verify before relying on them after a newer
toolkit or driver release.

## Verified Baseline (CUDA 13.5 / 13.5 Update 1)

- Corresponding driver branch: **R620**. Existing CUDA 13.x applications run on
  drivers >= 580 under CUDA minor-version compatibility, but CUDA 13.5 new
  features and newly enabled platforms require an R620-or-later driver.
- The NVIDIA driver is **not bundled** with the toolkit: on Windows since
  CUDA 13.1, on Linux since CUDA 13.4. Install driver and toolkit as separate
  layers, driver first, from NVIDIA's official download pages.
- Minimum GPU architecture for the CUDA 13.x family is Turing
  (compute capability 7.5); Maxwell, Pascal, and Volta are no longer
  supported. Keep a CUDA 12.x toolkit if those GPUs must be targeted.
- 13.5 Update 1 component versions include: NVCC / NVRTC / nvJitLink 13.5.79,
  CUDA Runtime (cudart) 13.5.76, CCCL (Thrust / CUB / libcu++) 3.5.0,
  cuBLAS 13.11.0.59, cuFFT 12.5.0.65, cuSPARSE 12.9.8.2,
  Nsight Compute 2026.4.1.3, Nsight Systems 2026.5.2.448.
  Record the exact component versions of the installed toolkit; do not assume
  "13.5" alone identifies the build.
- PTX ISA 9.5 is supported by the 13.5 compiler.
- Headline platform changes in 13.5:
  - NVIDIA Vera Rubin support is GA (was early developer access).
  - Windows on Arm (GA since 13.4) extends to NVIDIA DGX Station for Windows.
  - Locality-domain SM partitioning can include supplemental SMs via
    `cudaDevSmResourceGroupLocalityDomainSupplementalSms` with
    `cudaDevSmResourceGroupLocalityDomainId`; use `cudaDevSmResourceSplit()`
    discovery mode instead of hard-coding partition sizes.
  - MPS v3: weighted timeslicing, SM-partition load balancing
    (`--max-chunks`, `--shareable=true`), cgroup v2 based routing to MPS
    namespaces, and per-namespace SM partition assignments (these take
    precedence over `CUDA_MPS_SM_PARTITION`).
  - CUDA Graphs support batched 1D copies: `cudaMemcpyBatchAsync` can be
    stream-captured, and batched-copy node addresses/sizes can be updated
    without changing graph structure.
  - CUDA Tile: multi-GPU communication inside Tile kernels (unicast pointers
    over NVLink; multicast / multimem on NVSwitch + NVLink SHARP), and
    Tile-to-SIMT interoperability as a **public preview** limited to SIMT
    library device functions (NVSHMEM, CCCL Coop, Warp, MathDx). Calling
    user-defined `__device__` functions from Tile is not in 13.5.
  - CUDA Python `cuda.core` 1.2: batched copies (`copy_batch`),
    Programmatic Dependent Launch via `LaunchConfig`, more flexible CUDA
    Graph node updates.
  - CCCL 3.5: public CUB tuning policies (`cuda::execution::tune(...)`),
    `cub::DeviceBatchedTopK`, run-to-run reproducible floating-point scans
    (`cuda::execution::require(cuda::execution::determinism::run_to_run)`).
  - Windows driver modes on Rubin and later: WDDM and MCDM only.
    **TCC is not supported on Rubin and later GPUs**; audit deployment tooling
    that assumes TCC before migrating.

## Preflight Gate (before install or upgrade)

1. Inventory first, change nothing yet:
   - `nvidia-smi` (GPU model, compute capability, driver version, VRAM).
   - `nvcc --version` and `nvcc --list-gpu-arch` for the installed toolkit.
   - Host compiler version (`gcc --version` / `clang --version` / MSVC) and OS
     release; check both against the 13.5 installation guide tables for the
     exact OS/architecture. NVCC checks the host compiler major version;
     an out-of-table major version is unsupported even if install succeeds.
2. Confirm every target GPU is compute capability >= 7.5. If any target is
   older, stop: that target stays on CUDA 12.x.
3. Confirm the driver plan: R620+ if any 13.5 feature or newly enabled
   platform is used; >= 580 only for plain minor-version compatibility of
   existing 13.x binaries. Never let a toolkit installer silently replace a
   pinned production driver.
4. Pin exact versions in the project record: toolkit update level, driver
   branch/version, host compiler, and the `-gencode` architecture list.
5. On shared/production machines, snapshot or otherwise prepare rollback
   (previous toolkit path, previous driver) before upgrading either layer.

## Build Rules

1. Name architectures explicitly; do not ship `-arch=native` builds beyond
   the build machine. Example fat binary:
   `nvcc -O3 -gencode arch=compute_86,code=sm_86 -gencode arch=compute_120,code=[sm_120,compute_120]`
   (sm_86 = RTX 30 series, sm_120 = RTX 50 series; verify each target's
   compute capability and that `nvcc --list-gpu-arch` lists it).
   Include PTX for the newest target when forward compatibility matters, and
   remember PTX JIT of newer PTX can fail on older drivers within minor-version
   compatibility.
2. Architecture-specific (`sm_XXa`) and family (`sm_XXf`) targets only when
   the required instructions are actually used; document why, since they
   narrow where the binary runs.
3. Tile code: enable explicitly (`-enable-tile`), target sm_80 or newer for
   Tile code generation, and treat Tile-SIMT interop as preview — isolate it
   behind a build flag with a SIMT fallback path.
4. Check every CUDA API return code (or use a checked wrapper); synchronize
   and check errors after kernel launches in debug and CI builds.
5. Prefer CCCL / Thrust / CUB and cuBLAS/cuFFT/cuSPARSE over hand-written
   kernels for standard primitives; when reproducibility matters, request it
   explicitly (e.g. CCCL 3.5 deterministic scan) and record GPU model +
   build flags with results, since reproducibility is per-GPU/per-build.
6. Keep host/device code boundaries explicit: ownership of device memory
   (RAII wrappers), stream ownership, and synchronization points documented
   at public interfaces (see `SOP-CPP.md`).

## Validation Gate

- Correctness: unit tests against a CPU reference on each target
  architecture; run Compute Sanitizer (memcheck/racecheck) on representative
  kernels before release.
- Performance claims require measurement on the target GPU with the pinned
  driver/toolkit, Nsight Systems for timeline and Nsight Compute for kernel
  metrics; report GPU, driver, toolkit, clocks/power state if known, and
  input sizes with every number. Vendor-quoted speedups are not results.
- Multi-GPU / MPS / locality-domain changes require a test under the actual
  sharing configuration (MPS namespace, partition assignment, cgroup routing),
  not only on an idle single GPU.
- Upgrade validation: rebuild with 13.5, rerun the full test suite, and
  compare outputs and timings against the previous toolkit before switching
  production; keep the old toolkit installed side-by-side until sign-off.

## Deployment Rules

1. Ship driver requirements with the artifact: minimum driver branch,
   whether 13.5 features are required (R620+) or minor-version compatibility
   suffices (>= 580), and supported compute capabilities.
2. Do not bundle or auto-install drivers from application installers;
   direct operators to NVIDIA's official driver download.
3. On Windows Rubin-or-later deployments, verify WDDM/MCDM configuration;
   remove TCC assumptions from scripts and documentation.
4. Log at startup: GPU model, compute capability, driver version, CUDA
   runtime version, and selected device — version skew is the first suspect
   in field failures.

## Sources (official, verified 2026-12-20)

- CUDA Toolkit 13.5 Update 1 Release Notes:
  https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html
- NVIDIA CUDA 13.5 Brings NVIDIA Vera Rubin GA Support (developer blog):
  https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/
- CUDA Installation Guide for Linux (13.5):
  https://docs.nvidia.com/cuda/cuda-installation-guide-linux/
- CUDA Installation Guide for Microsoft Windows (13.5):
  https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html

## Completion Gate

- Preflight inventory recorded (GPU/CC, driver, toolkit update level, host
  compiler, OS) and all targets confirmed CC >= 7.5
- Architecture list explicit in build files; no `-arch=native` in shipped
  artifacts
- Tests + Compute Sanitizer pass on each target architecture
- Performance numbers measured on target hardware with versions stated
- Driver requirement (R620+ vs >= 580) documented with the artifact
- Rollback path to previous toolkit/driver verified before production switch
