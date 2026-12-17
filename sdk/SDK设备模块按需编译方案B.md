**用户**

如果需要增加, 用户引用这个库的时候, 需要开启那些设备模块,应该怎么修改代码? 例如:我要做一个项目只需要风扇与空调.

**AI**

建议给当前 SDK 增加**设备模块按需编译裁剪机制**，由引用 SDK 的项目通过 CMake 配置需要启用的设备。

例如，某个项目只需要风扇和空调，那么最终生成的 SDK 就只包含风扇、空调以及必要的公共基础代码，其他设备不参与编译。

这也符合我们之前确立的设备独立设计原则。

## 一、期望的使用方式

建议支持两种模式。

### 方式一：默认开启全部设备（兼容现有项目）

```cmake
add_subdirectory(modules/link_client_cmd_sdk)

target_link_libraries(my_app PRIVATE
    modules::link_client_cmd_sdk
)
```

不需要额外配置，保持现有使用方式不变。

### 方式二：按需开启指定设备（推荐）

用户在自己的项目 `CMakeLists.txt` 中配置：

```cmake
# 仅启用风扇和空调
set(LINK_CMD_DEVICES
    fan
    air_condit
)

add_subdirectory(modules/link_client_cmd_sdk)

target_link_libraries(my_app PRIVATE
    modules::link_client_cmd_sdk
)
```

这样用户不需要修改 SDK 内部任何代码。

也可以通过命令行指定：

```bash
cmake --preset linux-amd64 -DLINK_CMD_DEVICES="fan;air_condit"
```

## 二、编译后的模块结构

### 当前全量编译

```text
link_client_cmd_sdk
|
|-- command.c
|-- command_priv.c
|-- parameters.c
|-- air_condit.c
|-- air_condit_xlan.c
|-- fan.c
|-- fan_infrared.c
|-- light_rgb.c
|-- light_rgbw.c
|-- light_rgbcw.c
|-- curtain_dream.c
|-- curtain_roller.c
|-- switch_socket.c
|-- music_host.c
+-- 其他设备...
```

### 裁剪后编译（仅风扇和空调）

```text
link_client_cmd_sdk
|
|-- 公共基础模块（始终启用）
|   |-- command.c
|   |-- command_priv.c
|   +-- parameters.c
|
|-- 风扇模块
|   +-- fan.c
|
+-- 空调模块
    |-- air_condit.c
    +-- air_condit_xlan.c
```

其他设备不参与编译，也不进入最终生成的静态库或动态库。

其中 `parameters.c` 是否能直接作为公共模块保留，以及标准空调与青鸾空调之间的具体依赖，需要实施前结合源码进一步核查。

## 三、推荐的实现方案

建议通过 **CMake 管理源文件编译范围，而不是在每个 `.c` 文件中增加大量 `#ifdef`**。

### 1. 增加独立的设备模块配置文件

建议新增：

```text
link_client_cmd_sdk/
|
|-- CMakeLists.txt
|-- cmake/
|   +-- devices.cmake        # 设备模块注册与裁剪配置
|
|-- src/
|   |-- command.c
|   |-- command_priv.c
|   |-- fan.c
|   |-- air_condit.c
|   +-- ...
|
+-- tests/
```

`CMakeLists.txt` 负责构建。

`cmake/devices.cmake` 负责设备注册、依赖关系和启用范围。

### 2. 注册设备模块

`cmake/devices.cmake` 设计示例：

```cmake
# 标准风扇
link_cmd_register_device(fan
    SOURCES
        fan.c
    HEADERS
        fan.h
    TESTS
        test_fan.c
)

# 红外风扇
link_cmd_register_device(fan_infrared
    SOURCES
        fan_infrared.c
    HEADERS
        fan_infrared.h
    TESTS
        test_fan_infrared.c
)

# 空调（包含标准空调与青鸾协议）
link_cmd_register_device(air_condit
    SOURCES
        air_condit.c
        air_condit_xlan.c
    HEADERS
        air_condit.h
    TESTS
        test_air_conditioner.c
)

# RGBW 灯
link_cmd_register_device(light_rgbw
    SOURCES
        light_rgbw.c
    HEADERS
        light_rgbw.h
    TESTS
        test_light_rgbw.c
)
```

这里的 `link_cmd_register_device()` 是建议新增的 CMake 注册函数。

将来每增加一个设备，只需要注册一次，就能同时管理：

- 参与编译的源文件。
- 对外提供的头文件。
- 对应的单元测试。
- 设备启用状态。
- 必要的模块依赖。

避免在多个位置重复维护设备列表。

### 3. 公共模块始终参与编译

```cmake
set(LINK_CMD_CORE_SOURCES
    src/command.c
    src/command_priv.c
    src/parameters.c
)

set(LINK_CMD_CORE_HEADERS
    src/command.h
    src/device_spk.h
    src/parameters.h
)
```

公共模块不允许被用户关闭。

设备模块则根据 `LINK_CMD_DEVICES` 配置按需追加。

## 四、建议自动生成 SDK 配置头文件

除了控制编译范围，我建议同时生成：

```text
link_cmd_config.h
```

让使用者能够在 C 代码中判断当前 SDK 支持哪些设备。

例如，只开启风扇和空调，自动生成：

```c
#ifndef LINK_CMD_CONFIG_H
#define LINK_CMD_CONFIG_H

/** @brief 标准风扇模块。 */
#define LINK_CMD_ENABLE_FAN 1

/** @brief 空调模块。 */
#define LINK_CMD_ENABLE_AIR_CONDIT 1

/** @brief 红外风扇模块。 */
#define LINK_CMD_ENABLE_FAN_INFRARED 0

/** @brief RGBW 灯模块。 */
#define LINK_CMD_ENABLE_LIGHT_RGBW 0

/** @brief RGB 灯模块。 */
#define LINK_CMD_ENABLE_LIGHT_RGB 0

/** @brief 音乐主机模块。 */
#define LINK_CMD_ENABLE_MUSIC_HOST 0

#endif /* LINK_CMD_CONFIG_H */
```

用户在自己的项目中就可以这样使用：

```c
#include "link_client_cmd_sdk/link_cmd_config.h"

#if LINK_CMD_ENABLE_FAN
#include "link_client_cmd_sdk/fan.h"
#endif

#if LINK_CMD_ENABLE_AIR_CONDIT
#include "link_client_cmd_sdk/air_condit.h"
#endif
```

业务代码中也可以进行判断：

```c
#if LINK_CMD_ENABLE_FAN
    device_cmd_fan_power(device, true, &cmd);
#endif
```

**注意：这些宏主要用于宿主判断 SDK 的能力，不需要在 SDK 每个设备的 `.c` 文件外围增加条件编译。**

设备是否参与编译，直接由 CMake 决定。

## 五、对外发布的头文件也应该同步裁剪

这一点比较重要。

不能只裁剪 `.c` 文件，而仍然将所有设备的 `.h` 文件对外发布，否则用户会遇到编译通过、链接失败的问题。

例如，只启用风扇和空调，建议生成以下交付目录：

