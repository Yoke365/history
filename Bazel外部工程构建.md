一个“带有嵌套结构”的 CMake 工程通常是指：**父项目包含子项目，子项目下还有模块（Library），模块之间存在依赖关系，且最终分别输出可执行文件、静态库和动态库**。

这种结构常见于中大型嵌入式项目或 C++ 框架开发。下面我为你描述一个典型的**三层嵌套** CMake 工程目录结构，并解析其逻辑。

### 1. 目录结构视图 (Tree View)

假设我们要开发一个物联网网关项目 `IoT_Gateway`，它包含主程序、一个核心通信库（包含 WiFi 和 MQTT 两个子模块）以及单元测试。

```text
IoT_Gateway/                <-- [根项目]
├── CMakeLists.txt          <-- (1) 根构建脚本
├── cmake/                  <-- 自定义 CMake 模块 (如工具链文件)
│   └── Toolchain-ARM.cmake
├── include/                <-- [公共头文件] (对外暴露的接口)
│   └── iot_core/
│       ├── wifi.h
│       └── mqtt.h
├── src/                    <-- [源代码目录] (嵌套的核心)
│   ├── CMakeLists.txt      <-- (2) src 层级脚本
│   ├── main_app/           <-- [最终可执行程序]
│   │   ├── CMakeLists.txt  <-- (3) app 构建脚本
│   │   └── main.c
│   └── drivers/            <-- [库模块] (父级库)
│       ├── CMakeLists.txt  <-- (4) drivers 构建脚本
│       ├── wifi/           <-- [子模块 1]
│       │   ├── CMakeLists.txt
│       │   └── wifi_driver.c
│       └── mqtt/           <-- [子模块 2]
│           ├── CMakeLists.txt
│           └── mqtt_protocol.c
├── tests/                  <-- [单元测试]
│   ├── CMakeLists.txt
│   └── test_wifi.cpp
├── build/                  <-- [构建产物] (自动生成，不在源码中)
│   ├── bin/                <-- 最终可执行文件 (.exe / ELF)
│   └── lib/                <-- 编译出的静态库/动态库 (.a / .so)
└── README.md
RTOS-SDK/
mcu_config/
```

---

### 2. 关键 CMakeLists.txt 解析

这种嵌套结构的核心在于 **`add_subdirectory`** 的层层递进和 **`target_link_libraries`** 的依赖传递。

#### (1) 根目录 `IoT_Gateway/CMakeLists.txt`
负责全局设置（编译器、输出路径）并进入下一级。

```cmake
cmake_minimum_required(VERSION 3.15)
project(IoT_Gateway VERSION 1.0.0 LANGUAGES C CXX)

# 设置全局输出路径 (让所有编译结果都汇总到 build/bin 和 build/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib) # 静态库 .a
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib) # 动态库 .so
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin) # 可执行文件 .exe

# 包含头文件路径
include_directories(include)

# 递归进入子目录
add_subdirectory(src)
add_subdirectory(tests)
```

#### (2) 源码层 `src/CMakeLists.txt`
负责组织所有的业务代码，控制编译顺序（先库后应用）。

```cmake
# 先编译底层驱动库
add_subdirectory(drivers)

# 再编译上层应用
add_subdirectory(main_app)
```

#### (3) 库模块层 `src/drivers/CMakeLists.txt` (嵌套的关键)
这里展示了如何管理“库中库”。通常有两种做法：
1.  **Object Library 模式**：将子模块编译为对象，最后打包成一个大库。
2.  **Interface 模式**：子模块作为独立 Target。

这里演示**合并模式**，将 WiFi 和 MQTT 合并为一个 `iot_drivers` 库：

```cmake
# 进入具体子模块
add_subdirectory(wifi)
add_subdirectory(mqtt)

# 创建一个汇总的库
add_library(iot_drivers STATIC)

# 将子模块的目标链接进来 (如果是 OBJECT 库)
# 或者直接链接源文件
target_link_libraries(iot_drivers 
    PRIVATE 
    driver_wifi  # 对应 src/drivers/wifi/CMakeLists.txt 定义的目标
    driver_mqtt  # 对应 src/drivers/mqtt/CMakeLists.txt 定义的目标
)
```

#### (4) 子模块层 `src/drivers/wifi/CMakeLists.txt`
最底层的叶子节点。

