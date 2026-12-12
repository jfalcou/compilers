##======================================================================================================================
##  Cross C++ Development Environment
##
##  The minimal image plus the g++ 16 cross compilers for aarch64, armhf, riscv64, powerpc64 and powerpc64le, their
##  sysroots, and QEMU user mode.
##======================================================================================================================
ARG BASE_TAG=minimal-v1

FROM ghcr.io/jfalcou/compilers:${BASE_TAG}

## LINK THE PACKAGE BACK TO ITS SOURCES SO GHCR GRANTS THIS REPO WRITE ACCESS
LABEL org.opencontainers.image.source="https://github.com/jfalcou/compilers"

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends                                                                        \
      g++-16-aarch64-linux-gnu g++-16-arm-linux-gnueabihf                                                               \
      g++-16-riscv64-linux-gnu g++-16-powerpc64-linux-gnu  g++-16-powerpc64le-linux-gnu                             &&  \
      apt-get install -y --no-install-recommends qemu-user qemu-user-binfmt libc6-arm64-cross                       &&  \
      apt clean && rm -rf /var/lib/apt/lists/*                                                                      &&  \
      find /usr/libexec/gcc-cross -type f -exec strip --strip-debug {} +                                            &&  \
      ln -sf /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1     /lib/ld-linux-aarch64.so.1                        &&  \
      ln -sf /usr/arm-linux-gnueabihf/lib/ld-linux-armhf.so.3     /lib/ld-linux-armhf.so.3                          &&  \
      ln -sf /usr/powerpc64le-linux-gnu/lib64/ld64.so.2           /lib64/ld64.so.2                                  &&  \
      ln -sf /usr/powerpc64-linux-gnu/lib64/ld64.so.1             /lib64/ld64.so.1

ENV LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib64:/usr/aarch64-linux-gnu/lib:/usr/arm-linux-gnueabihf/lib:/usr/powerpc64le-linux-gnu/lib/

## SMOKE TEST
RUN   printf '#include <vector>\nint main(){ return std::vector<int>{1}.size() - 1; }\n' > /tmp/smoke.cpp           &&  \
      aarch64-linux-gnu-g++-16     -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-aarch64                                  &&  \
      arm-linux-gnueabihf-g++-16   -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-arm                                      &&  \
      riscv64-linux-gnu-g++-16     -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-riscv64                                  &&  \
      powerpc64-linux-gnu-g++-16   -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-ppc64                                    &&  \
      powerpc64le-linux-gnu-g++-16 -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-ppc64le                                  &&  \
      qemu-aarch64 -L /usr/aarch64-linux-gnu     /tmp/smoke-aarch64                                                 &&  \
      qemu-arm     -L /usr/arm-linux-gnueabihf   /tmp/smoke-arm                                                     &&  \
      qemu-riscv64 -L /usr/riscv64-linux-gnu     /tmp/smoke-riscv64                                                 &&  \
      qemu-ppc64   -L /usr/powerpc64-linux-gnu   /tmp/smoke-ppc64                                                   &&  \
      qemu-ppc64le -L /usr/powerpc64le-linux-gnu /tmp/smoke-ppc64le                                                 &&  \
      rm -f /tmp/smoke.cpp /tmp/smoke-aarch64 /tmp/smoke-arm /tmp/smoke-riscv64 /tmp/smoke-ppc64 /tmp/smoke-ppc64le