```text
link_client_cmd_sdk/
|
|-- include/
|   +-- link_client_cmd_sdk/
|       |-- command.h
|       |-- device_spk.h
|       |-- parameters.h
|       |-- link_cmd_config.h
|       |-- fan.h
|       +-- air_condit.h
|
|-- linux_ubuntu22.4_amd64/
|   |-- liblink_client_cmd_sdk.a
|   +-- liblink_client_cmd_sdk.so
|
+-- linux_chip_ssd202/
    |-- liblink_client_cmd_sdk.a
    +-- liblink_client_cmd_sdk.so
```

同时需要注意：

- 切换设备配置时，清理旧配置遗留的设备头文件。
- 不同裁剪配置的构建产物应相互隔离。
- 多架构使用同一份头文件时，必须保证启用的设备集合一致。

## 六、单元测试也应该按需裁剪

例如：

```cmake
set(LINK_CMD_DEVICES
    fan
    air_condit
)
```

那么只需要编译对应的设备测试：

```text
tests/
|-- test_common.c
|-- test_all.c
|-- test_fan.c
+-- test_air_conditioner.c
```

`test_all` 也只汇总已经启用的设备测试，避免引用未编译设备的函数。

建议最终支持以下构建方式：

```bash
# 全量设备
cmake --preset linux-amd64 -DLINK_CMD_DEVICES=ALL

# 仅风扇
cmake --preset linux-amd64 -DLINK_CMD_DEVICES=fan

# 仅风扇和空调
cmake --preset linux-amd64 -DLINK_CMD_DEVICES="fan;air_condit"

# 仅灯光设备
cmake --preset linux-amd64 -DLINK_CMD_DEVICES="light_rgb;light_rgbw;light_cct"
```

如果用户填写不存在的设备：

```cmake
set(LINK_CMD_DEVICES fan abc)
```

应该直接在 CMake 配置阶段报错，而不是静默忽略。

## 七、两种配置方案对比

还有一种常见的方式，就是为每个设备增加独立的 CMake 开关。

### 方案 A：独立开关

```cmake
set(LINK_CMD_ENABLE_ALL OFF)

set(LINK_CMD_ENABLE_FAN ON)
set(LINK_CMD_ENABLE_AIR_CONDIT ON)
set(LINK_CMD_ENABLE_LIGHT_RGB OFF)
set(LINK_CMD_ENABLE_LIGHT_RGBW OFF)
```

### 方案 B：设备列表

```cmake
set(LINK_CMD_DEVICES
    fan
    air_condit
)
```

| 对比项       | 方案 A：独立开关 | 方案 B：设备列表 |
| ------------ | ---------------- | ---------------- |
| 配置简洁性   | 一般             | 优秀             |
| 设备数量较多 | 配置项较多       | 简洁             |
| 默认全量     | 支持             | 支持             |
| 按需裁剪     | 支持             | 支持             |
| 命令行配置   | 较长             | 简短             |
| 新增设备维护 | 增加配置选项     | 注册设备即可     |
| CMake GUI    | 方便勾选         | 手动填写列表     |
| 推荐程度     | 可选             | **推荐**         |

**建议采用方案 B，设备列表 + 自动生成配置头文件。**

不建议同时维护两套配置机制，避免出现配置冲突和优先级问题。

## 八、最终建议架构

```text
              用户项目 CMakeLists.txt
                        |
                        v
           LINK_CMD_DEVICES = fan;air_condit
                        |
                        v
              cmake/devices.cmake
              设备注册、配置及校验
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      源文件筛选     头文件筛选     测试文件筛选
          |             |             |
          v             v             v
      静态库/动态库   SDK 交付包      单元测试
                        |
                        v
                link_cmd_config.h
                  设备能力声明
```

## 九、需要修改的文件

如果按照上述方案实施，预计涉及：

| 文件                         | 操作 | 说明                           |
| ---------------------------- | ---- | ------------------------------ |
| `CMakeLists.txt`             | 修改 | 按需构建、头文件交付、测试筛选 |
| `cmake/devices.cmake`        | 新增 | 集中注册设备与管理裁剪         |
| `cmake/link_cmd_config.h.in` | 新增 | 自动生成设备能力配置头文件     |
| `tests/test_all.c`           | 修改 | 按启用设备汇总测试             |
| `script/build.sh`            | 修改 | 支持通过构建脚本指定设备       |
| `README.md`                  | 修改 | 增加模块裁剪使用说明           |
| `AGENTS.md`                  | 修改 | 增加新设备注册及裁剪规则       |

原则上不需要大量修改现有设备 `.c/.h` 文件，但需要先检查现有模块之间是否存在链接依赖。

---

**我的建议是一次性把这个能力设计完整：**

- 默认全量编译，兼容已有项目。
- 用户通过 `LINK_CMD_DEVICES` 指定所需设备。
- 公共基础模块始终启用。
- 静态库和动态库采用相同的设备配置。
- 公开头文件同步裁剪。
- 自动生成设备能力配置头文件。
- 单元测试同步裁剪。
- 不同配置的构建产物相互隔离。
- 未知设备名称直接报错。
- 不在各设备源码中增加大量条件编译。

这样以后你的 SDK 即使扩展到 100 种设备，用户只需要两种设备，也只编译这两种设备及必要的基础模块。

本次仅提供设计方案，尚未修改代码。

---

**用户**

你详细 说说方案B

**AI**

我先核对当前 CMake 的源文件收集、头文件交付和测试注册方式，再用“只启用风扇和空调”说明方案 B 怎么接入。只读检查，不修改代码。

方案 B 的核心思想是：**SDK 负责提供所有设备的实现，使用 SDK 的项目负责决定需要哪些设备。**

通过一个 CMake 变量 `LINK_CMD_DEVICES` 控制整个 SDK 的编译范围，做到设备模块按需编译、按需交付、按需测试。

我查看了当前项目的 `CMakeLists.txt`、`src/parameters.c` 和 `tests/test_all.c`，目前的架构比较适合这种方案，不需要推翻现有设计。

下面结合当前项目详细说明。

---

# 一、用户最终如何使用

先从使用者的角度来看。

假设你的 SDK 被三个不同的产品引用。

```text
/data/code/
|
|-- pkg/
|   +-- link_client_cmd_sdk/    # 公共 SDK
|
|-- project_a/                  # 空调控制面板
|-- project_b/                  # 智能照明面板
+-- project_c/                  # 全屋智能中控屏
```

三个项目引用同一份 SDK 源代码，但是各自需要的设备不同。

## 1. 项目 A：只需要风扇和空调

用户项目的 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.16)

project(project_a LANGUAGES C)

# 配置需要启用的设备模块
set(LINK_CMD_DEVICES
    fan
    air_condit
)

# 引入 SDK
add_subdirectory(
    ../pkg/link_client_cmd_sdk
    link_client_cmd_sdk
)

add_executable(project_a main.c)

target_link_libraries(project_a PRIVATE
    modules::link_client_cmd_sdk
    pkg_logger
    m
)
```

这里假设宿主项目已提供 `pkg_logger` 目标。

最终只编译：

```text
公共模块：
    command.c
    command_priv.c
    parameters.c

