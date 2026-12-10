# syntax=docker/dockerfile:1.7
ARG ZEPHYR_SDK_VERSION=1.0.1
ARG ZEPHYR_SDK_INSTALL_DIR=/opt/toolchains/zephyr-sdk-${ZEPHYR_SDK_VERSION}
ARG ZEPHYR_SDK_TOOLCHAINS="-t arm-zephyr-eabi"
ARG BASE_IMAGE="zephyr:base-${ZEPHYR_SDK_VERSION}SDK"

FROM ${BASE_IMAGE}

# Target architecture SDK. The SDK is the base image's: its ZEPHYR_SDK_INSTALL_DIR (ENV),
# whatever version BASE_IMAGE was built with; for a base built before it declared that, the
# one SDK under /opt/toolchains.

ARG ZEPHYR_SDK_TOOLCHAINS="-t arm-zephyr-eabi"

# What setup.sh installed, as given to it: "-t <toolchain>" for GNU toolchains, "-l" for LLVM
LABEL org.zephyrproject.sdk.setup-args="${ZEPHYR_SDK_TOOLCHAINS}"

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
  --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
  sdk="${ZEPHYR_SDK_INSTALL_DIR:-$(ls -d /opt/toolchains/zephyr-sdk-* | head -n 1)}" \
  && apt-get -y update \
  && apt-get -y install --no-install-recommends \
  xz-utils \
  wget \
  && "$sdk/setup.sh" -c ${ZEPHYR_SDK_TOOLCHAINS} \
  && apt-get remove -y --purge \
  wget \
  xz-utils \
  && apt-get autoremove -y
