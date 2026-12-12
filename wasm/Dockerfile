##======================================================================================================================
##  WebAssembly C++ Development Environment
##
##  The minimal image plus the Emscripten SDK, pinned by its tag, with the node it brings.
##======================================================================================================================
ARG BASE_TAG=minimal-v1
ARG EMSDK_VERSION=5.0.5

##======================================================================================================================
## EMSCRIPTEN SDK - built aside, only /opt/wasm reaches the final image
##======================================================================================================================
FROM ubuntu:resolute AS emsdk

ARG EMSDK_VERSION
ENV DEBIAN_FRONTEND=noninteractive

RUN   apt-get update -y                                                                                             &&  \
      apt-get install -y --no-install-recommends git python3 ca-certificates xz-utils                               &&  \
      rm -rf /var/lib/apt/lists/*

## Cloning the tag pins the SDK. Resolving node through a version-free symlink is what keeps ENV EMSDK_NODE valid:
## the SDK picks its own node version, and spelling one out is what broke every wasm job on 2026-08-26.
RUN   mkdir /opt/wasm && cd /opt/wasm                                                                               &&  \
      git clone --depth 1 --branch "${EMSDK_VERSION}" https://github.com/emscripten-core/emsdk.git                  &&  \
      cd emsdk                                                                                                      &&  \
      ./emsdk install "${EMSDK_VERSION}" && ./emsdk activate "${EMSDK_VERSION}"                                     &&  \
      ln -sfn "$(ls -d /opt/wasm/emsdk/node/*_64bit | head -1)" /opt/wasm/emsdk/node/current

##======================================================================================================================
## THE IMAGE ITSELF
##======================================================================================================================
FROM ghcr.io/jfalcou/compilers:${BASE_TAG}

ARG EMSDK_VERSION

## LINK THE PACKAGE BACK TO ITS SOURCES SO GHCR GRANTS THIS REPO WRITE ACCESS
LABEL org.opencontainers.image.source="https://github.com/jfalcou/compilers"

ENV PATH=/opt/wasm/emsdk:/opt/wasm/emsdk/upstream/emscripten:/opt/wasm/emsdk/node/current/bin:$PATH
ENV EMSDK=/opt/wasm/emsdk
ENV EMSDK_VERSION=${EMSDK_VERSION}
ENV EM_CONFIG=/opt/wasm/emsdk/.emscripten
ENV EMSDK_NODE=/opt/wasm/emsdk/node/current/bin/node

COPY --link --from=emsdk /opt/wasm /opt/wasm

## SMOKE TEST
RUN   node --version                                                                                                &&  \
      emcc --version                                                                                                &&  \
      printf '#include <vector>\nint main(){ return std::vector<int>{1}.size() - 1; }\n' > /tmp/smoke.cpp           &&  \
      em++ -std=c++23 /tmp/smoke.cpp -o /tmp/smoke.js                                                               &&  \
      node /tmp/smoke.js                                                                                            &&  \
      rm -f /tmp/smoke.cpp /tmp/smoke.js /tmp/smoke.wasm