设备模块：
    fan.c
    air_condit.c
    air_condit_xlan.c
```

灯光、窗帘、音乐主机等设备均不参与编译。

---

## 2. 项目 B：只需要灯光设备

用户只需要调整设备列表：

```cmake
set(LINK_CMD_DEVICES
    light_switch
    light_dimming
    light_cct
    light_rgb
    light_rgbw
    light_rgbcw
    light_rgbwaf
    light_group
)

add_subdirectory(
    ../pkg/link_client_cmd_sdk
    link_client_cmd_sdk
)
```

最终生成的 SDK 只包含灯光模块和公共基础模块。

---

## 3. 项目 C：需要全部设备

直接使用默认配置：

```cmake
add_subdirectory(
    ../pkg/link_client_cmd_sdk
    link_client_cmd_sdk
)
```

或者显式指定：

```cmake
set(LINK_CMD_DEVICES ALL)

add_subdirectory(
    ../pkg/link_client_cmd_sdk
    link_client_cmd_sdk
)
```

这两种方式效果相同。

**这样可以保证现有项目升级 SDK 之后，不需要修改原来的 CMake 配置。**

---

# 二、方案 B 的整体架构

建议采用以下结构：

```text
+------------------------------------------------+
|                用户项目                         |
|                                                |
|  set(LINK_CMD_DEVICES                          |
|      fan                                       |
|      air_condit                                |
|  )                                             |
+-----------------------+------------------------+
                        |
                        v
+------------------------------------------------+
|          SDK / CMakeLists.txt                  |
|                                                |
|  1. 加载设备注册表                              |
|  2. 获取用户配置                                |
|  3. 检查设备名称是否合法                        |
|  4. 解析模块依赖                                |
|  5. 生成启用设备列表                            |
+-----------------------+------------------------+
                        |
                        v
+------------------------------------------------+
|            cmake/devices.cmake                 |
|                                                |
|  fan                                           |
|      fan.c                                     |
|      fan.h                                     |
|      test_fan.c                                |
|                                                |
|  air_condit                                    |
|      air_condit.c                              |
|      air_condit_xlan.c                         |
|      air_condit.h                              |
|      test_air_conditioner.c                    |
+-----------------------+------------------------+
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
    +-----------+ +-----------+ +-----------+
    | 源码列表  | | 头文件列表| | 测试列表  |
    +-----+-----+ +-----+-----+ +-----+-----+
          |             |             |
          v             v             v
    +-----------+ +-----------+ +-----------+
    | 静态库    | | SDK 头文件| | 单元测试  |
    | 动态库    | | 配置头文件| | 汇总测试  |
    +-----------+ +-----------+ +-----------+
```

整个方案最重要的是：

> **设备配置只有一个数据来源，源码、头文件、配置宏、单元测试全部由这个数据来源生成。**

避免出现源文件开启了、头文件没开启、单元测试没同步的问题。

---

# 三、当前项目存在什么问题

当前项目在 `CMakeLists.txt` 第 35～44 行使用如下方式：

```cmake
# 收集 src/ 目录下的全部 .c 源文件
file(GLOB LINK_CLIENT_CMD_SDK_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.c"
)

# 收集全部公开头文件
file(GLOB LINK_CLIENT_CMD_SDK_PUBLIC_HEADERS CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.h"
)

list(FILTER LINK_CLIENT_CMD_SDK_PUBLIC_HEADERS
    EXCLUDE REGEX "_priv\\.h$"
)
```

这种方式的优点是新增设备比较方便，增加 `.c/.h` 文件就可以自动编译。

但无法直接控制设备的启用范围。

例如，在 `src/` 中存在：

```text
fan.c
fan_infrared.c
light_rgb.c
music_host.c
```

那么无论用户是否需要这些设备，都会参与编译。

因此建议将：

```text
自动扫描全部文件
```

调整为：

```text
注册全部设备
      |
      v
筛选用户需要的设备
      |
      v
生成实际参与编译的文件列表
```

原有静态库、动态库、工具链、日志库等构建方式可以继续保留。

---

# 四、SDK 内部需要如何设计

## 4.1 建议的目录结构

```text
link_client_cmd_sdk/
|
|-- CMakeLists.txt
|-- CMakePresets.json
|-- README.md
|-- AGENTS.md
|
|-- cmake/
|   |-- devices.cmake              # 设备注册表
|   |-- device_select.cmake        # 设备选择与校验逻辑
|   |-- link_cmd_config.h.in       # 设备能力配置模板
|   +-- test_registry.h.in         # 汇总测试注册模板
|
|-- src/
|   |-- command.c
|   |-- command.h
|   |-- command_priv.c
|   |-- command_priv.h
|   |-- parameters.c
|   |-- parameters.h
|   |-- device_spk.h
|   |-- fan.c
|   |-- fan.h
|   +-- ...
|
|-- tests/
|   |-- test_all.c
|   |-- test_common.c
|   |-- test_fan.c
|   +-- ...
|
+-- script/
    +-- build.sh
```

这里只新增 CMake 配置文件，不改变现有设备源码的目录结构。

其中：

| 文件                   | 职责                         |
| ---------------------- | ---------------------------- |
| `CMakeLists.txt`       | 负责整体构建流程             |
| `devices.cmake`        | 负责描述 SDK 有哪些设备      |
| `device_select.cmake`  | 负责选择、校验、解析设备配置 |
| `link_cmd_config.h.in` | 负责生成设备能力宏           |
| `test_registry.h.in`   | 负责生成启用设备的测试入口   |

如果希望文件更少，也可以将注册函数和选择逻辑放到同一个 `devices.cmake` 中，但我更推荐将**设备数据与选择逻辑分离**。

---

## 4.2 定义设备注册表

新增 `cmake/devices.cmake`。

这里不负责具体编译，只负责描述每个模块包含哪些文件。

例如：

```cmake
# ============================================================
# 风扇系列
# ============================================================

# 标准风扇
link_cmd_register_device(fan
    DESCRIPTION "标准风扇"
    SOURCES
        fan.c
    HEADERS
        fan.h
    TESTS
        test_fan.c
)

# 红外风扇
link_cmd_register_device(fan_infrared
    DESCRIPTION "红外风扇"
    SOURCES
        fan_infrared.c
    HEADERS
        fan_infrared.h
    TESTS
        test_fan_infrared.c
)

# ============================================================
# 空调系列
# ============================================================

# 标准空调与青鸾 XLAN 空调
link_cmd_register_device(air_condit
    DESCRIPTION "空调"
    SOURCES
        air_condit.c
        air_condit_xlan.c
    HEADERS
        air_condit.h
    TESTS
        test_air_conditioner.c
)

# ============================================================
# 灯光系列
# ============================================================

# RGBW 灯
link_cmd_register_device(light_rgbw
    DESCRIPTION "RGBW 灯"
    SOURCES
        light_rgbw.c
    HEADERS
        light_rgbw.h
    TESTS
        test_light_rgbw.c
)

