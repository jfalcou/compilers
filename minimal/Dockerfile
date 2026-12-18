##======================================================================================================================
##  Minimal C++ Development Environment
##
##  The image has g++ 15 and 16, clang++ 22 with libc++ and libomp, OpenBLAS, CMake, Ninja, Make, Valgrind, git, curl
##  and Python 3. The cross, wasm, doc, bleeding and basic images start from it.
##======================================================================================================================
FROM ubuntu:resolute

ENV DEBIAN_FRONTEND=noninteractive

## LINK THE PACKAGE BACK TO ITS SOURCES SO GHCR GRANTS THIS REPO WRITE ACCESS
LABEL org.opencontainers.image.source="https://github.com/jfalcou/compilers"

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends ca-certificates curl git python3 make cmake ninja-build valgrind   &&  \
      apt-get install -y --no-install-recommends g++ g++-16                                                         &&  \
      apt-get install -y --no-install-recommends clang-22 libc++-22-dev libc++abi-22-dev libclang-rt-22-dev         &&  \
      apt-get install -y --no-install-recommends libomp-22-dev libopenblas-dev                                      &&  \
      rm -f /usr/lib/x86_64-linux-gnu/openblas-pthread/*.a                                                          &&  \
      (cd /tmp && apt-get download llvm-22 && dpkg-deb -x llvm-22_*.deb /tmp/llvm-22)                               &&  \
      install -m 755 /tmp/llvm-22/usr/lib/llvm-22/bin/llvm-symbolizer /usr/bin/llvm-symbolizer-22                   &&  \
      rm -rf /tmp/llvm-22 /tmp/llvm-22_*.deb                                                                        &&  \
      apt clean && rm -rf /var/lib/apt/lists/*                                                                      &&  \
      find /usr/libexec/gcc -type f -exec strip --strip-debug {} +                                                  &&  \
      rm -f /usr/bin/*lto-dump*                                                                                     &&  \
      ln -s /usr/bin/clang++-22 /usr/bin/clang++                                                                    &&  \
      ln -s /usr/bin/clang-22   /usr/bin/clang

## SMOKE TEST
RUN   cmake --version                                                                                               &&  \
      ninja --version                                                                                               &&  \
      make --version                                                                                                &&  \
      git --version                                                                                                 &&  \
      python3 --version                                                                                             &&  \
      curl --version                                                                                                &&  \
      printf '#include <vector>\nint main(){ return std::vector<int>{1}.size() - 1; }\n' > /tmp/smoke.cpp           &&  \
      g++        -std=c++23 -g -flto /tmp/smoke.cpp -o /tmp/smoke-g++                                               &&  \
      g++-16     -std=c++23 -g -flto /tmp/smoke.cpp -o /tmp/smoke-g++-16                                            &&  \
      clang++    -std=c++23 -g /tmp/smoke.cpp -o /tmp/smoke-clang++                                                 &&  \
      clang++-22 -std=c++23 -g -stdlib=libc++ /tmp/smoke.cpp -o /tmp/smoke-libc++                                   &&  \
      g++        -std=c++23 -fsanitize=address,undefined /tmp/smoke.cpp -o /tmp/smoke-linked                        &&  \
      g++        -std=c++23 -fsanitize=thread            /tmp/smoke.cpp -o /tmp/smoke-linked                        &&  \
      g++-16     -std=c++23 -fsanitize=address,undefined /tmp/smoke.cpp -o /tmp/smoke-linked                        &&  \
      g++-16     -std=c++23 -fsanitize=thread            /tmp/smoke.cpp -o /tmp/smoke-linked                        &&  \
      clang++    -std=c++23 -fsanitize=thread            /tmp/smoke.cpp -o /tmp/smoke-linked                        &&  \
      clang++    -std=c++23 -fsanitize=memory -stdlib=libc++ /tmp/smoke.cpp -o /tmp/smoke-linked                    &&  \
      clang++    -std=c++23 -g -fsanitize=address,undefined /tmp/smoke.cpp -o /tmp/smoke-asan                       &&  \
      /tmp/smoke-g++-16                                                                                             &&  \
      /tmp/smoke-clang++                                                                                            &&  \
      valgrind --error-exitcode=1 --leak-check=full /tmp/smoke-g++                                                  &&  \
      valgrind --error-exitcode=1 --leak-check=full /tmp/smoke-libc++                                               &&  \
      /tmp/smoke-asan                                                                                               &&  \
      printf '%s\n' '#include <cblas.h>' 'int main(){ float x[2] = {1, 2}; int n = 0;'                                 \
             '#pragma omp parallel reduction(+ : n)' '  n += 1;'                                                       \
             '  return n > 0 && cblas_sdot(2, x, 1, x, 1) == 5 ? 0 : 1; }' > /tmp/blas.cpp                          &&  \
      g++        -fopenmp /tmp/blas.cpp -o /tmp/smoke-blas-g++ -lopenblas                                           &&  \
      clang++    -fopenmp /tmp/blas.cpp -o /tmp/smoke-blas-clang++ -lopenblas                                       &&  \
      /tmp/smoke-blas-g++                                                                                           &&  \
      /tmp/smoke-blas-clang++                                                                                       &&  \
      printf 'int main(){ int* p = new int[2]; int r = p[2]; delete[] p; return r; }\n' > /tmp/overflow.cpp         &&  \
      clang++    -g -fsanitize=address /tmp/overflow.cpp -o /tmp/smoke-overflow                                     &&  \
      { /tmp/smoke-overflow 2> /tmp/overflow.log || true; }                                                         &&  \
      grep -q 'in main /tmp/overflow.cpp' /tmp/overflow.log                                                         &&  \
      rm -f /tmp/smoke.cpp /tmp/smoke-g++ /tmp/smoke-g++-16 /tmp/smoke-clang++ /tmp/smoke-libc++ /tmp/smoke-linked     \
      /tmp/smoke-asan /tmp/overflow.cpp /tmp/smoke-overflow /tmp/overflow.log /tmp/blas.cpp /tmp/smoke-blas-g++        \
      /tmp/smoke-blas-clang++
