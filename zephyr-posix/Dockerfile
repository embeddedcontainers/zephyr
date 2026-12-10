# syntax=docker/dockerfile:1.7
ARG ZEPHYR_SDK_VERSION=1.0.1
ARG ZEPHYR_SDK_INSTALL_DIR=/opt/toolchains/zephyr-sdk-${ZEPHYR_SDK_VERSION}
ARG BASE_IMAGE="zephyr:base-${ZEPHYR_SDK_VERSION}SDK"

FROM ${BASE_IMAGE}

# OS dependencies and Zephyr SDK posix setup. The SDK is the base image's: its
# ZEPHYR_SDK_INSTALL_DIR (ENV), whatever version BASE_IMAGE was built with; for a base
# built before it declared that, the one SDK under /opt/toolchains.

# set by BuildKit per platform. native_sim's default (native_sim/native) is a 32-bit x86 build,
# which needs multilib; Debian has no multilib on arm64, where native_sim/native/64 builds with
# the host compiler.
ARG TARGETARCH

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
  --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
  sdk="${ZEPHYR_SDK_INSTALL_DIR:-$(ls -d /opt/toolchains/zephyr-sdk-* | head -n 1)}" \
  && if [ "$TARGETARCH" = "amd64" ]; then cc="gcc-multilib"; else cc="gcc libc6-dev"; fi \
  && apt-get -y update \
  && apt-get -y install --no-install-recommends \
  $cc \
  make \
  wget \
  && "$sdk/setup.sh" -c \
  && apt-get remove -y --purge \
  wget \
  && apt-get autoremove -y