# RGBCW 灯
link_cmd_register_device(light_rgbcw
    DESCRIPTION "RGBCW 灯"
    SOURCES
        light_rgbcw.c
    HEADERS
        light_rgbcw.h
    TESTS
        test_light_rgbcw.c
)
```

注册函数支持以下字段：

| 字段          | 是否必需 | 说明                         |
| ------------- | -------- | ---------------------------- |
| 设备名称      | 是       | 用户配置模块时使用的唯一标识 |
| `DESCRIPTION` | 是       | 设备中文名称                 |
| `SOURCES`     | 是       | 设备实现文件，可以有多个     |
| `HEADERS`     | 是       | 对外公开的头文件             |
| `TESTS`       | 是       | 设备对应的单元测试           |
| `DEPENDS`     | 可选     | 必要的编译依赖模块           |

其中 `DEPENDS` 不建议随意使用。

因为前面已经确立了设备隔离原则，正常情况下设备模块不应依赖其他设备模块。主要考虑确实无法拆开的协议实现或必要的兼容性依赖。

---

## 4.3 为什么不直接通过文件名称自动匹配

例如：

```cmake
foreach(device IN LISTS LINK_CMD_DEVICES)
    list(APPEND SDK_SOURCES "src/${device}.c")
    list(APPEND SDK_HEADERS "src/${device}.h")
    list(APPEND SDK_TESTS "tests/test_${device}.c")
endforeach()
```

这种方式看起来更简单，但是当前项目已经存在文件名不完全对应的情况。

| 设备     | 实现文件                            | 头文件                  | 测试文件                 |
| -------- | ----------------------------------- | ----------------------- | ------------------------ |
| 标准风扇 | `fan.c`                             | `fan.h`                 | `test_fan.c`             |
| 空调     | `air_condit.c`、`air_condit_xlan.c` | `air_condit.h`          | `test_air_conditioner.c` |
| 面板插座 | `switch_panel_socket.c`             | `switch_panel_socket.h` | `test_panel_socket.c`    |

可以看到，一个设备可能存在：

- 多个 `.c` 实现。
- 共用一个公开头文件的协议变体。
- 单元测试文件名称与设备文件名称不同。

因此，使用显式注册表更加适合当前项目。

而且 AI 后续增加新设备时，也能明确知道需要在哪个位置注册。

---

# 五、设备列表如何管理

我建议当前项目使用以下模块名称。

## 5.1 设备模块清单

| 分类     | 配置名称              | 设备说明           |
| -------- | --------------------- | ------------------ |
| 环境电器 | `air_condit`          | 标准空调、青鸾空调 |
| 环境电器 | `fan`                 | 标准风扇           |
| 环境电器 | `fan_infrared`        | 红外风扇           |
| 环境电器 | `fresh_air`           | 新风设备           |
| 环境电器 | `underfloor_heating`  | 地暖               |
| 窗帘     | `curtain_dream`       | 梦幻帘             |
| 窗帘     | `curtain_roller`      | 卷帘               |
| 窗帘     | `curtain_shades`      | 百叶帘             |
| 窗帘     | `curtain_trietex`     | 开合帘             |
| 灯光     | `light_switch`        | 普通开关灯         |
| 灯光     | `light_dimming`       | 调光灯             |
| 灯光     | `light_cct`           | 色温灯             |
| 灯光     | `light_rgb`           | RGB 灯             |
| 灯光     | `light_rgbw`          | RGBW 灯            |
| 灯光     | `light_rgbcw`         | RGBCW 灯           |
| 灯光     | `light_rgbwaf`        | RGBWAF 灯          |
| 灯光     | `light_group`         | 灯组               |
| 开关     | `switch_gener`        | 通用开关           |
| 开关     | `switch_socket`       | 插座               |
| 开关     | `switch_panel_socket` | 面板插座           |
| 开关     | `switch_curtain`      | 窗帘开关           |
| 开关     | `switch_door`         | 门类开关           |
| 开关     | `switch_rollerdoor`   | 卷闸门             |
| 开关     | `switch_screen`       | 投影幕布           |
| 开关     | `switch_smartglass`   | 调光玻璃           |
| 影音     | `music_host`          | 音乐主机           |
| 组控     | `group_control`       | 设备组控           |

共 27 个可选模块。

建议配置名称尽量与现有源码文件名保持一致，降低用户查找和维护成本。

---

## 5.2 配置行为规则

建议明确以下行为，避免产生歧义。

| 用户配置                  | 实际行为                 |
| ------------------------- | ------------------------ |
| 未配置 `LINK_CMD_DEVICES` | 默认启用全部设备         |
| `ALL`                     | 启用全部设备             |
| `fan`                     | 仅启用标准风扇           |
| `fan;air_condit`          | 启用标准风扇和空调       |
| `fan;fan`                 | 自动去重                 |
| `fan;abc`                 | 配置失败，提示未知设备   |
| `ALL;fan`                 | 配置失败，禁止混用       |
| 空字符串                  | 配置失败，防止误配置     |
| `NONE`                    | 可选扩展，仅编译基础模块 |

其中 `NONE` 我认为第一版可以暂时不支持，因为当前主要需求是按需启用设备，而不是单独提供基础命令容器。

### 配置错误必须直接提示

例如：

```cmake
set(LINK_CMD_DEVICES
    fan
    air_condition
)
```

由于注册名称为 `air_condit`，配置阶段应该直接提示：

```text
CMake Error:

[link_client_cmd_sdk] 未知设备模块：air_condition

可用设备模块：
  air_condit
  fan
  fan_infrared
  fresh_air
  underfloor_heating
  ...

请检查 LINK_CMD_DEVICES 配置。
```

不要等到最后编译或者链接时才告诉用户某个函数不存在。

---

# 六、设备选择的核心实现逻辑

以下是建议的 CMake 实现思路，用于说明机制，并非已经写入项目的完整代码。

## 6.1 获取用户配置

```cmake
# 用户未指定设备时，默认开启全部模块
if(NOT DEFINED LINK_CMD_DEVICES)
    set(LINK_CMD_DEVICES ALL)
endif()

# 禁止显式传入空设备列表
if("${LINK_CMD_DEVICES}" STREQUAL "")
    message(FATAL_ERROR
        "[link_client_cmd_sdk] LINK_CMD_DEVICES 不能为空"
    )
endif()

# 复制用户配置，避免修改用户传入的原始变量
set(_sdk_selected_devices ${LINK_CMD_DEVICES})

