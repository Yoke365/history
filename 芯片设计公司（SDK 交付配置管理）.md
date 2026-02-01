### 芯片设计公司（SDK 交付配置管理）

​	在芯片设计公司（如联发科 MTK、高通、瑞昱、展锐）的 SDK 交付体系中，**Perl** 或 **Python** 脚本系统是核心的“构建工厂”。

​	这种方案的核心目标不仅仅是编译代码，而是**“资产重组”**。它需要从一个庞大的内部全量代码库（Code Pool）中，根据客户的商业授权（License）和硬件配置，抓取对应的文件，拼凑成一个可以交付给客户的 SDK 包。

以下是这种自研方案的详细解构：

---

### 一、 定义的格式内容 (The Input)

这类配置通常不使用 Kconfig，因为 Kconfig 难以描述复杂的**文件级权限控制**（比如：A客户买的是源码，B客户买的是二进制库）。

最常见的格式有两种：
1.  **Excel 表格 (.xls/.csv):** 传统 IC 大厂（尤其是台系）的最爱。因为硬件 PM 和销售可以直接修改 Excel 来定义产品规格。
2.  **Make 语法或 YAML 及其变体:** 现代方案，更适合版本控制。

#### 核心配置项通常包含以下四大类：

#### 1. 基础项目信息 (Project Identity)
定义芯片型号、客户 ID、项目名称。
```makefile
# ProjectConfig.mk (或 Excel 第一页)
PROJECT_NAME = Smart_Speaker_V1
CHIP_ID = MT8516
CUSTOMER_ID = CUST_XIAOMI
PLATFORM_VER = ANDROID_11
```

#### 2. 模块策略配置 (Module Delivery Policy) —— **这是最关键的部分**
定义每个功能模块（IP）是以**源码（Source）**形式交付，还是以**库（Library/Object）**形式交付。
*   **Source:** 客户可以看到 `.c` 文件，可以修改。
*   **Partial:** 部分开源，核心算法闭源。
*   **Binary/Lib:** 只有 `.a` 或 `.so`，代码完全保密。

```yaml
# module_config.yaml
modules:
  wifi_driver:
    status: enable
    delivery: binary        # 核心商业机密，只给库
    version: "v2.0"
  
  audio_codec:
    status: enable
    delivery: source        # 需要客户自己调音效，给源码
  
  bluetooth_stack:
    status: disable         # 这个项目不需要蓝牙，不打包
```

#### 3. 硬件/存储布局 (Memory & Scatter Layout)
定义 RAM 和 ROM 的物理地址划分。脚本需要读取这些值来生成 Linker Script（链接脚本）。
```ini
[Memory_Map]
DRAM_BASE = 0x40000000
DRAM_SIZE = 256M
FLASH_TYPE = NAND
SYS_STACK_SIZE = 4K
```

#### 4. 硬件引脚复用 (Pinmux & GPIO)
```python
# pin_config.py
gpio_list = [
    {"pin": 12, "func": "UART_TX", "pull": "UP"},
    {"pin": 13, "func": "UART_RX", "pull": "UP"},
    {"pin": 45, "func": "GPIO_OUT", "init": "HIGH"} # 控制 LED
]
```

---

### 二、 解析方式与脚本逻辑 (The Logic)

这个脚本系统（通常被称为 Build System Wrapper）通常包含以下几个步骤。我们以 **Python** 为例进行伪代码描述。

#### 第一阶段：全量代码池扫描 (The Pool)
公司的内部仓库是一个巨大的“池子”，里面存放着所有 IP 的所有版本，以及源码和预编译好的库。

```text
/Code_Pool
  /WiFi_Module
     /src (源码)
     /lib (预编译库)
     /inc (头文件)
  /Audio_Module
     ...
```

#### 第二阶段：读取配置与依赖检查
脚本读取 Excel 或 YAML，构建内存中的配置树，并进行合法性检查。