```cmake
# 定义最小单元库
add_library(driver_wifi STATIC wifi_driver.c)

# 指定该库需要的头文件路径
target_include_directories(driver_wifi PUBLIC 
    ${CMAKE_SOURCE_DIR}/include/iot_core
)
```

#### (5) 应用层 `src/main_app/CMakeLists.txt`
最终使用所有嵌套库的地方。

```cmake
add_executable(gateway_app main.c)

# 链接刚才在 drivers 层生成的汇总库
# CMake 会自动处理 transitive dependency (传递性依赖)
target_link_libraries(gateway_app PRIVATE iot_drivers)
```

---

### 3. 这种结构的优缺点

#### 优点
1.  **逻辑清晰（关注点分离）：** 开发者在修 WiFi 驱动时，只需要关注 `src/drivers/wifi`，不需要关心 `main_app`。
2.  **模块化复用：** `iot_drivers` 这个库可以被单独拿出来给别的项目用，或者给 `tests` 目录下的单元测试单独链接。
3.  **构建产物整洁：** 通过在根目录设置 `CMAKE_RUNTIME_OUTPUT_DIRECTORY`，无论目录嵌套多深，编译出来的 `.exe` 都会整齐地放在 `build/bin/` 下，而不是散落在深层目录里。

#### 缺点
1.  **Scope 问题：** 变量（Variables）在 CMake 中有作用域限制。子目录定义的变量，父目录默认看不到（除非用 `PARENT_SCOPE`）。
2.  **维护成本：** 每个目录都有 `CMakeLists.txt`，如果只是加一个文件，需要在对应的目录下修改脚本。

### 4. 实际构建后的效果 (Nested Results)

当你运行 `cmake -B build && cmake --build build` 后，`build` 目录的结构会非常有条理：

```text
build/
├── bin/
│   └── gateway_app     <-- (最终可执行文件，完美提取)
├── lib/
│   ├── libiot_drivers.a <-- (汇总的大库)
│   ├── libdriver_wifi.a <-- (子库，如果有必要保留)
│   └── libdriver_mqtt.a
└── src/                <-- (中间过程文件，.o 等)
    ├── drivers/
    │   ├── wifi/
    │   └── mqtt/
    └── main_app/
```

这种结构是现代 CMake (Modern CMake) 的标准实践，能够很好地支撑复杂的嵌入式或 C++ 工程。



# Bazel 构建

在 Bazel 生态中，这被称为 **"Foreign Build"（外来构建）**。

你可以通过编写自定义规则（Rule），利用 `ctx.actions.run_shell` 在沙盒中调用 CMake，这正是处理非 Bazel 原生项目的标准做法。

你有两种选择来实现这个目标：

### 方案一：使用官方维护的 `rules_foreign_cc`（推荐）

Google 和 Bazel 社区维护了一个名为 `rules_foreign_cc` 的规则集，专门用来做这件事。它已经封装好了 `cmake` 规则，帮你处理了极其痛苦的 **交叉编译工具链注入** 和 **沙盒路径隔离** 问题。

**为什么推荐：** 如果你自己写 `run_shell`，你很难把 Bazel 的 C++ 编译器（如 Clang 或特定的 GCC 版本）传递给 CMake。但 `rules_foreign_cc` 会自动把 Bazel 的 `CC`, `CXX`, `CFLAGS` 传给 CMake。

**怎么做：**

1.  **引入规则库** (在 `MODULE.bazel` 或 `WORKSPACE` 中引入 `rules_foreign_cc`)。
2.  **编写 BUILD 文件** (在你的 Bazel 项目根目录，或者指向 IoT_Gateway 的目录)：

```python
load("@rules_foreign_cc//foreign_cc:defs.bzl", "cmake")

# 1. 把源码定义为一个 filegroup，注意要包含所有相关文件
filegroup(
    name = "iot_gateway_srcs",
    srcs = glob(["IoT_Gateway/**"]), 
)

# 2. 调用 cmake 规则
cmake(
    name = "iot_gateway_lib",
    # 将源码传入沙盒
    lib_source = ":iot_gateway_srcs",
    
    # 定义你期望构建出来的产物（Artifacts）
    out_binaries = ["gateway_app"],
    out_static_libs = ["libiot_drivers.a"],
    
    # 传递给 cmake 的参数
    cache_entries = {
        "CMAKE_BUILD_TYPE": "Release",
        # 如果你的源码不在根目录，可能需要指定源码相对路径
        # "CMAKE_SOURCE_DIR": "$EXT_BUILD_ROOT/IoT_Gateway", 
    },
    
    # 如果是非标准安装路径，这帮你自动处理 install 逻辑
    install = True, 
)
```

