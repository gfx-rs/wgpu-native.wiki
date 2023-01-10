Table of Contents:
- [Prerequisites](#prerequisites)
- [Generating Rust glue](#generating-rust-glue)
- [Generating static library](#generating-static-library)
- [Running an example](#running-an-example)

## Prerequisites
Before getting started with wgpu, there are some necessary components that have to be installed and configured.

To build wgpu-native:
- [Rust compiler](https://www.rust-lang.org/)
- [LLVM with CLang](https://rust-lang.github.io/rust-bindgen/requirements.html)
  - On MacOS: No action required.
  - On Linux: E.g. `yum install clang`.
  - On Windows, LLVM can be installed via the binary release or using Chocolatey. Then set the `LIBCLANG_PATH` (default location is `C:\Program Files\LLVM\lib` (or `C:\Program Files (x86)\LLVM\lib` for x86).
- (Windows only) Updated Windows SDK

To build native examples:
- C compiler which matches the Rust target (e.g. [MSVC](https://visualstudio.microsoft.com/vs/features/cplusplus/), [Clang](https://clang.llvm.org/), or [GCC](https://gcc.gnu.org/))
- [GLFW 3](https://www.glfw.org/)
- (Windows only) [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)

To ensure the examples run correctly, it's also useful to ensure drivers for any installed graphics APIs (e.g. Vulkan, DirectX 12, etc.) are up-to-date.

## Clone the repo
You can clone the `wgpu-native` repo as you'd normally do, but you also need to initialize the submodules to populate the `ffi/webgpu-headers` directory:
```bash
git submodule update --init
```

## Update Rust and Cargo
You may need to do this once in a while:
```
rustup update
cargo update
```

## Generating Rust glue

TODO

## Generating static library
Rust code can be compiled separately into a static library.

In the Makefile, the static library commands are prefixed by `lib-`. 

To generate the wgpu static library, use the following command:
```bash
make lib-native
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

### Capture
To generate the Capture example, use the following command:
```bash
make run-example-capture
```
