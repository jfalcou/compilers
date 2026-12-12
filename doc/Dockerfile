##======================================================================================================================
##  Documentation C++ Development Environment
##
##  The minimal image plus Doxygen, pinned by version, and gcovr, for the coverage report a documentation site shows.
##======================================================================================================================
ARG BASE_TAG=minimal-v1
ARG DOXYGEN_VERSION=1.16.1
ARG DOXYGEN_SHA256=a56f885d37e3aae08a99f638d17bbb381224c03a878d9e2dda4f9fa4baf1d8bd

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
FROM ghcr.io/jfalcou/compilers:${BASE_TAG}

ARG DOXYGEN_VERSION

## gcovr 8 counts a header once per translation unit, so the major version is pinned
RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends "gcovr=7.*"                                                        &&  \
      apt clean && rm -rf /var/lib/apt/lists/*

COPY --link --from=doxygen /out/doxygen /usr/local/bin/doxygen

## SMOKE TEST
RUN   doxygen --version                                                                                             &&  \
      doxygen --version | grep -q "^${DOXYGEN_VERSION} "                                                            &&  \
      gcovr --version > /dev/null                                                                                   &&  \
      gcovr --version | head -1 | grep -q " 7\."                                                                    &&  \
      mkdir /tmp/smoke && cd /tmp/smoke                                                                             &&  \
      printf '//! Returns zero.\nint zero();\n' > zero.hpp                                                          &&  \
      printf '#include "zero.hpp"\nint zero(){ return 0; }\nint main(){ return zero(); }\n' > zero.cpp              &&  \
      doxygen -g Doxyfile > /dev/null                                                                               &&  \
      doxygen Doxyfile > /dev/null                                                                                  &&  \
      test -f html/index.html                                                                                       &&  \
      g++ --coverage zero.cpp -o zero                                                                               &&  \
      ./zero                                                                                                        &&  \
      gcovr --root . --json-summary summary.json                                                                    &&  \
      grep -q '"line_percent": 100' summary.json                                                                    &&  \
      cd / && rm -rf /tmp/smoke
