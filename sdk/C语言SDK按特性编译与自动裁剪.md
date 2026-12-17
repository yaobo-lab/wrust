**用户**

C 语言,没有像RUST 这样,支持 按特性 编译的时候,自动栽剪掉吗 ? 例如,rust 支持在crate 引用 的时候,就开启,关闭某些特性,从而编译的时候,就不会这些

**AI**

有的。**C 语言也能实现类似 Rust Cargo Features 的按特性编译裁剪机制**，只是 C 语言本身没有像 Cargo 这样统一的包管理和构建系统，需要通过 CMake、预处理宏或者其他构建工具实现。

其实我们之前讨论的方案 B，本质上就是实现一套类似 Rust Cargo Features 的机制。

不过，如果你希望更加接近 Rust 的使用体验，我建议对方案 B 再进行一些调整。

# 一、Rust 是如何实现的

例如，Rust 的 SDK 在 `Cargo.toml` 中定义：

```toml
[package]
name = "link_client_cmd_sdk"
version = "1.0.0"

[features]
default = ["all"]

all = [
    "fan",
    "air_condit",
    "light_rgb",
    "light_rgbw",
    "music_host",
]

fan = []
air_condit = []
light_rgb = []
light_rgbw = []
music_host = []
```

在 `lib.rs` 中：

```rust
pub mod command;

#[cfg(feature = "fan")]
pub mod fan;

#[cfg(feature = "air_condit")]
pub mod air_condit;

#[cfg(feature = "light_rgb")]
pub mod light_rgb;
```

用户引用的时候：

```toml
[dependencies]
link_client_cmd_sdk = {
    path = "../link_client_cmd_sdk",
    default-features = false,
    features = ["fan", "air_condit"]
}
```

最终编译：

```text
link_client_cmd_sdk
|
|-- command
|-- fan
+-- air_condit
```

其他设备模块不会参与编译。

这里实际上有两个机制：

- **Cargo Features**：负责管理用户选择的特性及特性依赖。
- **Rust `#[cfg]`**：负责控制哪些代码参与编译。

C 语言也可以实现这两层能力。

---

# 二、C 语言有哪些类似的实现方式

| 实现方式                 | 能否裁剪源码 | 能否由引用方配置 | 类似 Rust 的机制  |
| ------------------------ | ------------ | ---------------- | ----------------- |
| C 预处理宏 `#if`         | 可以         | 可以             | `#[cfg(feature)]` |
| CMake `option()`         | 可以配合实现 | 可以             | 独立 Features     |
| CMake `target_sources()` | 可以         | 可以             | 模块选择          |
| CMake 设备列表           | 可以         | 可以             | `features = []`   |
| CMake 自定义函数         | 可以         | 可以             | Cargo 依赖配置    |
| Kconfig                  | 可以         | 可以             | 特性及依赖管理    |
| Conan Options            | 可以配合实现 | 可以             | 包管理器特性配置  |
| vcpkg Features           | 可以配合实现 | 可以             | Cargo Features    |
| 链接器自动裁剪           | 部分可以     | 间接控制         | 未使用代码消除    |

对于你当前的 SDK，我最推荐使用 **CMake Features + 模块级源码裁剪**，不需要额外引入包管理器。

---

# 三、方案一：使用 C 语言原生条件编译

这是 C 语言最传统的方式。

## 1. 定义特性宏

```c
#define LINK_CMD_FEATURE_FAN         1
#define LINK_CMD_FEATURE_AIR_CONDIT  1
#define LINK_CMD_FEATURE_LIGHT_RGB   0
```

## 2. 控制设备实现

`fan.c`：

```c
#include "link_cmd_config.h"

#if LINK_CMD_FEATURE_FAN

#include "fan.h"
#include "command_priv.h"
#include "device_spk.h"

device_cmd_create_result_t device_cmd_fan_power(
    const struct DEVICE* device,
    bool enabled,
    device_cmd_t* command)
{
    if (device == NULL || command == NULL) {
        return DEVICE_CMD_RESULT_INVALID_ARGUMENT;
    }

    return device_command_build_string(
        command, "on_off", enabled ? "on" : "off");
}

#endif
```

`light_rgb.c`：

```c
#include "link_cmd_config.h"

#if LINK_CMD_FEATURE_LIGHT_RGB

/* RGB 灯设备实现 */

#endif
```

