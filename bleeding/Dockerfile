##======================================================================================================================
##  Bleeding Edge C++ Development Environment
##
##  The minimal image plus the trunk of Clang, from the nightly packages of apt.llvm.org, with its libc++ in place of
##  libc++ 22, and the trunk of GCC, from the nightly archive of Compiler Explorer. GCC_TRUNK_DATE names the archive,
##  as YYYYMMDD, and the one of the day before the build without it.
##======================================================================================================================
ARG BASE_TAG=minimal-v1

FROM ghcr.io/jfalcou/compilers:${BASE_TAG}

ARG GCC_TRUNK_DATE=

## LINK THE PACKAGE BACK TO ITS SOURCES SO GHCR GRANTS THIS REPO WRITE ACCESS
LABEL org.opencontainers.image.source="https://github.com/jfalcou/compilers"

RUN   curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key -o /etc/apt/keyrings/apt.llvm.org.asc                    &&  \
      echo "deb [signed-by=/etc/apt/keyrings/apt.llvm.org.asc] https://apt.llvm.org/resolute/ llvm-toolchain-resolute main" \
      > /etc/apt/sources.list.d/apt.llvm.org.list                                                                   &&  \
      apt-get update -y                                                                                             &&  \
      trunk="$(apt-cache pkgnames clang- | grep -E '^clang-[0-9]+$' | cut -d- -f2 | sort -n | tail -1)"             &&  \
      apt-get purge -y libc++-22-dev libc++abi-22-dev                                                               &&  \
      apt-get install -y --no-install-recommends xz-utils "clang-${trunk}" "libc++-${trunk}-dev"                        \
      "libc++abi-${trunk}-dev" "libclang-rt-${trunk}-dev"                                                           &&  \
      apt clean && rm -rf /var/lib/apt/lists/*                                                                      &&  \
      ln -s "/usr/bin/clang++-${trunk}" /usr/local/bin/clang++-trunk                                                &&  \
      ln -s "/usr/bin/clang-${trunk}"   /usr/local/bin/clang-trunk

RUN   day="${GCC_TRUNK_DATE:-$(date -u -d yesterday +%Y%m%d)}"                                                      &&  \
      curl -fsSL "https://compiler-explorer.s3.amazonaws.com/opt/gcc-trunk-${day}.tar.xz" -o /tmp/gcc-trunk.tar.xz  &&  \
      tar -xJf /tmp/gcc-trunk.tar.xz -C /opt                                                                        &&  \
      rm /tmp/gcc-trunk.tar.xz                                                                                      &&  \
      mv "/opt/gcc-trunk-${day}" /opt/gcc-trunk                                                                     &&  \
      printf '#!/bin/sh\nexec /opt/gcc-trunk/bin/g++ -Wl,-rpath,/opt/gcc-trunk/lib64 "$@"\n' > /usr/local/bin/g++-trunk && \
      printf '#!/bin/sh\nexec /opt/gcc-trunk/bin/gcc -Wl,-rpath,/opt/gcc-trunk/lib64 "$@"\n' > /usr/local/bin/gcc-trunk && \
      chmod +x /usr/local/bin/g++-trunk /usr/local/bin/gcc-trunk

## SMOKE TEST
RUN   clang++-trunk --version                                                                                       &&  \
      g++-trunk --version                                                                                           &&  \
      printf '#include <vector>\nint main(){ return std::vector<int>{1}.size() - 1; }\n' > /tmp/smoke.cpp           &&  \
      clang++-trunk -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-clang++                                                 &&  \
      clang++-trunk -std=c++23 -stdlib=libc++ /tmp/smoke.cpp -o /tmp/smoke-libc++                                   &&  \
      g++-trunk     -std=c++23 /tmp/smoke.cpp -o /tmp/smoke-g++                                                     &&  \
      /tmp/smoke-clang++                                                                                            &&  \
      /tmp/smoke-libc++                                                                                             &&  \
      /tmp/smoke-g++                                                                                                &&  \
      rm -f /tmp/smoke.cpp /tmp/smoke-clang++ /tmp/smoke-libc++ /tmp/smoke-g++