---

### 方案二：手写自定义规则（如果你想完全掌控）

如果你不想引入第三方依赖，或者你的 CMake 构建过程非常特殊，你可以按照你的想法，用 `ctx.actions.run_shell` 手撸一个规则。

以下是一个完整的、可运行的示例。

#### 1. 定义规则逻辑 (`cmake_wrapper.bzl`)

创建一个 `.bzl` 文件，定义构建逻辑。

```python
def _cmake_build_impl(ctx):
    # 1. 获取所有源文件 (Inputs)
    # Transitive 做法是为了处理 filegroup 中可能包含的依赖
    sources = ctx.files.srcs
    
    # 2. 定义输出文件 (Outputs)
    # 必须显式告诉 Bazel 这个动作会产生什么文件
    out_bin = ctx.actions.declare_file("bin/gateway_app")
    out_lib = ctx.actions.declare_file("lib/libiot_drivers.a")
    
    # 3. 准备输出目录路径
    # Bazel 的沙盒路径很深，CMAKE_INSTALL_PREFIX 需要设置到 rule 的输出目录
    install_dir = out_bin.dirname.rpartition("/bin")[0]

    # 4. 构建 Shell 命令
    # 核心思路：
    # a. 创建临时 build 目录
    # b. 找到源码根目录 (因为 glob 包含所有文件，取第一个文件的路径向上推导)
    # c. 运行 cmake -> make -> make install
    
    # 找到源码的根目录（这里假设 sources[0] 是 IoT_Gateway 下的一个文件）
    # 实际项目中可能需要更健壮的方式来定位 root
    source_root = sources[0].dirname.split("/")[0] 

    command = """
        set -e  # 遇到错误立即退出
        
        # 创建构建目录
        mkdir -p build_tmp
        cd build_tmp
        
        # 运行 CMake
        # $PWD/.. 指向沙盒根目录
        # CMAKE_INSTALL_PREFIX 指向 Bazel 期望的输出位置
        cmake ../{src_root} \
            -DCMAKE_INSTALL_PREFIX={install_dir} \
            -DCMAKE_BUILD_TYPE=Release \
            -DCONFIG_XX=ON
        
        # 编译
        make -j4
        
        # 安装 (这一步是为了把产物拷贝到 Bazel 声明的 outputs 路径下)
        make install
    """.format(
        src_root = source_root,
        install_dir = install_dir
    )

    # 5. 执行 Shell
    ctx.actions.run_shell(
        inputs = sources,      # 如果不把源码放进 inputs，沙盒里就是空的
        outputs = [out_bin, out_lib],
        command = command,
        mnemonic = "CMakeBuild",
        use_default_shell_env = True, # 允许使用系统环境变量 (如 PATH 找 cmake)
    )

    # 6. 返回结果供其他规则依赖
    return [
        DefaultInfo(
            files = depset([out_bin, out_lib]),
            runfiles = ctx.runfiles(files = [out_bin])
        )
    ]

cmake_project = rule(
    implementation = _cmake_build_impl,
    attrs = {
        "srcs": attr.label_list(allow_files = True),
    },
)
```

#### 2. 在 BUILD 文件中使用

```python
load(":cmake_wrapper.bzl", "cmake_project")

# 假设 IoT_Gateway 就在当前 WORKSPACE 目录下
filegroup(
    name = "all_srcs",
    srcs = glob(["IoT_Gateway/**"]),
)

cmake_project(
    name = "my_iot_gateway",
    srcs = [":all_srcs"],
)
```

### 这种方案的潜在坑点（必须注意）

如果你选择**方案二**（手写规则），你会遇到以下几个经典问题，请提前做好心理准备：

1.  **沙盒路径污染：**
    Bazel 的沙盒是一个临时的深层目录。CMake 生成的 Makefile 里面经常会包含**绝对路径**。如果你在沙盒里编译，然后把中间产物（.o）拿出来复用，绝对路径就会报错。
    *   **解决：** 尽量依靠 `make install` 把最终纯净的二进制文件（bin/lib）拷贝到 Bazel 输出目录，不要保留中间文件。

