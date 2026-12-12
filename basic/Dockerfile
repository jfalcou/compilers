##======================================================================================================================
##  Multi-Arch C++ & WebAssembly Development Environment
##
##  The cross image plus Emscripten and the Android NDK, each taken from the image that installs it, Doxygen, and the
##  tools of coverage, debugging and profiling. Everything the final image keeps from another image arrives through
##  COPY --link.
##======================================================================================================================
# syntax=docker/dockerfile:1.7

ARG CROSS_TAG=cross-v1
ARG WASM_TAG=wasm-v1
ARG ANDROID_TAG=android-v1
ARG EMSDK_VERSION=5.0.5
ARG DOXYGEN_VERSION=1.16.1
ARG DOXYGEN_SHA256=a56f885d37e3aae08a99f638d17bbb381224c03a878d9e2dda4f9fa4baf1d8bd

FROM ghcr.io/jfalcou/compilers:${WASM_TAG}    AS wasm
FROM ghcr.io/jfalcou/compilers:${ANDROID_TAG} AS android

##======================================================================================================================
## DOXYGEN - a single binary, fetched by pinned version and verified before it is unpacked
##======================================================================================================================
FROM ubuntu:resolute AS doxygen

ARG DOXYGEN_VERSION
ARG DOXYGEN_SHA256
ENV DEBIAN_FRONTEND=noninteractive

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends wget ca-certificates                                               &&  \
      rm -rf /var/lib/apt/lists/*

RUN   DOXYGEN_TAG=Release_$(echo "${DOXYGEN_VERSION}" | tr . _)                                                     &&  \
      cd /tmp                                                                                                       &&  \
      wget -q "https://github.com/doxygen/doxygen/releases/download/${DOXYGEN_TAG}/doxygen-${DOXYGEN_VERSION}.linux.bin.tar.gz" && \
      echo "${DOXYGEN_SHA256}  doxygen-${DOXYGEN_VERSION}.linux.bin.tar.gz" | sha256sum -c -                        &&  \
      tar xzf "doxygen-${DOXYGEN_VERSION}.linux.bin.tar.gz"                                                         &&  \
      mkdir /out && cp "doxygen-${DOXYGEN_VERSION}/bin/doxygen" /out/doxygen

##======================================================================================================================
## THE IMAGE ITSELF
##======================================================================================================================
FROM ghcr.io/jfalcou/compilers:${CROSS_TAG} AS final

ARG EMSDK_VERSION

## LINK THE PACKAGE BACK TO ITS SOURCES SO GHCR GRANTS THIS REPO WRITE ACCESS
LABEL org.opencontainers.image.source="https://github.com/jfalcou/compilers"

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends                                                                        \
      sudo tzdata openssh-server wget libssl-dev libffi-dev less unzip tar build-essential gdb nano lcov "gcovr=7.*"    \
      linux-perf                                                                                                    &&  \
      apt-get install -y --no-install-recommends libmpfrc++-dev libmpfr-dev libgmp-dev                              &&  \
      apt-get install -y --no-install-recommends clang-format lld llvm libboost-dev                                 &&  \
      apt clean && rm -rf /var/lib/apt/lists/*

## MAKE SAFE FOR GIT
RUN    git config --global --add safe.directory /github/workspace

# SETUP PATH
ENV PATH=/opt/wasm/emsdk:/opt/wasm/emsdk/upstream/emscripten:/opt/wasm/emsdk/node/current/bin:/usr/local/bin:$PATH

## EMSCRIPTEN CONFIG
ENV EMSDK=/opt/wasm/emsdk
ENV EMSDK_VERSION=${EMSDK_VERSION}
ENV EM_CONFIG=/opt/wasm/emsdk/.emscripten
ENV EMSDK_NODE=/opt/wasm/emsdk/node/current/bin/node

## ANDROID CONFIG
ENV ANDROID_NDK_ROOT=/opt/android-ndk

COPY --link --from=wasm    /opt/wasm        /opt/wasm
COPY --link --from=android /opt/android-ndk /opt/android-ndk
COPY --link --from=doxygen /out/doxygen     /usr/local/bin/doxygen

## SMOKE TEST
## Fails the build rather than shipping a toolchain that cannot run. It is the only place that sees the assembled
## image, so it stays here. Each tool is run unpiped once: a piped head would swallow its exit status.
RUN   node --version                                                                                                &&  \
      emcc --version > /dev/null                                                                                    &&  \
      emcc --version | head -1                                                                                      &&  \
      gcovr --version | head -1                                                                                     &&  \
      if ! gcovr --version | grep -q "^gcovr 7\."; then echo "FATAL: gcovr must be 7.x"; exit 1; fi                 &&  \
      perf --version                                                                                                &&  \
      printf '#include <vector>\nint main(){ return std::vector<int>{1}.size() - 1; }\n' > /tmp/libcxx.cpp          &&  \
      clang++-22 -std=c++20 -stdlib=libc++ /tmp/libcxx.cpp -o /tmp/libcxx                                            &&  \
      g++-16 -std=c++23 /tmp/libcxx.cpp -o /tmp/libcxx                                                              &&  \
      aarch64-linux-gnu-g++-16 -std=c++23 /tmp/libcxx.cpp -o /tmp/libcxx                                            &&  \
      "$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android21-clang++"                     \
      -std=c++23 /tmp/libcxx.cpp -o /tmp/libcxx                                                                     &&  \
      if ! emcc --version | grep -q " ${EMSDK_VERSION} "; then echo "FATAL: emcc must be ${EMSDK_VERSION}"; exit 1; fi && \
      rm -f /tmp/libcxx.cpp /tmp/libcxx