# 去除重复设备
list(REMOVE_DUPLICATES _sdk_selected_devices)
```

这里有一个需要注意的细节：

**不要在 SDK 内部使用 `CACHE ... FORCE` 覆盖用户的配置。**

例如，不建议这样写：

```cmake
set(LINK_CMD_DEVICES ALL CACHE STRING "" FORCE)
```

因为这会强制覆盖用户通过命令行传入的设备配置。

SDK 应当尊重调用方的选择。

---

## 6.2 解析设备列表

假设所有注册的设备都存储在：

```cmake
LINK_CMD_REGISTERED_DEVICES
```

那么可以进行如下处理：

```cmake
# ALL 必须单独使用
if("ALL" IN_LIST _sdk_selected_devices)

    list(LENGTH _sdk_selected_devices _device_count)

    if(NOT _device_count EQUAL 1)
        message(FATAL_ERROR
            "[link_client_cmd_sdk] ALL 不允许与其他设备混用"
        )
    endif()

    set(_sdk_selected_devices
        ${LINK_CMD_REGISTERED_DEVICES}
    )

endif()

# 校验设备名称
foreach(_device IN LISTS _sdk_selected_devices)

    if(NOT _device IN_LIST LINK_CMD_REGISTERED_DEVICES)
        message(FATAL_ERROR
            "[link_client_cmd_sdk] 未知设备模块：${_device}"
        )
    endif()

endforeach()
```

---

## 6.3 初始化基础模块

```cmake
# 始终参与编译的基础模块
set(LINK_CLIENT_CMD_SDK_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/src/command.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/command_priv.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/parameters.c"
)

# 始终对外提供的公共头文件
set(LINK_CLIENT_CMD_SDK_PUBLIC_HEADERS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/command.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/device_spk.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/parameters.h"
)
```

`command_priv.h` 属于内部私有头文件，不放入公开头文件列表。

另外，我检查了当前的 `parameters.c`，里面确实存在：

```c
"set_temp"
"ac_set_temp"
"cct"
```

相关属性的默认范围处理。

它目前不需要直接调用对应设备的命令实现，所以第一阶段建议保留为基础模块，保持原有参数查询接口的兼容性。

但需要明确：即使裁剪掉灯光设备，`parameters.c` 仍保留色温默认值查询逻辑。若后续要求彻底消除这类业务信息，需要单独调整参数模块的职责，不建议与此次构建裁剪混在一起。

---

## 6.4 按需追加设备文件

```cmake
foreach(_device IN LISTS _sdk_selected_devices)

    # 追加设备源文件
    list(APPEND LINK_CLIENT_CMD_SDK_SOURCES
        ${LINK_CMD_DEVICE_${_device}_SOURCES}
    )

    # 追加公开头文件
    list(APPEND LINK_CLIENT_CMD_SDK_PUBLIC_HEADERS
        ${LINK_CMD_DEVICE_${_device}_HEADERS}
    )

    # 追加设备测试
    list(APPEND LINK_CLIENT_CMD_SDK_TEST_SOURCES
        ${LINK_CMD_DEVICE_${_device}_TESTS}
    )

endforeach()

# 避免重复添加文件
list(REMOVE_DUPLICATES LINK_CLIENT_CMD_SDK_SOURCES)
list(REMOVE_DUPLICATES LINK_CLIENT_CMD_SDK_PUBLIC_HEADERS)
list(REMOVE_DUPLICATES LINK_CLIENT_CMD_SDK_TEST_SOURCES)
```

注册阶段负责将文件名转换为实际的绝对路径。

假设用户选择：

```cmake
set(LINK_CMD_DEVICES fan air_condit)
```

解析后的数据相当于：

```cmake
LINK_CLIENT_CMD_SDK_SOURCES:
    command.c
    command_priv.c
    parameters.c
    fan.c
    air_condit.c
    air_condit_xlan.c

LINK_CLIENT_CMD_SDK_PUBLIC_HEADERS:
    command.h
    device_spk.h
    parameters.h
    fan.h
    air_condit.h

LINK_CLIENT_CMD_SDK_TEST_SOURCES:
    test_fan.c
    test_air_conditioner.c
```

这样就完成了设备筛选。

---

# 七、如何生成静态库与动态库

当前项目在 `CMakeLists.txt` 中已经采用了一个比较好的设计：

```cmake
add_library(link_client_cmd_sdk_objects OBJECT
    ${LINK_CLIENT_CMD_SDK_SOURCES}
)

add_library(link_client_cmd_sdk STATIC
    $<TARGET_OBJECTS:link_client_cmd_sdk_objects>
)

add_library(link_client_cmd_sdk_shared SHARED
    $<TARGET_OBJECTS:link_client_cmd_sdk_objects>
)
```

也就是说，静态库和动态库复用同一份目标文件。

这部分不需要重新设计。

我们只需要在创建 `link_client_cmd_sdk_objects` 之前，完成源文件筛选。

```text
       LINK_CMD_DEVICES
              |
              v
       筛选实际源文件
              |
              v
    link_client_cmd_sdk_objects
              |
       +------+------+
       |             |
       v             v
    静态库 .a      动态库 .so
```

这样可以保证：

- 静态库与动态库支持相同的设备。
- 不重复编译设备源码。
- 禁用的设备不会进入目标文件。
- 保持现有库名称与 CMake 目标名称不变。
- 保持现有版本号管理机制不变。

---

# 八、自动生成设备配置头文件

这是我比较建议增加的一项能力。

因为有些宿主项目不仅需要编译裁剪，还希望在自己的业务层知道当前 SDK 支持哪些设备。

例如，同一套 LVGL UI 源码，需要适配多个产品。

## 8.1 自动生成 `link_cmd_config.h`

假设配置：

```cmake
set(LINK_CMD_DEVICES
    fan
    air_condit
)
```

最终生成：

```c
#ifndef LINK_CLIENT_CMD_SDK_CONFIG_H
#define LINK_CLIENT_CMD_SDK_CONFIG_H

/**
 * @file link_cmd_config.h
 * @brief SDK 设备模块编译配置。
 *
 * 本文件由 CMake 自动生成，请勿手动修改。
 */

/** @brief 是否启用空调模块。 */
#define LINK_CMD_ENABLE_AIR_CONDIT 1

/** @brief 是否启用标准风扇模块。 */
#define LINK_CMD_ENABLE_FAN 1

/** @brief 是否启用红外风扇模块。 */
#define LINK_CMD_ENABLE_FAN_INFRARED 0

/** @brief 是否启用新风模块。 */
#define LINK_CMD_ENABLE_FRESH_AIR 0

/** @brief 是否启用地暖模块。 */
#define LINK_CMD_ENABLE_UNDERFLOOR_HEATING 0

/** @brief 是否启用 RGB 灯模块。 */
#define LINK_CMD_ENABLE_LIGHT_RGB 0

/** @brief 是否启用 RGBW 灯模块。 */
#define LINK_CMD_ENABLE_LIGHT_RGBW 0

/** @brief 是否启用音乐主机模块。 */
#define LINK_CMD_ENABLE_MUSIC_HOST 0

/* 其他设备宏同样由 CMake 自动生成。 */

#endif /* LINK_CLIENT_CMD_SDK_CONFIG_H */
```

所有注册过的设备都生成对应宏：

- `1`：当前 SDK 已启用。
- `0`：当前 SDK 未启用。

## 8.2 为什么不采用未启用就不定义宏的方式

建议统一生成 `0/1`，而不是只生成启用的宏。

使用时：

```c
#if LINK_CMD_ENABLE_FAN
    /* 风扇业务 */
