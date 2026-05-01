# sdbus-cpp Vendor - Bazel Build

使用 Bazel 9 + Conan + CMake 构建 sdbus-cpp v1.5.0 D-Bus C++ 库。

## 概述

本目录包含使用 EROS Forge 的 `cmake_conan_forge` 规则构建 sdbus-cpp 的完整配置。

**特性**：
- ✅ 从 Gitee 镜像仓库克隆源码（v1.5.0）
- ✅ 使用 Bazel 9 + bzlmod 管理依赖
- ✅ CMake + Conan 集成构建（libsystemd/255.2）
- ✅ 构建动态库 `libsdbus-c++.so`，内部静态链接 `libsystemd.a`
- ✅ 下游模块无需显式链接 `libsystemd`
- ✅ 支持 Linux ARM64/x86_64 平台

## 目录结构

```
sdbus-cpp-vendor/
├── MODULE.bazel              # Bazel 模块定义
├── BUILD.bazel               # cmake_conan_forge 构建规则
├── CMakeLists.txt            # ExternalProject_Add 配置
├── conanfile.txt             # Conan 依赖（libsystemd/255.2）
├── .bazelrc                  # Bazel 配置导入
├── .gitignore                # Git 忽略规则
└── README.md                 # 本文档
```

## 快速开始

### 前置条件

- Bazel 9.0+
- CMake 3.16+
- Conan 2.x
- GCC/G++ 或 Clang

### 构建 sdbus-cpp 库

```bash
cd eros/thirdparty/sdbus-cpp-vendor

# 构建 Release 版本（默认）
bazel build //:sdbus_cpp --config=linux_arm64

# 构建 Debug 版本
bazel build //:sdbus_cpp --config=debug
```

### 构建输出

构建完成后，输出位于：

```
bazel-bin/
├── libsdbus-c++.so           # sdbus-cpp 动态库（含静态链接的 libsystemd）
└── include/                  # 头文件
    └── sdbus-c++/
        └── sdbus-c++.h
```

## 在应用中使用

### 1. 在 MODULE.bazel 中添加依赖

```python
module(
    name = "your_app",
    version = "1.0.0",
)

# 添加 sdbus-cpp vendor 依赖
bazel_dep(name = "sdbus_cpp_vendor")
local_path_override(
    module_name = "sdbus_cpp_vendor",
    path = "../thirdparty/sdbus-cpp-vendor",
)

# 添加 EROS Forge 依赖
bazel_dep(name = "eros_forge")
local_path_override(
    module_name = "eros_forge",
    path = "../forge",
)
```

### 2. 在 BUILD.bazel 中链接库

```python
cc_binary(
    name = "my_app",
    srcs = ["main.cpp"],
    deps = [
        "@sdbus_cpp_vendor//:sdbus_cpp",  # sdbus-cpp 库
    ],
)
```

### 3. 运行时设置

运行时需设置 `LD_LIBRARY_PATH`：

```bash
export LD_LIBRARY_PATH=bazel-bin/_solib_aarch64/_U_A_Asdbus_Ucpp_Uvendor+_S_S_Csdbus_Ucpp___Uexternal_Ssdbus_Ucpp_Uvendor+:$LD_LIBRARY_PATH
./bazel-bin/my_app
```

## 技术细节

### Conan 依赖

`conanfile.txt` 引入 `libsystemd/255.2`：

```ini
[requires]
libsystemd/255.2

[generators]
CMakeDeps
PkgConfigDeps
CMakeToolchain

[tool_requires]
pkgconf/2.2.0
```

Conan 负责构建并缓存 `libsystemd.a` 及其所有传递依赖（libcap、libmount、lz4、zstd 等）。

### CMake 配置

`CMakeLists.txt` 使用 `ExternalProject_Add` 构建 sdbus-cpp：

```cmake
ExternalProject_Add(sdbus-cpp
    GIT_REPOSITORY https://gitee.com/posstar/sdbus-cpp.git
    GIT_TAG v1.5.0
    CMAKE_ARGS
        -DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE}
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
        -DBUILD_SHARED_LIBS=ON
    INSTALL_COMMAND ""
)
```

`-DBUILD_SHARED_LIBS=ON` 使 sdbus-cpp 构建为动态库。CMake 会通过 pkg-config 找到 Conan 提供的静态 `libsystemd.a` 并将其链接到 `libsdbus-c++.so` 中。

### 为什么不需要 `extensions.bzl`

本方案使用 `cmake_conan_forge` 直接构建，无需 `repository_rule`：
- 源码由 `ExternalProject_Add` 下载一次
- 头文件由 CMake 构建脚本复制到 Bazel 输出目录
- `cmake_conan_forge` 返回完整的 `CcInfo`（含 `compilation_context` 和 `linking_context`）

### 跨平台编译

```bash
# ARM64 原生编译
bazel build //:sdbus_cpp --config=linux_arm64

# x86_64 原生编译
bazel build //:sdbus_cpp --config=linux_x86_64

# 从 x86_64 交叉编译到 ARM64
bazel build //:sdbus_cpp --config=linux_x86_64_cross_arm64

# ARM64 交叉编译（使用自定义 glibc）
bazel build //:sdbus_cpp --config=linux_arm64_cross_arm64
```

## 故障排查

### 问题：运行时找不到共享库

**解决**：设置 `LD_LIBRARY_PATH`

```bash
export LD_LIBRARY_PATH=$(bazel info bazel-bin)/_solib_aarch64/_U_A_Asdbus_Ucpp_Uvendor+_S_S_Csdbus_Ucpp___Uexternal_Ssdbus_Ucpp_Uvendor+:$LD_LIBRARY_PATH
```

### 问题：Conan 找不到 profile

**解决**：确认已导入 EROS Forge 配置

```bash
cat .bazelrc
# 应包含：try-import %workspace%/../../forge/bazel/bazelrc
```

### 问题：CMake 配置阶段报错

**解决**：清理并重新构建

```bash
bazel clean
bazel build //:sdbus_cpp --config=linux_arm64
```

## 参考文档

- [sdbus-cpp 官方文档](https://github.com/Kistler-Group/sdbus-cpp)
- [EROS Forge cmake_conan_forge 文档](../../forge/documents/build-sdbus-cpp-with-cmake-conan-forge.md)
- [Bazel 9 文档](https://bazel.build/)

## 许可证

sdbus-cpp 使用 LGPL-2.1 License。详见 [sdbus-cpp LICENSE](https://github.com/Kistler-Group/sdbus-cpp/blob/master/LICENSE)。
