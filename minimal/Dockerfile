##======================================================================================================================
##  Minimal C++ Development Environment
##
##  The image has g++ 15 and 16, clang++ 22 with libc++, CMake, Ninja, Make, Valgrind, git, curl and Python 3. The
##  cross, wasm, android, bleeding and basic images start from it.
##======================================================================================================================
FROM ubuntu:resolute

ENV DEBIAN_FRONTEND=noninteractive

## LINK THE PACKAGE BACK TO ITS SOURCES SO GHCR GRANTS THIS REPO WRITE ACCESS
LABEL org.opencontainers.image.source="https://github.com/jfalcou/compilers"

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends ca-certificates curl git python3 make cmake ninja-build valgrind   &&  \
      apt-get install -y --no-install-recommends g++ g++-16                                                         &&  \
      apt-get install -y --no-install-recommends clang-22 libc++-22-dev libc++abi-22-dev libclang-rt-22-dev         &&  \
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
      rm -f /tmp/smoke.cpp /tmp/smoke-g++ /tmp/smoke-g++-16 /tmp/smoke-clang++ /tmp/smoke-libc++ /tmp/smoke-linked     \
      /tmp/smoke-asan