当宏为 `0` 时，对应代码不会进入预处理后的编译单元。

相当于 Rust 的：

```rust
#[cfg(feature = "fan")]
pub mod fan;
```

但是这种方式存在一些问题：

- 每个设备 `.c` 都要增加条件编译宏。
- 每个设备 `.h` 也需要考虑条件编译。
- 禁用的 `.c` 仍可能被提交给编译器进行预处理。
- 容易让业务代码充斥大量条件编译。
- 需要维护设备宏定义。

对于当前已经按设备拆分 `.c/.h` 的 SDK，我不建议仅采用这种方式。

---

# 四、方案二：直接使用 CMake 的特性开关

CMake 本身提供 `option()`。

例如：

```cmake
option(LINK_CMD_FEATURE_FAN
    "启用标准风扇" ON)

option(LINK_CMD_FEATURE_AIR_CONDIT
    "启用空调" ON)

option(LINK_CMD_FEATURE_LIGHT_RGB
    "启用 RGB 灯" ON)
```

再通过 CMake 控制源文件：

```cmake
add_library(link_client_cmd_sdk STATIC
    src/command.c
    src/command_priv.c
    src/parameters.c
)

if(LINK_CMD_FEATURE_FAN)
    target_sources(link_client_cmd_sdk PRIVATE
        src/fan.c
    )
endif()

if(LINK_CMD_FEATURE_AIR_CONDIT)
    target_sources(link_client_cmd_sdk PRIVATE
        src/air_condit.c
        src/air_condit_xlan.c
    )
endif()

if(LINK_CMD_FEATURE_LIGHT_RGB)
    target_sources(link_client_cmd_sdk PRIVATE
        src/light_rgb.c
    )
endif()
```

用户引用：

```cmake
set(LINK_CMD_FEATURE_FAN ON)
set(LINK_CMD_FEATURE_AIR_CONDIT ON)
set(LINK_CMD_FEATURE_LIGHT_RGB OFF)

add_subdirectory(modules/link_client_cmd_sdk)
```

这种方式确实能够做到按特性裁剪，而且不需要修改设备 `.c` 文件。

但是你的 SDK 目前已经有 27 个设备模块，将来可能扩展到 100 个以上。

如果用户只需要两个设备，还需要手动关闭大量默认开启的设备，就不够方便。

所以我更推荐下面这种方式。

---

# 五、方案三：仿照 Rust Cargo Features 设计（最推荐）

我们完全可以让 CMake 实现接近 Rust Cargo Features 的使用体验。

甚至可以将原来方案 B 的 `LINK_CMD_DEVICES` 扩展成 `LINK_CMD_FEATURES`。

## 5.1 用户引用 SDK

### Rust 方式

```toml
[dependencies.link_client_cmd_sdk]
path = "../link_client_cmd_sdk"
default-features = false
features = ["fan", "air_condit"]
```

### CMake 方式

```cmake
set(LINK_CMD_DEFAULT_FEATURES OFF)

set(LINK_CMD_FEATURES
    fan
    air_condit
)

add_subdirectory(modules/link_client_cmd_sdk)
```

是不是基本一样？

对应关系：

| Rust Cargo                   | CMake SDK                       |
| ---------------------------- | ------------------------------- |
| `default-features = false`   | `LINK_CMD_DEFAULT_FEATURES OFF` |
| `features = ["fan"]`         | `LINK_CMD_FEATURES fan`         |
| `[features]`                 | `features.cmake`                |
| `#[cfg(feature = "fan")]`    | `target_sources()` 或 `#if`     |
| `cargo build --features fan` | `cmake -DLINK_CMD_FEATURES=fan` |
| 默认特性                     | `LINK_CMD_DEFAULT_FEATURES ON`  |

以上 CMake 变量都是我们可以为 SDK 设计的接口，并不是 CMake 原生预定义变量。

---

## 5.2 SDK 内部定义特性

新增：

```text
cmake/features.cmake
```

参考 Rust 的 `[features]` 设计：

```cmake
# ============================================================
# 基础特性
# ============================================================

link_cmd_feature(fan
    SOURCES
        fan.c
    HEADERS
        fan.h
    TESTS
        test_fan.c
)

link_cmd_feature(air_condit
    SOURCES
        air_condit.c
        air_condit_xlan.c
    HEADERS
        air_condit.h
    TESTS
        test_air_conditioner.c
)

link_cmd_feature(light_rgb
    SOURCES
        light_rgb.c
    HEADERS
        light_rgb.h
    TESTS
        test_light_rgb.c
)

link_cmd_feature(light_rgbw
    SOURCES
        light_rgbw.c
    HEADERS
        light_rgbw.h
    TESTS
        test_light_rgbw.c
)
```