#endif
```

而不是：

```c
#ifdef LINK_CMD_ENABLE_FAN
```

因为即使值为 `0`，`#ifdef` 仍然会判断为已定义。

同时建议宿主项目开启 `-Wundef`，方便发现配置宏拼写错误。

---

## 8.3 用户业务层如何使用

例如，你的智能家居中控屏项目可以这样写：

```c
#include "link_client_cmd_sdk/link_cmd_config.h"
#include "link_client_cmd_sdk/command.h"

#if LINK_CMD_ENABLE_FAN
#include "link_client_cmd_sdk/fan.h"
#endif

#if LINK_CMD_ENABLE_AIR_CONDIT
#include "link_client_cmd_sdk/air_condit.h"
#endif
```

业务实现：

```c
#if LINK_CMD_ENABLE_FAN

device_cmd_create_result_t business_fan_power(
    const struct DEVICE* device,
    bool enabled,
    device_cmd_t* command)
{
    return device_cmd_fan_power(device, enabled, command);
}

#endif
```

甚至 UI 页面注册也可以使用同一份能力配置：

```c
void device_page_register(void)
{
#if LINK_CMD_ENABLE_FAN
    register_fan_page();
#endif

#if LINK_CMD_ENABLE_AIR_CONDIT
    register_air_conditioner_page();
#endif

#if LINK_CMD_ENABLE_LIGHT_RGBW
    register_light_rgbw_page();
#endif
}
```

以上是宿主集成示例。

这样宿主可以根据 SDK 提供的能力决定是否编译相应业务和页面。当然，UI 是否启用也可以有自己的产品配置，不必强制与 SDK 完全一致。

---

## 8.4 SDK 内部是否也需要大量使用宏

**不需要。**

不推荐在每个设备文件中添加：

```c
#if LINK_CMD_ENABLE_FAN

/* 整个风扇实现 */

#endif
```

因为 CMake 已经决定了 `fan.c` 是否参与编译。

如果没有启用风扇：

```text
fan.c 根本不会交给编译器
```

不需要再使用条件编译重复控制。

这能够保持现有设备代码整洁，也符合我们之前确定的模块隔离原则。

---

# 九、头文件应该如何交付

这一部分是当前项目实施时需要重点注意的地方。

当前 SDK 默认将公开头文件复制到：

```text
link_client_cmd_sdk/include/link_client_cmd_sdk/
```

而且我检查了当前 `CMakeLists.txt` 第 78～93 行，配置阶段会清理并重新生成对应的公开头文件目录。

如果直接引入裁剪机制，又继续共用同一份交付目录，就可能出现以下情况。

```text
项目 A 配置：
    fan
    air_condit

项目 B 配置：
    light_rgbw
    light_rgb
```

项目 A 构建完成后：

```text
include/
    command.h
    fan.h
    air_condit.h
```

随后项目 B 使用同一个输出目录构建，可能将项目 A 的头文件清理掉，变成：

```text
include/
    command.h
    light_rgbw.h
    light_rgb.h
```

因此必须解决**不同设备配置之间的构建隔离**。

## 9.1 通过 `add_subdirectory()` 引入

建议使用各项目自己的构建目录。

```text
project_a/
+-- build/
    +-- sdk_dist/
        +-- link_client_cmd_sdk/
            |-- include/
            |   +-- link_client_cmd_sdk/
            |       |-- command.h
            |       |-- parameters.h
            |       |-- device_spk.h
            |       |-- link_cmd_config.h
            |       |-- fan.h
            |       +-- air_condit.h
            |
            |-- liblink_client_cmd_sdk.a
            +-- liblink_client_cmd_sdk.so
```

项目 B：

```text
project_b/
+-- build/
    +-- sdk_dist/
        +-- link_client_cmd_sdk/
            |-- include/
            |   +-- link_client_cmd_sdk/
            |       |-- command.h
            |       |-- parameters.h
            |       |-- device_spk.h
            |       |-- link_cmd_config.h
            |       |-- light_rgb.h
            |       +-- light_rgbw.h
            |
            |-- liblink_client_cmd_sdk.a
            +-- liblink_client_cmd_sdk.so
```

当前 SDK 在作为子项目构建时，已经默认将部分输出指向 `CMAKE_BINARY_DIR/sdk_dist`，这个思路可以继续保留。

## 9.2 SDK 独立编译交付

全量编译时，建议继续保留当前交付目录，兼容原有使用方式。

裁剪编译时，建议按配置名称或设备集合标识区分：

```text
dist/
|
|-- all/
|   |-- include/
|   |-- linux_ubuntu22.4_amd64/
|   +-- linux_chip_ssd202/
|
|-- fan_air_condit/
|   |-- include/
|   |-- linux_ubuntu22.4_amd64/
|   +-- linux_chip_ssd202/
|
+-- lighting/
    |-- include/
    |-- linux_ubuntu22.4_amd64/
    +-- linux_chip_ssd202/
```

对于设备数量较多的配置，可以使用排序后的设备列表计算短哈希，避免目录名称过长。

---

# 十、预编译库和源码引用有什么区别

这一点非常重要。

## 10.1 源码方式引入

```cmake
set(LINK_CMD_DEVICES fan air_condit)

add_subdirectory(modules/link_client_cmd_sdk)
```

用户能够自由决定启用哪些设备。

因为 SDK 是在用户项目的构建过程中编译的。

## 10.2 预编译静态库方式引入

```cmake
add_library(link_client_cmd_sdk STATIC IMPORTED)
```

此时用户拿到的已经是编译好的 `.a` 文件。

再写：

```cmake
set(LINK_CMD_DEVICES fan air_condit)
```

**不能重新裁剪已经生成的静态库。**

静态链接器通常只提取需要的目标文件，所以最终可执行程序未必包含全部设备代码，但这与真正控制 SDK 编译范围是两件事。

如果需要交付指定设备的静态库，就必须在生成静态库时完成配置。

## 10.3 预编译动态库方式引入

动态库同样需要提前裁剪。

```text
liblink_client_cmd_sdk.so
```

一旦生成，使用方不能通过简单设置 CMake 变量删除其中已经编译的设备模块。

因此必须保证：

> **交付给用户的库文件、公开头文件和 `link_cmd_config.h` 必须来自同一次设备配置。**

特别是不同设备集合的动态库即使版本号相同，也不能认为它们可以随意替换，否则可能出现缺失导出符号的问题。

---

# 十一、单元测试如何同步裁剪

当前项目 `tests/test_all.c` 中存在手动注册的测试入口，例如：

```c
int run_test_air_conditioner(void);
int run_test_fan(void);
int run_test_fan_infrared(void);
int run_test_light_rgb(void);
```

以及测试注册表：

```c
static const test_suite_registry_t g_suites[] = {
    {"air_conditioner", "Air Conditioner (Standard & XLAN)", run_test_air_conditioner},
    /* 其他设备 */
};
```

如果只裁剪 SDK 源文件，不处理这部分测试代码，那么汇总测试仍然会引用未启用设备的测试入口，最终产生链接错误。

