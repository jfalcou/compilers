# Multi-Arch C++ & WebAssembly Development Environment

The container images the CI of a family of C++ libraries runs in, published to
`ghcr.io/jfalcou/compilers`. One directory per image, one tag per build.

| Directory | Tag | Base | What it carries |
|---|---|---|---|
| `minimal/` | `minimal-v1` | `ubuntu:resolute` | GCC 15 and 16, Clang 22, OpenBLAS, CMake, Ninja, Make, Valgrind |
| `cross/` | `cross-v1` | `ghcr.io/jfalcou/compilers:minimal-v1` | the minimal image plus the cross toolchains, QEMU, and the Android NDK |
| `wasm/` | `wasm-v1` | `ghcr.io/jfalcou/compilers:minimal-v1` | the minimal image plus Emscripten |
| `doc/` | `doc-v1` | `ghcr.io/jfalcou/compilers:minimal-v1` | the minimal image plus Doxygen and gcovr |
| `bleeding/` | `bleeding` | `ghcr.io/jfalcou/compilers:minimal-v1` | the minimal image plus the trunks of GCC and Clang |
| `basic/` | `v11` | `ghcr.io/jfalcou/compilers:cross-v1` | the cross and wasm images in one, plus Doxygen, coverage, GDB, perf |
| `mpi/` | `mpi-v1` | `ghcr.io/jfalcou/compilers:v11` | the basic image plus OpenMPI |
| `sycl/` | `sycl-v1` | `archlinux/archlinux` | Intel oneAPI DPC++, for `icpx` and SYCL |
| `cuda/` | none in use | `nvcr.io/nvidia/cuda:12.3.1-devel-ubi8` | CUDA 12.3 with CMake and Ninja |
| `previous/` | not built | | the recipes of `v6`, `v7`, `v9`, `v9b` and `v10`, kept for reference |

## Contents of `minimal/`

| Category | Tool | Version |
|---|---|---|
| C and C++ | GCC, G++ | 15 as `g++`, and 16 as `g++-16` |
| C and C++ | Clang | 22, and `clang` and `clang++` point at it |
| Standard library | libc++ and libc++abi | 22 |
| Sanitizers | compiler-rt | 22 |
| Sanitizers | `llvm-symbolizer-22`, alone of the `llvm-22` package | 22 |
| OpenMP | libomp, for `clang++ -fopenmp` | 22 |
| Numerics | OpenBLAS, its shared library alone | from apt |
| Build | CMake, Ninja, Make | from apt |
| Debug | Valgrind | from apt |
| Other | Python 3, git, curl | from apt |

Every image below starts from this image, `sycl/` and `cuda/` aside: a compiler has the same name
in each. Boost, GMP, MPFR, lld, GDB, and lcov come with `basic/`.

## Contents of the images built from `minimal/`

| Image | Tool | Version |
|---|---|---|
| `cross/` | g++-16 for aarch64, armhf, riscv64, powerpc64, powerpc64le | from apt |
| `cross/` | QEMU user mode | from apt |
| `wasm/` | Emscripten SDK, with `EMSDK`, `EM_CONFIG`, and `EMSDK_NODE` set | 5.0.5, pinned by tag |
| `cross/` | Android NDK, at `ANDROID_NDK_ROOT` | r27d, 27.3.13750724, downloaded and checked against its sha256 |
| `doc/` | Doxygen | 1.16.1, downloaded and checked against its sha256 |
| `doc/` | gcovr | 7.x, pinned: 8 counts a header once per translation unit |
| `bleeding/` | GCC trunk, as `gcc-trunk` and `g++-trunk`, which set the run path of its libstdc++ | the nightly archive of Compiler Explorer |
| `bleeding/` | Clang trunk, as `clang-trunk` and `clang++-trunk` | the nightly packages of apt.llvm.org |
| `bleeding/` | libc++ and libc++abi of the trunk, which replace 22 | the nightly packages of apt.llvm.org |

Each image starts from the tag its `BASE_TAG` argument names.

`bleeding/` takes the trunks of the day of its build: its tag has no version, and its build skips
the layer cache. Its `GCC_TRUNK_DATE` argument names another day, as `YYYYMMDD`.

## Contents of `basic/`

| Category | Tool | Version |
|---|---|---|
| C and C++ | GCC, G++ | 15 as `g++`, and 16 as `g++-16` |
| C and C++ | Clang | 22, and `clang` and `clang++` point at it |
| Standard library | libc++ and libc++abi | 22 |
| Cross compilation | g++-16 | aarch64, armhf, riscv64, powerpc64, powerpc64le |
| Emulation | QEMU user mode, with binfmt | from apt |
| WebAssembly | Emscripten SDK | 5.0.5, pinned by tag |
| Android | NDK | r27d, 27.3.13750724 |
| Documentation | Doxygen | 1.16.1, downloaded and checked against its sha256 |
| Coverage | gcovr | 7.x, pinned: 8 counts a header once per translation unit |
| Coverage | lcov | from apt |
| Build | CMake, Ninja, Make | from apt |
| Debug | GDB, Valgrind | from apt |
| Profiling | perf | from apt, `linux-perf` |
| OpenMP | libomp, for `clang++ -fopenmp` | 22 |
| Numerics | GMP, MPFR, MPFR C++, OpenBLAS | from apt |
| Other | Boost headers, clang-format, lld, llvm, Python 3, git | from apt |

### Environment

```bash
EMSDK="/opt/wasm/emsdk"
EMSDK_VERSION="5.0.5"
EM_CONFIG="/opt/wasm/emsdk/.emscripten"
EMSDK_NODE="/opt/wasm/emsdk/node/current/bin/node"
ANDROID_NDK_ROOT="/opt/android-ndk"
LD_LIBRARY_PATH="/usr/aarch64-linux-gnu/lib64:/usr/aarch64-linux-gnu/lib:/usr/arm-linux-gnueabihf/lib:/usr/powerpc64le-linux-gnu/lib/"
```

## Contents of `mpi/`

`libopenmpi-dev` and `libopenmpi40`, on top of the tag its `BASE_TAG` argument names.

## Contents of `sycl/`

`intel-oneapi-dpcpp-cpp` and its runtime libraries, GCC, CMake, Ninja, Python, git, from Arch Linux.
A job sources `/opt/intel/oneapi/setvars.sh` before calling `icpx`.

## Building and publishing

Publishing is a manual **Container Images** dispatch: pick the image, give the tag, following the
existing scheme (`v11`, `sycl-v2`). `refresh` ignores the layer cache. A pull request builds only the
images whose own `Dockerfile` it touched, under `<image>-dry-run`, and publishes nothing.

A change of an image reaches the images built from it once each is published again: `minimal`
first, the four images built from it next, then `basic`, then `mpi`. The build of a pull request
starts from the published tag of the base as well.

By hand:

```bash
docker build -t compilers:local minimal/
docker run -it --rm -v "$(pwd)":/workspace -w /workspace compilers:local
```

## Using an image


```yaml
container:
  image: ghcr.io/jfalcou/compilers:v11
```

A platform matrix names the tag alone:

```yaml
- { name: "gcc"  , preset: "gcc"  , image: "minimal-v1" }
- { name: "wasm" , preset: "wasm" , image: "wasm-v1"    }
- { name: "icpx" , preset: "icpx" , image: "sycl-v1"    }
```