这里的 `link_cmd_feature()` 是需要我们自己实现的 CMake 函数。

每一个设备就是一个独立的 Feature。

---

## 5.3 支持组合特性

这是比之前方案 B 更有价值的一个扩展。

Rust 可以这样定义：

```toml
[features]

light_rgb = []
light_rgbw = []
light_rgbcw = []

lighting = [
    "light_rgb",
    "light_rgbw",
    "light_rgbcw",
]
```

用户使用时只需要：

```toml
features = ["lighting"]
```

即可开启全部灯光相关特性。

我们的 CMake 同样可以实现。

```cmake
# 灯光设备集合
link_cmd_feature_group(lighting
    light_switch
    light_dimming
    light_cct
    light_rgb
    light_rgbw
    light_rgbcw
    light_rgbwaf
    light_group
)

# 环境电器集合
link_cmd_feature_group(hvac
    air_condit
    fan
    fan_infrared
    fresh_air
    underfloor_heating
)

# 窗帘设备集合
link_cmd_feature_group(curtain
    curtain_dream
    curtain_roller
    curtain_shades
    curtain_trietex
)

# 开关设备集合
link_cmd_feature_group(switches
    switch_gener
    switch_socket
    switch_panel_socket
    switch_curtain
    switch_door
    switch_rollerdoor
    switch_screen
    switch_smartglass
)
```

那么用户就可以按品类开启设备。

### 用户只需要灯光

```cmake
set(LINK_CMD_DEFAULT_FEATURES OFF)

set(LINK_CMD_FEATURES
    lighting
)

add_subdirectory(modules/link_client_cmd_sdk)
```

### 用户需要灯光和风扇

```cmake
set(LINK_CMD_DEFAULT_FEATURES OFF)

set(LINK_CMD_FEATURES
    lighting
    fan
)

add_subdirectory(modules/link_client_cmd_sdk)
```

### 用户需要所有环境电器和窗帘

```cmake
set(LINK_CMD_DEFAULT_FEATURES OFF)

set(LINK_CMD_FEATURES
    hvac
    curtain
)

add_subdirectory(modules/link_client_cmd_sdk)
```

### 用户需要全部设备

```cmake
add_subdirectory(modules/link_client_cmd_sdk)
```

这样比单纯维护设备列表更加灵活。

---

# 六、能不能做到像 Rust 一样，在引用的时候直接写？

可以。

甚至不需要用户先写多个 `set()`。

通过封装一个 CMake 引入函数，可以实现下面的效果。

例如，SDK 提供：

```text
link_client_cmd_sdk/
|
|-- CMakeLists.txt
|-- link_client_cmd_sdk.cmake
|
|-- cmake/
|   |-- features.cmake
|   +-- feature_resolver.cmake
|
+-- src/
```

用户的项目只需要：

```cmake
include(modules/link_client_cmd_sdk/link_client_cmd_sdk.cmake)

link_client_cmd_sdk_add(
    NO_DEFAULT_FEATURES
    FEATURES
        fan
        air_condit
)
```

然后链接：

```cmake
target_link_libraries(my_app PRIVATE
    modules::link_client_cmd_sdk
)
```

这样使用体验就非常接近 Rust Cargo。

### 开启全部特性

```cmake
link_client_cmd_sdk_add()
```

### 只开启风扇

```cmake
link_client_cmd_sdk_add(
    NO_DEFAULT_FEATURES
    FEATURES
        fan
)
```

### 只开启灯光系列

```cmake
link_client_cmd_sdk_add(
    NO_DEFAULT_FEATURES
    FEATURES
        lighting
)
```

### 开启灯光、风扇和音乐主机

```cmake
link_client_cmd_sdk_add(
    NO_DEFAULT_FEATURES
    FEATURES
        lighting
        fan
        music_host
)
```

这种方式还有一个好处，可以利用 CMake 函数作用域，减少对调用方变量的污染。

不过需要注意，同一个 CMake 构建树中，如果使用相同的 SDK 目标名称，默认仍然只能有一套设备配置。Cargo 那种自动合并多个依赖方特性的能力，需要另外设计，不能仅靠这个函数自动获得。