这里有两种处理方式。

### 方式一：每个测试入口增加条件宏

```c
#if LINK_CMD_ENABLE_FAN
int run_test_fan(void);
#endif

#if LINK_CMD_ENABLE_AIR_CONDIT
int run_test_air_conditioner(void);
#endif
```

注册表也需要同步判断：

```c
static const test_suite_registry_t g_suites[] = {
#if LINK_CMD_ENABLE_FAN
    {"fan", "标准风扇", run_test_fan},
#endif

#if LINK_CMD_ENABLE_AIR_CONDIT
    {"air_conditioner", "空调", run_test_air_conditioner},
#endif
};
```

这种方式可以实现，但是每增加一个设备，都需要修改多个地方。

### 方式二：由 CMake 自动生成测试注册表（推荐）

设备注册时已经提供了：

```cmake
TESTS
    test_fan.c
```

那么 CMake 可以根据注册信息自动生成对应的测试入口声明和注册表。对于不符合统一命名规则的测试入口，可以在注册信息中显式指定。

例如，仅启用风扇与空调，自动生成：

```c
/** @brief 运行标准风扇测试。 */
int run_test_fan(void);

/** @brief 运行空调测试。 */
int run_test_air_conditioner(void);

static const test_suite_registry_t g_suites[] = {
    {"fan", "标准风扇", run_test_fan},
    {"air_conditioner", "空调", run_test_air_conditioner},
};
```

这样 `test_all.c` 只负责：

- 初始化测试环境。
- 解析用户的测试筛选参数。
- 遍历实际启用的测试。
- 输出测试结果。

不再需要手动维护所有设备的清单。

最终执行：

```bash
ctest --test-dir build/linux_ubuntu22.4_amd64
```

预期只有：

```text
test_all
test_fan
test_air_conditioner
```

共三个测试目标。

而全量构建时，仍然保留当前的 28 个测试目标。

---

# 十二、独立编译脚本如何支持

你当前项目已经有：

```bash
./script/build.sh all
./script/build.sh amd64
./script/build.sh ssd202
```

建议保持这些原有命令兼容，并增加可选参数 `--devices`。

### 全量编译

```bash
./script/build.sh all
```

### 仅编译风扇和空调

```bash
./script/build.sh amd64 --devices fan,air_condit
```

### SSD202 仅编译灯光设备

```bash
./script/build.sh ssd202 --devices light_rgb,light_rgbw,light_cct
```

### 同时编译两种架构的风扇与空调

```bash
./script/build.sh all --devices fan,air_condit
```

脚本内部将逗号分隔的参数转换为 CMake 列表：

```text
fan,air_condit
      |
      v
fan;air_condit
      |
      v
-DLINK_CMD_DEVICES="fan;air_condit"
```

这样对于不熟悉 CMake 的用户，也能直接使用构建脚本完成裁剪。

---

# 十三、编译时建议输出设备配置摘要

我建议在 CMake 配置阶段打印清晰的启用状态。

例如：

```text
============================================================
 Link Client Command SDK
============================================================
 SDK Version          : 1.0.1
 Platform             : linux_ubuntu22.4_amd64
 Device Mode          : SELECTED
 Registered Devices   : 27
 Enabled Devices      : 2
 Disabled Devices     : 25
 Static Library       : ON
 Shared Library       : ON
 Unit Tests           : ON
------------------------------------------------------------
 Enabled Device Modules:

 [ON] fan              标准风扇
 [ON] air_condit       空调

------------------------------------------------------------
 Core Sources         : 3
 Device Sources       : 3
 Total Sources        : 6
============================================================
```

以上是建议的输出效果。

对于嵌入式项目，这种信息很有用，可以直接从编译日志确认产品实际上启用了哪些模块。

---

# 十四、以后增加一个设备，需要修改哪些地方

例如后期 SDK 新增一个加湿器设备：

```text
src/humidifier.c
src/humidifier.h
tests/test_humidifier.c
```

只需要在设备注册表中新增：

```cmake
# 加湿器
link_cmd_register_device(humidifier
    DESCRIPTION "加湿器"
    SOURCES
        humidifier.c
    HEADERS
        humidifier.h
    TESTS
        test_humidifier.c
)
```

后续自动完成：

- 全量构建时自动启用加湿器。
- 支持用户单独选择加湿器。
- 自动复制公开头文件。
- 自动生成 `LINK_CMD_ENABLE_HUMIDIFIER`。
- 自动注册单元测试。
- 自动加入汇总测试。
- 自动加入设备配置摘要。

不需要再去修改：

```text
CMakeLists.txt
test_all.c
command_priv.c
command_priv.h
其他设备模块
```

当然，如果需要新增设备 SPK 等公共协议标识，则仍需按实际接口要求更新对应定义。

建议同时增加一个检查机制：当 `src/` 新增了设备源码，但是没有在注册表中登记时，配置阶段给出错误提示，避免全量编译时遗漏新设备。

---

# 十五、对现有 SDK 的影响

| 项目                  | 是否需要修改                 |
| --------------------- | ---------------------------- |
| 现有设备公共函数签名  | 不需要                       |
| 现有设备业务逻辑      | 原则上不需要                 |
| `command.c`           | 原则上不需要                 |
| `command_priv.c`      | 原则上不需要                 |
| `CMakeLists.txt`      | 需要                         |
| `CMakePresets.json`   | 按需调整                     |
| `script/build.sh`     | 需要                         |
| `tests/test_all.c`    | 需要                         |
| 各设备单元测试        | 原则上不需要，需检查独立依赖 |
| `README.md`           | 需要                         |
| `AGENTS.md`           | 需要                         |
| 现有 SDK 全量引用项目 | 无需修改                     |
| 新增裁剪项目          | 增加设备列表即可             |

---

# 十六、实施后需要验证哪些内容

不能仅仅验证编译通过，还需要确认设备确实没有被编译进去。

建议至少进行以下验证：

| 测试场景              | 预期结果                 |
| --------------------- | ------------------------ |
| 未配置设备列表        | 全部设备正常编译         |
| 显式设置 `ALL`        | 全部设备正常编译         |
| 仅启用 `fan`          | 只包含标准风扇和基础模块 |
| 启用 `fan;air_condit` | 只包含指定设备和基础模块 |
| 仅启用 `light_rgbw`   | 不依赖其他灯光设备实现   |
| 每个设备独立构建      | 全部能够独立编译和链接   |
| 重复设备名称          | 自动去重                 |
| 未知设备名称          | 配置阶段报错             |
| 空设备列表            | 配置阶段报错             |
| 全量切换到裁剪        | 不残留旧设备头文件       |
| 裁剪切换到全量        | 正常恢复全部设备         |
| 两个宿主项目分别构建  | 产物互不影响             |
| 静态库符号检查        | 不包含未启用设备的实现   |
| 动态库符号检查        | 不导出未启用设备的实现   |
| 全量单元测试          | 原有 28 项测试全部通过   |
| 裁剪单元测试          | 只运行已启用设备测试     |