```python
# build.py (简化逻辑)
import yaml

config = yaml.safe_load(open("project_profile.yaml"))

# 逻辑检查：如果选了 5G 模组，内存必须大于 128M
if config['modules']['5g_modem'] == 'enable' and config['memory']['size'] < 128:
    raise Exception("Error: 5G modem requires at least 128MB RAM")
```

#### 第三阶段：资产拷贝与“净化” (The Sanitization) —— **核心步骤**
这是 Kconfig 做不到的。脚本会根据 `delivery` 策略，决定把什么文件拷贝到最终的输出目录（Output SDK）。

*   **场景 A（源码交付）：** 脚本将 `/Code_Pool/WiFi/src/*.c` 复制到 `SDK/driver/wifi/`。
*   **场景 B（库交付）：** 脚本忽略 `.c` 文件，只将 `/Code_Pool/WiFi/lib/wifi.a` 和 `.h` 头文件复制到 `SDK/driver/wifi/`。

这个过程被称为 **"Releasing"** 或 **"Code Stripping"**。

```python
def generate_sdk_files(module_name, delivery_type):
    src_path = f"Code_Pool/{module_name}"
    dest_path = f"Output_SDK/{module_name}"
    
    copy_headers(src_path, dest_path) # 头文件总是要拷的
    
    if delivery_type == "source":
        copy_source_code(src_path, dest_path) # 拷贝 .c
    elif delivery_type == "binary":
        copy_libs(src_path, dest_path)        # 只拷贝 .a / .lib
        # 甚至可能在这里调用混淆工具对符号表进行处理
```

#### 第四阶段：自动生成构建文件
脚本不仅搬运文件，还会**凭空生成**代码和构建脚本。

1.  **生成 `features.mk` / `CMakeLists.txt`:**
    脚本知道哪些模块被选中了，于是生成一个文件列表，告诉编译器要去编译哪些目录。
2.  **生成 `sys_config.h`:**
    将 Excel 里的参数转为 C 宏。
3.  **生成 Linker Script (`.ld` / `.sct`):**
    这是最硬核的部分。脚本根据内存配置，自动计算各个段（Section）的起始地址，生成链接脚本。

```perl
# gen_linker.pl (Perl 示例)
my $base = $config{DRAM_BASE};
my $size = $config{DRAM_SIZE};

open(my $fh, '>', 'scatter.ld');
print $fh "MEMORY { RAM (rwx) : ORIGIN = $base, LENGTH = $size }\n";
# 自动计算堆栈位置...
```

---

### 三、 为什么 Kconfig 无法替代这种方案？

1.  **资产物理隔离 (Physical Separation)：**
    Kconfig 只是在编译时决定“不编译这个文件”，但那个 `.c` 文件依然躺在你的硬盘里。
    对于芯片公司，**如果不买源码 License，客户的 SDK 目录里根本就不应该出现那个 `.c` 文件**。这必须由外部脚本在打包阶段完成“物理剔除”。
2.  **动态生成 Linker Script：**
    不同的芯片封装（Package）可能有不同的内存大小。Kconfig 无法根据变量动态生成复杂的 `.ld` 链接脚本文件，而 Python/Perl 可以轻松完成字符串模版替换。
3.  **多构建系统兼容：**
    芯片原厂的 SDK 往往需要同时支持 Linux (Makefile), RTOS (Keil/IAR 项目文件), Android (Android.bp)。
    自研脚本读取一份 YAML 配置，可以**同时生成** Keil 的 `.uvprojx` 工程文件和 GCC 的 `Makefile`，保证不同开发环境下的配置一致性。

### 总结

这种方案实际上是**“元构建系统”（Meta-Build System）**。
*   **Perl/Python** 充当了“大管家”：它管理法律合规（源码/闭源）、硬件适配（内存/引脚）和文件系统结构。
*   **Output**：它最终吐出的结果，通常是一个干净的、裁剪过的文件夹，里面包含标准的 Makefile 或 CMakeLists.txt，客户拿到后，就像拿到一个普通的 C 项目一样直接编译即可。