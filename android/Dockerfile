##======================================================================================================================
##  Android C++ Development Environment
##
##  The minimal image plus the Android NDK, downloaded by its release and checked against its sha256.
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

## LINK THE PACKAGE BACK TO ITS SOURCES SO GHCR GRANTS THIS REPO WRITE ACCESS
LABEL org.opencontainers.image.source="https://github.com/jfalcou/compilers"

ENV ANDROID_NDK_ROOT=/opt/android-ndk

COPY --link --from=ndk /opt/android-ndk /opt/android-ndk

## SMOKE TEST
RUN   test -f "$ANDROID_NDK_ROOT/build/cmake/android.toolchain.cmake"                                               &&  \
      printf '#include <vector>\nint main(){ return std::vector<int>{1}.size() - 1; }\n' > /tmp/smoke.cpp           &&  \
      "$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android21-clang++"                     \
      -std=c++23 /tmp/smoke.cpp -o /tmp/smoke                                                                       &&  \
      rm -f /tmp/smoke.cpp /tmp/smoke