尤其是**每个设备独立编译**这一项，能够反过来验证我们之前进行的设备隔离重构是否彻底。

如果某个设备单独编译时出现对其他设备的依赖，就能直接发现架构问题。

---

# 十七、我的最终建议

结合你当前的 SDK 定位，我建议第一版采用以下设计，不需要引入更复杂的插件机制或者运行时模块管理。

```text
+------------------------------------------+
|               用户配置                   |
|                                          |
|   LINK_CMD_DEVICES = fan;air_condit      |
+---------------------+--------------------+
                      |
                      v
+------------------------------------------+
|             设备注册与筛选               |
|                                          |
|   devices.cmake                          |
|   device_select.cmake                    |
+---------------------+--------------------+
                      |
                      v
+------------------------------------------+
|               统一构建结果               |
|                                          |
|   1. 实际参与编译的设备源码              |
|   2. 实际对外提供的设备头文件            |
|   3. 自动生成的设备能力配置头文件        |
|   4. 实际参与执行的设备单元测试          |
+---------------------+--------------------+
                      |
                      v
+------------------------------------------+
|                  SDK                     |
|                                          |
|   静态库 + 动态库 + 头文件 + 能力声明    |
+------------------------------------------+
```

最终确立以下规则：

1. **只使用 `LINK_CMD_DEVICES` 一个设备选择变量。**
2. 默认启用全部设备，兼容现有项目。
3. 所有设备通过统一注册表管理。
4. 使用 CMake 从源文件层面裁剪，不在设备 `.c` 中增加大量条件编译。
5. 自动生成 `link_cmd_config.h`，供宿主查询编译能力。
6. 静态库、动态库、公开头文件、单元测试使用同一份设备配置。
7. 不同项目、不同设备配置的构建产物相互隔离。
8. 新增设备只需要实现设备代码、测试代码并登记注册表。
9. 未注册设备、无效配置直接在 CMake 阶段报错。
10. 将上述规范同步写入 `README.md` 和 `AGENTS.md`，约束后续 AI 开发。

对于 SDK 的使用者，最终只需要关心这一段：

```cmake
set(LINK_CMD_DEVICES
    fan
    air_condit
)

add_subdirectory(modules/link_client_cmd_sdk)

target_link_libraries(my_app PRIVATE
    modules::link_client_cmd_sdk
)
```

**复杂性由 SDK 内部承担，使用者只负责选择需要的设备。**

本次仅进行了方案分析和现有代码检查，尚未修改任何文件。

---

# 十八、方案 B 扩展：借鉴 STB 的白名单与黑名单

> 本节为后续补充的设计提案，尚未实施。前文保留原始讨论，下面说明如何在同一套设备注册表上支持两种选择方式。

[图片库的 stb_impl.c](examples/image/stb_impl.c) 用 `STBI_ONLY_JPEG` 和 `STBI_ONLY_PNG` 指定要保留的解码格式，也用 `STBI_NO_HDR` 等宏明确禁用功能。Link SDK 可以借鉴这种选择方式：**需要的设备少，就列出要保留的；只想去掉少数设备，就列出要排除的。**

与 STB 单头文件库不同，Link SDK 的设备实现分布在独立的 `.c` 文件中。因此由 CMake 筛选源文件，不必在每个设备实现外再包一层 `#if`。

## 18.1 两种模式如何选择

| 模式                      | 适用场景                     | SDK 新增设备后，重新构建时的行为     |
| ------------------------- | ---------------------------- | ------------------------------------ |
| 默认全量                  | 需要支持所有设备的产品       | 自动启用新设备                       |
| 白名单 `LINK_CMD_ONLY`    | 功能固定、固件体积受限的产品 | 新设备默认不启用，除非主动加入列表   |
| 黑名单 `LINK_CMD_EXCLUDE` | 支持绝大多数设备的中控屏     | 新设备默认启用，除非主动加入排除列表 |

**选择时不仅要看哪份列表更短，还要看升级后是否希望自动接入新设备。** 例如，只支持风扇和空调的面板适合白名单；希望持续支持新品类、但不需要音乐主机和红外风扇的中控屏适合黑名单。

### 白名单：只编译标准风扇和空调

```cmake
set(LINK_CMD_ONLY
    fan
    air_condit
)

add_subdirectory(modules/link_client_cmd_sdk)
```

这与前文 `set(LINK_CMD_DEVICES fan air_condit)` 的选择结果相同。基础模块始终保留，`fan` 不包含 `fan_infrared`。

### 黑名单：只排除音乐主机和红外风扇

```cmake
set(LINK_CMD_EXCLUDE
    music_host
    fan_infrared
)

add_subdirectory(modules/link_client_cmd_sdk)
```

以当前 27 个可选模块为例，选择结果为其余 25 个模块。使用者不需要逐一列出这 25 个名称。两个示例互为替代，不应同时配置。

## 18.2 与原方案的关系及校验规则

原方案的 `LINK_CMD_DEVICES` 列表已经具备白名单语义，真正新增的能力是**按排除列表选择设备**。若采用本节命名，建议用 `LINK_CMD_ONLY` 替代原提案中的 `LINK_CMD_DEVICES`，不要同时维护两个含义相同的白名单入口。若保留原变量名，则只需新增 `LINK_CMD_EXCLUDE`。

- 两个入口都未设置时，保持默认全量构建。
- 白名单和黑名单互斥，同时设置时在 CMake 配置阶段报错，不按先后顺序覆盖。
- 对列表去重并校验模块名。未知名称、显式空列表均报错，避免拼写错误或空变量导致意外全量构建。
- 基础模块不参与设备筛选。若排除结果为空，按前文第一版不支持仅构建基础模块的约定报错。
- 若保留前文的 `ALL`，只允许它单独用于白名单，表示全量。切换模式时应清除旧的 CMake 缓存变量，或使用独立构建目录。

## 18.3 两种输入，共用一份编译结果

```text
   默认全量          LINK_CMD_ONLY          LINK_CMD_EXCLUDE
      |                   |                        |
   全部设备           指定设备             全部设备减去排除项
      |                   |                        |
      +-------------------+------------------------+
                          |
                          v
                  最终启用设备清单
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
     静态库与动态库   公开头文件与能力宏   单项与汇总测试
```

`LINK_CMD_ONLY` 和 `LINK_CMD_EXCLUDE` 是构建输入；`link_cmd_config.h` 是根据最终清单生成的能力声明。宿主不需要知道构建者选择了哪种模式，只需读取结果。例如，上述黑名单配置应生成以下宏：

```c
#define LINK_CMD_ENABLE_FAN           1
#define LINK_CMD_ENABLE_AIR_CONDIT    1
#define LINK_CMD_ENABLE_MUSIC_HOST    0
#define LINK_CMD_ENABLE_FAN_INFRARED  0
```

验证时可用白名单选中两个设备，再用黑名单排除其余设备。两次构建的设备源码清单、公开头文件、能力宏、设备符号和测试清单应一致。随后在测试注册表中增加一个设备，确认白名单不会自动启用它，而黑名单会。
