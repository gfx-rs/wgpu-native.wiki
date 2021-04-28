Table of Contents:
- [Prerequisites](#prerequisites)
  - [Setting up the nightly toolchain](#setting-up-the-nightly-toolchain)
- [Generating Rust glue](#generating-rust-glue)
- [Generating static library](#generating-static-library)
- [Running an example](#running-an-example)
  - [Triangle](#triangle)
  - [Compute](#compute)
  - [Remote](#remote)

## Prerequisites
Before getting started with wgpu, there are some necessary components that have to be installed and configured.

To build wgpu-native:
- [Rust compiler](https://www.rust-lang.org/)
- (Windows only) Updated Windows SDK

To build native examples:
- C compiler which matches the Rust target (e.g. [MSVC](https://visualstudio.microsoft.com/vs/features/cplusplus/), [Clang](https://clang.llvm.org/), or [GCC](https://gcc.gnu.org/))
- [GLFW 3](https://www.glfw.org/)
- (Windows only) [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)

To ensure the examples run correctly, it's also useful to ensure drivers for any installed graphics APIs (e.g. Vulkan, DirectX 12, etc.) are up-to-date.

## Generating Rust glue

TODO

## Generating static library
Rust code can be compiled separately into a static library.

In the Makefile, the static library commands are prefixed by `lib-`. 

To generate the wgpu static library, use the following command:
```bash
make lib-native
```

To generate the wgpu remote static library, use the following command:
```bash
make lib-remote
```

The static libraries will be located in the `target` folder in the root of the project.

## Running an example
The examples are located under the [examples](https://github.com/gfx-rs/wgpu/tree/master/examples) directory. We are using a Makefile for running the examples.

In the Makefile, the example commands are prefixed by `example-`.

### Triangle
To generate the Triangle example, use the following command:
```bash
make run-example-triangle
```

### Compute
To generate the Compute example, use the following command:
```bash
make run-example-compute
```