2.  **工具链不一致 (Hermeticity)：**
    如果你直接用 `cmake` 和 `make`，它调用的是 `/usr/bin/gcc`（宿主机的编译器）。
    *   这意味着：你的同事用 Ubuntu 20.04 编译，CI 服务器用 Ubuntu 22.04 编译，产物可能不一致。
    *   Bazel 的哲学是“封闭性”。标准的 Bazel C++ 规则使用的是内置的工具链。
    *   **解决：** 想要完美解决这个问题，你需要从 `ctx.fragments.cpp` 获取编译器路径，并通过 `CC=/path/to/bazel/compiler` 传给 CMake。这非常繁琐，所以**方案一（rules_foreign_cc）** 才如此重要，因为它帮你做了这件事。

3.  **头文件依赖：**
    如果其他的 Bazel 模块（比如 `cc_library`）需要依赖这个 CMake 项目生成的 `.so` 或头文件，你需要正确设置 `CcInfo` provider。
    *   在 `_cmake_build_impl` 的返回值中，需要构造 `CcInfo`，把 `include` 目录和 `.a` 文件暴露出去，这样其他 Bazel 规则才能 `deps = [":my_iot_gateway"]`。

### 总结建议

*   如果只是**跑通即可**，且不在乎是否使用宿主机的 GCC：**方案二（手写 rule）** 最快，代码如上所示。
*   如果是**正规生产环境**，需要跨平台、缓存优化、工具链统一：**请务必使用 方案一 (`rules_foreign_cc`)**。





这是一个非常好的实际工程问题。

结论是：**为了稳健起见，你需要对 Rule (`.bzl`) 进行微小的修改，同时必须修改 `BUILD` 文件。**

### 为什么要修改 Rule？

在之前的方案中，我们使用了 `source_root = sources[0].dirname` 来猜测 CMake 项目的根目录。
当你只编译 `IoT_Gateway` 时，这没问题。但是，一旦你把 `RTOS-SDK` 和 `mcu_config` 的文件也加入到 `srcs` 中，`sources[0]` 可能会随机变成 `RTOS-SDK` 里的某个文件。

这样会导致脚本试图在 `RTOS-SDK` 目录下运行 `cmake`，从而报错（因为那里没有主 `CMakeLists.txt`）。

我们需要显式地告诉 Rule：**“不管我传了多少依赖文件给你，主 CMakeLists.txt 就在 `IoT_Gateway/CMakeLists.txt` 这里，请以它为锚点。”**

---

### 步骤一：修改 `cmake_wrapper.bzl` (增强版)

我们需要增加一个属性 `project_manifest`（或者叫 `cmakelists`），专门用来定位主入口。

```python
def _cmake_build_impl(ctx):
    # 1. 获取所有源文件 (包含项目源码、SDK、配置)
    all_inputs = ctx.files.srcs + [ctx.file.cmakelists]
    
    # 2. 定义输出
    out_bin = ctx.actions.declare_file("bin/gateway_app")
    out_lib = ctx.actions.declare_file("lib/libiot_drivers.a")
    
    # 3. 路径计算
    # 获取 Bazel 沙盒中的输出根目录，用于 CMAKE_INSTALL_PREFIX
    # out_bin.dirname 是 .../bin，我们需要上一级 .../
    install_dir = out_bin.dirname.rpartition("/bin")[0]

    # 【关键修改】: 直接从传入的 cmakelists 属性获取项目根目录路径
    # ctx.file.cmakelists.dirname 会返回类似 "IoT_Gateway" 的路径
    project_root = ctx.file.cmakelists.dirname

    # 4. 构建脚本
    command = """
        set -e
        
        # 创建临时构建目录
        mkdir -p build_tmp
        cd build_tmp
        
        # 运行 CMake
        # $PWD/.. 代表沙盒根目录。
        # project_root 是 "IoT_Gateway"，所以路径是 ../IoT_Gateway
        # 这样无论 SDK 在哪里，我们始终是从正确的位置启动 CMake
        cmake "../{root_dir}" \
            -DCMAKE_INSTALL_PREFIX="{install_dir}" \
            -DCMAKE_BUILD_TYPE=Release \
            -DCONFIG_XX=ON \
            -v  # 开启 verbose 方便调试路径问题
        
        make -j4
        make install
    """.format(
        root_dir = project_root,
        install_dir = install_dir
    )

    # 5. 执行
    ctx.actions.run_shell(
        inputs = all_inputs,  # 所有的 SDK 和 Config 文件都会被挂载到沙盒里
        outputs = [out_bin, out_lib],
        command = command,
        mnemonic = "CMakeBuild",
        use_default_shell_env = True,
    )

    return [
        DefaultInfo(
            files = depset([out_bin, out_lib]),
        )
    ]

cmake_project = rule(
    implementation = _cmake_build_impl,
    attrs = {
        # 所有的源码依赖（包括 SDK）
        "srcs": attr.label_list(allow_files = True),
        # 【新增】: 强制指定主 CMakeLists.txt 的位置
        "cmakelists": attr.label(allow_single_file = True, mandatory = True),
    },
)
```