---

# 七、能不能完全不配置，只根据用到的函数自动裁剪？

**也可以一定程度上实现，但这是另一种机制。**

这个叫做链接时未使用代码消除。

英文为：

- Dead Code Elimination（死代码消除）
- Section Garbage Collection（未使用段回收）

你的当前 SDK 其实已经具有部分这样的能力，因为你采用了**一个设备一个 `.c` 文件，并且支持静态库**。

例如：

```text
liblink_client_cmd_sdk.a
|
|-- command.c.o
|-- command_priv.c.o
|-- fan.c.o
|-- air_condit.c.o
|-- light_rgb.c.o
|-- music_host.c.o
+-- ...
```

用户代码只调用：

```c
device_cmd_fan_power(device, true, &cmd);
```

通常静态链接器只会提取满足符号依赖所需要的目标文件，例如：

```text
最终应用程序
|
|-- command.c.o
|-- command_priv.c.o
+-- fan.c.o
```

其他没有被引用的设备目标文件通常不会被链接到应用程序中。

前提是不存在其他符号依赖，也没有使用 `--whole-archive` 等强制链接选项。

实际上，我们之前将设备业务逻辑从 `command_priv.c` 中拆分出去，对于这种自动裁剪也是有利的。

---

## 7.1 进一步做到函数级别自动裁剪

假设 `fan.c` 中存在：

```c
device_cmd_fan_power();
device_cmd_fan_speed();
device_cmd_fan_speed_and_power();
```

用户只使用：

```c
device_cmd_fan_power();
```

按照普通静态库的目标文件粒度，`fan.c.o` 可能被整个提取。

但是我们可以给 GCC、Clang 等支持对应选项的工具链增加：

```cmake
target_compile_options(link_client_cmd_sdk_objects PRIVATE
    -ffunction-sections
    -fdata-sections
)
```

最终应用程序链接时增加：

```cmake
target_link_options(my_app PRIVATE
    -Wl,--gc-sections
)
```

作用如下：

| 编译参数              | 作用                       |
| --------------------- | -------------------------- |
| `-ffunction-sections` | 将每个函数放入独立的段     |
| `-fdata-sections`     | 将每个数据对象放入独立的段 |
| `-Wl,--gc-sections`   | 链接时删除不可达的段       |

最终可能只保留：

```text
最终应用程序
|
|-- device_cmd_fan_power()
|-- device_command_build_string()
|-- device_cmd_init()
|-- device_cmd_add_string()
+-- 其他实际依赖函数
```

未引用的风速设置函数可以被删除。

这才是真正意义上的**用户不需要指定设备，根据函数使用情况自动减少最终程序体积**。

不过，这些选项需要按实际工具链验证，尤其是 SSD202 交叉编译环境。

---

## 7.2 还可以使用 LTO

LTO 即链接时优化。

CMake 可以通过以下方式配置：

```cmake
include(CheckIPOSupported)

check_ipo_supported(RESULT ipo_supported)

if(ipo_supported)
    set_property(
        TARGET link_client_cmd_sdk_objects
        PROPERTY INTERPROCEDURAL_OPTIMIZATION TRUE
    )
endif()
```

LTO 在工具链及最终链接过程兼容的前提下，可以进一步进行：

- 跨文件函数内联。
- 未使用函数消除。
- 常量传播。
- 冗余代码消除。

但 LTO 对编译器版本、归档工具、链接器以及宿主构建环境有一定要求。

对于需要向多个项目交付预编译静态库的 SDK，我不建议默认强制开启，可以作为可选优化项。

---

# 八、特性裁剪与自动裁剪有什么区别

这是两个容易混淆的概念。

| 对比项                      | Features 特性裁剪         | 链接器自动裁剪         |
| --------------------------- | ------------------------- | ---------------------- |
| 裁剪发生阶段                | 配置、编译阶段            | 最终链接阶段           |
| 是否需要明确选择设备        | 需要                      | 通常不需要             |
| 未使用设备是否参与编译      | 不参与                    | 参与                   |
| 是否减少 SDK 编译时间       | 是                        | 通常不会               |
| 是否减少 SDK 静态库文件体积 | 是                        | 通常不会               |
| 是否减少最终应用程序体积    | 可以                      | 可以                   |
| 是否支持动态库设备裁剪      | 支持                      | 对公开导出接口通常无效 |
| 是否可以裁剪公开头文件      | 可以                      | 不可以                 |
| 是否可以裁剪单元测试        | 可以                      | 不可以                 |
| 是否可以精确到函数级别      | 需额外配置                | 可以                   |
| Rust 对应机制               | Cargo Features / `#[cfg]` | 编译器及链接器优化     |

