# Zephyr Container Images

Develop Zephyr applications using OCI-compatible Docker images.

Currently there are two types of images - a "base" image that contains the core dependencies to build a Zephyr application for a target SDK version and ones for a specific target architecture. Most users will generally interact with the architecture-specific images.

# Getting container images

## Prebuilt Images

The simplest way to start using these container images is with the prebuilt images provided by the project. Images are automatically generated using Github Actions and hosted on the Github Container Registry (GHCR.) GHCR is functionally equivalent to Dockerhub and can be used with standard tools like the Docker CLI.

The project follows an evergreen strategy, meaning only the latest SDK release is maintained. Older SDKs are still hosted but it is recommended to build images locally in order to guarantee the latest packages and security updates are included.

### Using prebuilt images

The full list of prebuilt images can be found [here](https://github.com/embeddedcontainers/zephyr/pkgs/container/zephyr/versions?filters%5Bversion_type%5D=tagged).

For example, the image for the `arm` toolchain can be found [here](https://github.com/embeddedcontainers/zephyr/pkgs/container/zephyr/versions?filters%5Bversion_type%5D=tagged&q=arm-1.0.1SDK).

To install via the Docker CLI:

```
$ docker pull ghcr.io/embeddedcontainers/zephyr:arm-1.0.1SDK
```

Use as base image in Dockerfile:

```
FROM ghcr.io/embeddedcontainers/zephyr:arm-1.0.1SDK
```

### What an image declares

Each image's configuration says which Zephyr SDK it carries, so a tool can check it against a
Zephyr workspace (whose `SDK_VERSION` file names the SDK it needs) without starting a container,
or before pulling the image:

| | Example | Images |
|---|---|---|
| `ZEPHYR_SDK_INSTALL_DIR` (environment) | `/opt/toolchains/zephyr-sdk-1.0.1` | all |
| `org.zephyrproject.sdk.version` (label) | `1.0.1`, as in Zephyr's `SDK_VERSION` | all |
| `org.zephyrproject.sdk.setup-args` (label) | `-t arm-zephyr-eabi`, or `-l` for LLVM | per-toolchain images |

```
$ docker image inspect ghcr.io/embeddedcontainers/zephyr:arm-1.0.1SDK \
    --format '{{ index .Config.Labels "org.zephyrproject.sdk.version" }}'
1.0.1
```

## Build images locally

Building images locally ensures you can trust the source of the image, as well as allow you to modify the container image configuration.

### Building with Docker CLI

_Build the base image_

```
docker build --build-arg ZEPHYR_SDK_VERSION=1.0.1 -f "./zephyr-base/Dockerfile" -t zephyr:base-1.0.1SDK "./zephyr-base"

```

The other images take the SDK from the base image they're built on (`BASE_IMAGE`), so they need no `ZEPHYR_SDK_VERSION` of their own: build the base for the SDK you want, then the others from it.

_To build an image for Arm Cortex-M targets:_


```
docker build --build-arg BASE_IMAGE="zephyr:base-1.0.1SDK" --build-arg ZEPHYR_SDK_TOOLCHAINS="-t arm-zephyr-eabi" -f "./zephyr/Dockerfile" -t zephyr:arm-1.0.1SDK "./zephyr"
```

_To build an image for multiple toolchains:_

```
docker build --build-arg BASE_IMAGE="zephyr:base-1.0.1SDK" --build-arg ZEPHYR_SDK_TOOLCHAINS="-t arm-zephyr-eabi -t x86_64-zephyr-elf" -f "./zephyr/Dockerfile" -t zephyr:arm_x86-1.0.1SDK "./zephyr"
```

_There is a different Dockerfile for Posix targets like `native_sim`. On amd64 it installs multilib for `native_sim`'s default 32-bit build; on arm64 (Apple silicon, Arm Linux hosts) Debian has no multilib, so build for `native_sim/native/64` there. To build:_

```
docker build --build-arg BASE_IMAGE="zephyr:base-1.0.1SDK" -f "./zephyr-posix/Dockerfile" -t zephyr:posix-1.0.1SDK "./zephyr-posix"
```