---

### 步骤二：修改 `BUILD` 文件

现在我们需要把 `RTOS-SDK` 和 `mcu_config` 包含进来，并正确调用新规则。

假设你的 `WORKSPACE` 文件就在这三个目录的上一级（根目录）。

```python
load(":cmake_wrapper.bzl", "cmake_project")

# 1. 定义 SDK 文件组
filegroup(
    name = "rtos_sdk_srcs",
    srcs = glob(["RTOS-SDK/**"]), 
)

# 2. 定义 Config 文件组
filegroup(
    name = "mcu_config_srcs",
    srcs = glob(["mcu_config/**"]),
)

# 3. 定义主项目源码
filegroup(
    name = "iot_gateway_srcs",
    srcs = glob(["IoT_Gateway/**"]),
)

# 4. 调用规则
cmake_project(
    name = "my_iot_gateway",
    # 把所有需要的“原料”都倒进去
    srcs = [
        ":iot_gateway_srcs",
        ":rtos_sdk_srcs",
        ":mcu_config_srcs",
    ],
    # 【关键】: 显式指定谁是入口
    cmakelists = "IoT_Gateway/CMakeLists.txt",
)
```

---

### 步骤三：验证路径关系（非常重要）

Bazel 沙盒会保持目录结构的一致性。当脚本运行 `mkdir build_tmp && cd build_tmp` 后，沙盒内的结构如下：

```text
/sandbox_root/
  ├── build_tmp/      <-- 当前目录 (PWD)
  ├── IoT_Gateway/
  ├── RTOS-SDK/
  └── mcu_config/
```

**CMake 的相对路径检查：**

如果你的 `IoT_Gateway/CMakeLists.txt` 里面是这样引用 SDK 的：

```cmake
# 这里的 CMAKE_SOURCE_DIR 是 IoT_Gateway
# 所以 ../RTOS-SDK 指向同级目录
include_directories(${CMAKE_SOURCE_DIR}/../RTOS-SDK/include)
```

或者：

```cmake
set(RTOS_PATH "${CMAKE_SOURCE_DIR}/../RTOS-SDK")
```

**这个方案是可以完美工作的。** 因为在沙盒里，`IoT_Gateway` 和 `RTOS-SDK` 确实是平级的。

---

### 潜在坑点补充：如果 CMake 依赖环境变量？

很多嵌入式 SDK 不使用相对路径，而是依赖环境变量（例如 `SDK_ROOT`）。如果 `IoT_Gateway/CMakeLists.txt` 写的是：

```cmake
# 依赖环境变量
file(GLOB_RECURSE SDK_SRCS "$ENV{RTOS_SDK_ROOT}/src/*.c")
```

那么你必须在 Rule 的 `run_shell` 命令中，手动设置这个环境变量，利用 `$PWD` 获取沙盒的绝对路径：

```python
# 在 _cmake_build_impl 的 command 字符串中添加：
    command = """
        # ... mkdir 之前 ...
        
        # 动态获取沙盒内的绝对路径
        export RTOS_SDK_ROOT="$PWD/RTOS-SDK"
        export MCU_CONFIG_PATH="$PWD/mcu_config"
        
        mkdir -p build_tmp
        # ... 后续逻辑不变 ...
    """
```

### 总结
1.  **修改 Rule**：增加 `cmakelists` 属性，确保无论传入多少杂乱的依赖文件，CMake 都能在正确的目录下启动。
2.  **修改 BUILD**：使用 `glob` 将同级的 `RTOS-SDK` 和 `mcu_config` 一并传入 `srcs`，确保它们被挂载到沙盒中。
3.  **无需修改 CMake**：只要原有的 CMake 使用的是相对路径（`../RTOS-SDK`），此方案即可直接跑通。