两者并不冲突，可以同时使用。

---

# 九、我更推荐你当前 SDK 采用双层裁剪机制

结合你这个 SDK 的定位，尤其是未来需要适配 SSD202 等嵌入式设备，我建议采用：

**第一层：设备特性裁剪。**

**第二层：函数级自动裁剪。**

```text
+----------------------------------------------+
|                 用户项目                     |
|                                              |
|  FEATURES                                    |
|      fan                                     |
|      air_condit                              |
+----------------------+-----------------------+
                       |
                       v
+----------------------------------------------+
|          第一层：CMake 特性裁剪              |
|                                              |
|  保留：                                      |
|      command.c                               |
|      command_priv.c                          |
|      parameters.c                            |
|      fan.c                                   |
|      air_condit.c                            |
|      air_condit_xlan.c                       |
|                                              |
|  排除：                                      |
|      灯光、窗帘、音乐主机等其他设备          |
+----------------------+-----------------------+
                       |
                       v
+----------------------------------------------+
|             生成 SDK 静态库                  |
|                                              |
|       -ffunction-sections                    |
|       -fdata-sections                        |
+----------------------+-----------------------+
                       |
                       v
+----------------------------------------------+
|          第二层：链接器自动裁剪              |
|                                              |
|           -Wl,--gc-sections                   |
|                                              |
|     删除最终应用没有引用的函数和数据         |
+----------------------+-----------------------+
                       |
                       v
+----------------------------------------------+
|              最终应用程序                    |
|                                              |
|         仅保留实际需要的代码                 |
+----------------------------------------------+
```

动态库则主要依靠第一层裁剪，因为公开导出的函数通常必须保留，供其他程序运行时调用。

---

# 十、是否需要将之前的方案 B 改成 Features？

我的建议是：**保留方案 B 的核心设计，但将其提升为类似 Rust Cargo Features 的设备特性机制。**

不过，不一定需要照搬 Rust 的所有配置方式。

Rust：

```toml
default-features = false
features = ["fan", "air_condit"]
```

我们可以进一步简化为：

```cmake
set(LINK_CMD_FEATURES
    fan
    air_condit
)

add_subdirectory(modules/link_client_cmd_sdk)
```

约定：

| 配置             | 行为                   |
| ---------------- | ---------------------- |
| 不配置           | 默认开启所有设备       |
| `ALL`            | 开启所有设备           |
| `fan`            | 仅开启标准风扇         |
| `fan;air_condit` | 仅开启风扇和空调       |
| `lighting`       | 开启所有灯光设备       |
| `hvac`           | 开启所有环境电器       |
| `lighting;fan`   | 开启灯光系列和标准风扇 |
| `NONE`           | 仅保留基础命令模块     |
| 未知特性         | CMake 配置阶段直接报错 |

这里采用的是显式列表替换默认集合的规则，与 Cargo 默认特性叠加的规则略有区别，但对于设备 SDK 更简单直观。

---

## 最终建议

我认为你的 SDK 最适合以下设计：

- **按特性编译**：类似 Rust Cargo Features。
- **支持组合特性**：例如 `lighting`、`hvac`、`curtain`。
- **按设备文件裁剪**：不需要在设备代码中增加大量条件编译。
- **自动生成能力宏**：提供给宿主项目判断设备支持情况。
- **函数级自动裁剪**：通过 GCC/Clang 编译及链接优化实现。
- **保持设备独立性**：不同设备之间不产生业务耦合。
- **默认全部开启**：保持现有项目兼容。

用户最终只需要：

```cmake
set(LINK_CMD_FEATURES
    fan
    air_condit
)

add_subdirectory(modules/link_client_cmd_sdk)

target_link_libraries(my_app PRIVATE
    modules::link_client_cmd_sdk
)
```

就可以获得接近 Rust Cargo Features 的使用体验。

**不需要引入其他第三方框架，仅依靠现有 CMake 和编译工具链就可以实现。**

本次仅讨论设计，未修改项目代码。
