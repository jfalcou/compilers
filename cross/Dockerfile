##======================================================================================================================
##  Cross C++ Development Environment
##
##  The minimal image plus the g++ 16 cross compilers for aarch64, armhf, riscv64, powerpc64 and powerpc64le, their
##  sysroots, QEMU user mode, and the Android NDK, downloaded by its release and checked against its sha256.
##======================================================================================================================
ARG BASE_TAG=minimal-v1
ARG NDK_VERSION=r27d
ARG NDK_SHA256=601246087a682d1944e1e16dd85bc6e49560fe8b6d61255be2829178c8ed15d9

##======================================================================================================================
## ANDROID NDK - unpacked aside, only /opt/android-ndk reaches the final image
##======================================================================================================================
FROM ubuntu:resolute AS ndk

ARG NDK_VERSION
ARG NDK_SHA256
ENV DEBIAN_FRONTEND=noninteractive

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends wget ca-certificates unzip                                         &&  \
      rm -rf /var/lib/apt/lists/*

RUN   cd /tmp                                                                                                       &&  \
      wget -q "https://dl.google.com/android/repository/android-ndk-${NDK_VERSION}-linux.zip"                       &&  \
      echo "${NDK_SHA256}  android-ndk-${NDK_VERSION}-linux.zip" | sha256sum -c -                                   &&  \
      unzip -q "android-ndk-${NDK_VERSION}-linux.zip"                                                               &&  \
      mv "android-ndk-${NDK_VERSION}" /opt/android-ndk

##======================================================================================================================
## THE IMAGE ITSELF
##======================================================================================================================
FROM ghcr.io/jfalcou/compilers:${BASE_TAG}

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends                                                                        \
      g++-16-aarch64-linux-gnu g++-16-arm-linux-gnueabihf                                                               \
      g++-16-riscv64-linux-gnu g++-16-powerpc64-linux-gnu  g++-16-powerpc64le-linux-gnu                             &&  \
      apt-get install -y --no-install-recommends qemu-user qemu-user-binfmt libc6-arm64-cross                       &&  \
      apt clean && rm -rf /var/lib/apt/lists/*                                                                      &&  \
      find /usr/libexec/gcc-cross -type f -exec strip --strip-debug {} +                                            &&  \
      rm -f /usr/bin/*lto-dump*                                                                                     &&  \
      ln -sf /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1     /lib/ld-linux-aarch64.so.1                        &&  \
      ln -sf /usr/arm-linux-gnueabihf/lib/ld-linux-armhf.so.3     /lib/ld-linux-armhf.so.3                          &&  \
      ln -sf /usr/powerpc64le-linux-gnu/lib64/ld64.so.2           /lib64/ld64.so.2                                  &&  \
      ln -sf /usr/powerpc64-linux-gnu/lib64/ld64.so.1             /lib64/ld64.so.1

ENV LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib64:/usr/aarch64-linux-gnu/lib:/usr/arm-linux-gnueabihf/lib:/usr/powerpc64le-linux-gnu/lib/
ENV ANDROID_NDK_ROOT=/opt/android-ndk

COPY --link --from=ndk /opt/android-ndk /opt/android-ndk

## SMOKE TEST
RUN   printf '#include <vector>\nint main(){ return std::vector<int>{1}.size() - 1; }\n' > /tmp/smoke.cpp           &&  \
      aarch64-linux-gnu-g++-16     -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-aarch64                                  &&  \
      arm-linux-gnueabihf-g++-16   -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-arm                                      &&  \
      riscv64-linux-gnu-g++-16     -std=c++23 -static /tmp/smoke.cpp -o /tmp/smoke-riscv64                          &&  \
      powerpc64-linux-gnu-g++-16   -std=c++23 -static /tmp/smoke.cpp -o /tmp/smoke-ppc64                            &&  \
      powerpc64le-linux-gnu-g++-16 -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-ppc64le                                  &&  \
      qemu-aarch64 /tmp/smoke-aarch64                                                                               &&  \
      qemu-arm     /tmp/smoke-arm                                                                                   &&  \
      qemu-riscv64 /tmp/smoke-riscv64                                                                               &&  \
      qemu-ppc64   /tmp/smoke-ppc64                                                                                 &&  \
      qemu-ppc64le /tmp/smoke-ppc64le                                                                               &&  \
      test -f "$ANDROID_NDK_ROOT/build/cmake/android.toolchain.cmake"                                               &&  \
      "$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android21-clang++"                     \
      -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-android                                                               &&  \
      rm -f /tmp/smoke.cpp /tmp/smoke-aarch64 /tmp/smoke-arm /tmp/smoke-riscv64 /tmp/smoke-ppc64 /tmp/smoke-ppc64le    \
      /tmp/smoke-android
