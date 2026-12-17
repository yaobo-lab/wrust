**用户**

对我目前 就是有
pkg/
|
|-- link_client_cmd_sdk/
|-- image/
|-- pkg_logger/
|-- http_client/
|-- mqtt_client/
+-- 其他公共组件/

说说

cmake/
+-- features.cmake

这种方式 具体展开来说

**AI**

既然你目前已经有多个独立的 C 语言公共组件库，那么我认为你的需求已经不应该局限于 `link_client_cmd_sdk` 的设备裁剪了。

**应该从整个 `pkg/` 公共组件体系出发，设计一套统一的 CMake Features 管理机制。**

以后无论是图片库、日志库、HTTP 库、MQTT 库，还是新增加的其他组件，都采用相同的特性注册、开启、关闭方式。

类似于 Rust 的 Cargo Features，但是不需要引入任何第三方工具，直接基于 CMake 实现。

---

# 一、最终希望达到什么效果

先不看内部如何实现，先看用户使用起来是什么样的。

假设你的项目结构如下：

```text
code/
|
|-- pkg/
|   |-- cmake/
|   |   +-- features.cmake
|   |
|   |-- link_client_cmd_sdk/
|   |-- image/
|   |-- pkg_logger/
|   |-- http_client/
|   +-- mqtt_client/
|
|-- project_a/
|-- project_b/
+-- project_c/
```

## 1. 项目 A：智能家居小型控制面板

只需要：

- 风扇、空调控制。
- JPEG、PNG 图片解码和缩放。
- 控制台日志。
- HTTP GET、POST。
- MQTT 基础发布和订阅。

用户只需要在自己的 `CMakeLists.txt` 中配置：

```cmake
cmake_minimum_required(VERSION 3.16)

project(project_a LANGUAGES C)

set(PKG_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/../pkg")

# Link 设备指令库
set(LINK_CMD_FEATURES
    fan
    air_condit
)

# 图片处理库
set(IMAGE_FEATURES
    jpeg
    png
    resize
)

# 日志库
set(LOGGER_FEATURES
    console
)

# HTTP 客户端
set(HTTP_CLIENT_FEATURES
    get
    post
)

# MQTT 客户端
set(MQTT_CLIENT_FEATURES
    publish
    subscribe
)

# 引入公共组件
add_subdirectory("${PKG_ROOT}/pkg_logger" pkg_logger)
add_subdirectory("${PKG_ROOT}/image" image)
add_subdirectory("${PKG_ROOT}/http_client" http_client)
add_subdirectory("${PKG_ROOT}/mqtt_client" mqtt_client)
add_subdirectory("${PKG_ROOT}/link_client_cmd_sdk" link_client_cmd_sdk)

add_executable(project_a main.c)

target_link_libraries(project_a PRIVATE
    modules::pkg_logger
    modules::image
    modules::http_client
    modules::mqtt_client
    modules::link_client_cmd_sdk
)
```

这里的其他组件特性名称和目标名称是建议的统一接口，尚未核对这些独立仓库的实际实现。

但最终目标就是这样的使用体验。

**用户只关心自己需要什么功能，不需要关心各个库内部如何裁剪。**

---

## 2. 项目 B：功能齐全的智能中控屏

需要所有设备，但不需要音乐主机和红外风扇。

图片库全部开启，日志只需要控制台和文件输出。

```cmake
# 关闭不需要的设备
set(LINK_CMD_EXCLUDE
    music_host
    fan_infrared
)

# 图片功能全部开启
set(IMAGE_FEATURES ALL)

# 日志输出方式
set(LOGGER_FEATURES
    console
    file
)
```

其他组件不指定，使用各自默认配置。

---

## 3. 项目 C：使用全部默认功能

```cmake
add_subdirectory("${PKG_ROOT}/pkg_logger" pkg_logger)
add_subdirectory("${PKG_ROOT}/image" image)
add_subdirectory("${PKG_ROOT}/http_client" http_client)
add_subdirectory("${PKG_ROOT}/mqtt_client" mqtt_client)
add_subdirectory("${PKG_ROOT}/link_client_cmd_sdk" link_client_cmd_sdk)
```

不需要配置任何特性。

保持对原有项目的兼容性。

---

# 二、整体架构应该如何设计

我建议将整个体系划分为三层。

```text
+------------------------------------------------------+
|               第一层：用户项目                       |
|                                                      |
|  LINK_CMD_FEATURES     fan air_condit                 |
|  IMAGE_FEATURES        jpeg png resize                |
|  LOGGER_FEATURES       console file                   |
|  HTTP_CLIENT_FEATURES  get post                       |
|  MQTT_CLIENT_FEATURES  publish subscribe              |
+--------------------------+---------------------------+
                           |
                           v
+------------------------------------------------------+
|            第二层：通用 Features 管理层              |
|                                                      |
|                 cmake/features.cmake                 |
|                                                      |
|  1. 特性注册                                         |
|  2. 默认特性管理                                     |
|  3. 白名单解析                                       |
|  4. 黑名单解析                                       |
|  5. 特性名称校验                                     |
|  6. 重复特性处理                                     |
|  7. 组合特性展开                                     |
|  8. 特性状态查询                                     |
|  9. 自动生成特性声明头文件                           |
| 10. 输出配置摘要                                     |
+--------------------------+---------------------------+
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
+----------------+ +----------------+ +----------------+
| Link 指令库    | | 图片处理库     | | 日志库         |
|                | |                | |                |
| 设备模块裁剪   | | STB 宏配置     | | 日志后端裁剪   |
| 源文件筛选     | | 格式控制       | | 文件输出       |
| 头文件筛选     | | 缩放控制       | | 控制台输出     |
| 测试筛选       | | 编码控制       | | 网络输出       |
+----------------+ +----------------+ +----------------+
          |                |                |
          v                v                v
+------------------------------------------------------+
|                第三层：最终交付物                    |
|                                                      |
|  liblink_client_cmd_sdk.a                            |
|  libimage.a                                          |
|  libpkg_logger.a                                     |
|  libhttp_client.a                                    |
|  libmqtt_client.a                                    |
|                                                      |
|  link_cmd_features.h                                 |
|  image_features.h                                    |
|  logger_features.h                                   |
|  http_client_features.h                              |
|  mqtt_client_features.h                              |
+------------------------------------------------------+
```

这里最重要的一点是：

**`features.cmake` 不应该理解任何具体组件的业务含义。**

它不应该知道：

- `fan` 是风扇。
- `jpeg` 是图片格式。
- `console` 是控制台日志。
- `mqtt` 是什么协议。

它只需要知道这些是一个个可以开启或者关闭的特性。

这一点与你之前要求的 `command_priv.c` 职责隔离原则完全一致。

---

# 三、建议的仓库目录结构

```text
pkg/
|
|-- cmake/
|   |-- features.cmake
|   +-- README.md
|
|-- link_client_cmd_sdk/
|   |-- CMakeLists.txt
|   |-- cmake/
|   |   +-- features.cmake
|   |-- src/
|   |   |-- command.c
|   |   |-- command.h
|   |   |-- fan.c
|   |   |-- fan.h
|   |   +-- ...
|   +-- tests/
|
|-- image/
|   |-- CMakeLists.txt
|   |-- cmake/
|   |   +-- features.cmake
|   |-- stb_impl.c
|   |-- stbtiny_img.c
|   +-- stbtiny_img.h
|
|-- pkg_logger/
|   |-- CMakeLists.txt
|   |-- cmake/
|   |   +-- features.cmake
|   +-- src/
|
|-- http_client/
|   |-- CMakeLists.txt
|   |-- cmake/
|   |   +-- features.cmake
|   +-- src/
|
+-- mqtt_client/
    |-- CMakeLists.txt
    |-- cmake/
    |   +-- features.cmake
    +-- src/
```

这里有两个不同层次的 `features.cmake`。

为了避免混淆，我更建议将其命名区分开：

```text
pkg/
|
|-- cmake/
|   +-- pkg_features.cmake          # 通用特性管理引擎
|
|-- link_client_cmd_sdk/
|   +-- cmake/
|       +-- features.cmake          # Link SDK 特性注册表
|
|-- image/
|   +-- cmake/
|       +-- features.cmake          # 图片库特性注册表
|
+-- pkg_logger/
    +-- cmake/
        +-- features.cmake          # 日志库特性注册表
```

职责划分：

| 文件 | 职责 |
|---|---|
| `pkg/cmake/pkg_features.cmake` | 实现通用特性管理机制 |
| `link_client_cmd_sdk/cmake/features.cmake` | 声明 Link SDK 支持的特性 |
| `image/cmake/features.cmake` | 声明图片库支持的特性 |
| `pkg_logger/cmake/features.cmake` | 声明日志库支持的特性 |
| 各组件 `CMakeLists.txt` | 根据特性状态决定具体如何构建 |

---

# 四、通用的 pkg_features.cmake 应该提供哪些接口

我建议设计成类似一个小型的 CMake SDK。

对外提供以下函数：

| 函数 | 作用 | 必要性 |
|---|---|---|
| `pkg_features_init()` | 初始化组件特性管理 | 必须 |
| `pkg_feature()` | 注册单个特性 | 必须 |
| `pkg_feature_group()` | 注册组合特性 | 推荐 |
| `pkg_features_resolve()` | 解析用户配置 | 必须 |
| `pkg_feature_enabled()` | 查询特性是否开启 | 必须 |
| `pkg_features_get()` | 获取所有已启用特性 | 必须 |
| `pkg_features_generate_header()` | 自动生成特性声明头文件 | 推荐 |
| `pkg_features_print()` | 输出当前配置摘要 | 推荐 |

这些函数只需要实现一次。

以后所有组件统一调用。

---

# 五、以 Link SDK 为例，如何接入

## 5.1 定义组件特性

文件：

```text
link_client_cmd_sdk/cmake/features.cmake
```

内容可以简化到：

```cmake
# 初始化 Link SDK 特性管理
pkg_features_init(LINK_CMD
    DEFAULT ALL
)

# 环境电器
pkg_feature(LINK_CMD air_condit)
pkg_feature(LINK_CMD fan)
pkg_feature(LINK_CMD fan_infrared)
pkg_feature(LINK_CMD fresh_air)
pkg_feature(LINK_CMD underfloor_heating)

# 窗帘
pkg_feature(LINK_CMD curtain_dream)
pkg_feature(LINK_CMD curtain_roller)
pkg_feature(LINK_CMD curtain_shades)
pkg_feature(LINK_CMD curtain_trietex)

# 灯光
pkg_feature(LINK_CMD light_switch)
pkg_feature(LINK_CMD light_dimming)
pkg_feature(LINK_CMD light_cct)
pkg_feature(LINK_CMD light_rgb)
pkg_feature(LINK_CMD light_rgbw)
pkg_feature(LINK_CMD light_rgbcw)
pkg_feature(LINK_CMD light_rgbwaf)
pkg_feature(LINK_CMD light_group)

# 开关
pkg_feature(LINK_CMD switch_gener)
pkg_feature(LINK_CMD switch_socket)
pkg_feature(LINK_CMD switch_panel_socket)
pkg_feature(LINK_CMD switch_curtain)
pkg_feature(LINK_CMD switch_door)
pkg_feature(LINK_CMD switch_rollerdoor)
pkg_feature(LINK_CMD switch_screen)
pkg_feature(LINK_CMD switch_smartglass)

# 影音
pkg_feature(LINK_CMD music_host)

# 组控
pkg_feature(LINK_CMD group_control)

# 解析用户传入的特性配置
pkg_features_resolve(LINK_CMD)
```

每一个特性仅需要一行代码。

不需要再为每个设备写：

```cmake
option(...)
if(...)
endif()
```

## 5.2 注册组合特性

我们还可以在 `pkg_features_resolve()` 之前增加：

```cmake
# 灯光设备集合
pkg_feature_group(LINK_CMD lighting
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
pkg_feature_group(LINK_CMD hvac
    air_condit
    fan
    fan_infrared
    fresh_air
    underfloor_heating
)

# 窗帘设备集合
pkg_feature_group(LINK_CMD curtain
    curtain_dream
    curtain_roller
    curtain_shades
    curtain_trietex
)

# 开关设备集合
pkg_feature_group(LINK_CMD switches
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

用户便可以这样配置：

```cmake
set(LINK_CMD_FEATURES
    lighting
    fan
)
```

自动展开成：

```text
lighting
|
|-- light_switch
|-- light_dimming
|-- light_cct
|-- light_rgb
|-- light_rgbw
|-- light_rgbcw
|-- light_rgbwaf
+-- light_group

fan
```

一共开启九个设备模块。

如果用户这样写：

```cmake
set(LINK_CMD_FEATURES
    lighting
    light_rgb
    fan
    fan
)
```

通用特性管理层自动去重。

最终仍然只开启九个模块。

---

## 5.3 在 SDK 中获取开启的特性

`link_client_cmd_sdk/CMakeLists.txt`：

```cmake
# 引入通用特性管理模块
include("${CMAKE_CURRENT_SOURCE_DIR}/../cmake/pkg_features.cmake")

# 加载当前 SDK 的特性注册表
include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/features.cmake")

# 获取启用的设备模块
pkg_features_get(LINK_CMD enabled_devices)
```

假设用户配置：

```cmake
set(LINK_CMD_FEATURES fan air_condit)
```

那么 `enabled_devices` 的内容就是：

```cmake
fan;air_condit
```

接下来就可以根据这个列表收集源文件。

```cmake
# 公共基础模块
set(SDK_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/src/command.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/command_priv.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/parameters.c"
)

# 公共头文件
set(SDK_HEADERS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/command.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/device_spk.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/parameters.h"
)

# 根据特性选择设备文件
foreach(device IN LISTS enabled_devices)

    list(APPEND SDK_SOURCES
        "${CMAKE_CURRENT_SOURCE_DIR}/src/${device}.c"
    )

    list(APPEND SDK_HEADERS
        "${CMAKE_CURRENT_SOURCE_DIR}/src/${device}.h"
    )

endforeach()
```

对于特殊模块：

```cmake
# 空调还需要青鸾 XLAN 协议实现
if("air_condit" IN_LIST enabled_devices)
    list(APPEND SDK_SOURCES
        "${CMAKE_CURRENT_SOURCE_DIR}/src/air_condit_xlan.c"
    )
endif()
```

然后继续使用你原来的构建方式：

```cmake
add_library(link_client_cmd_sdk_objects OBJECT
    ${SDK_SOURCES}
)

add_library(link_client_cmd_sdk STATIC
    $<TARGET_OBJECTS:link_client_cmd_sdk_objects>
)

add_library(link_client_cmd_sdk_shared SHARED
    $<TARGET_OBJECTS:link_client_cmd_sdk_objects>
)
```

整个 SDK 不需要在 C 源码中添加大量条件编译。

实际实施时，特殊设备的源码、头文件和测试映射建议也放入组件自己的注册表，避免分散维护。

---

# 六、以图片库为例，如何接入

这个例子比较重要，因为图片库与你的 Link SDK 实现方式不同。

Link SDK 是通过不同 `.c` 文件实现不同功能。

而你的图片库主要是通过 STB 的宏定义实现功能裁剪。

**通用 Features 管理层必须同时支持这两种场景，而且不需要知道底层是如何实现的。**

## 6.1 图片库注册特性

`image/cmake/features.cmake`：

```cmake
pkg_features_init(IMAGE
    DEFAULT jpeg png resize write
)

# 图片解码格式
pkg_feature(IMAGE jpeg)
pkg_feature(IMAGE png)
pkg_feature(IMAGE bmp)
pkg_feature(IMAGE gif)

# 图片处理能力
pkg_feature(IMAGE resize)
pkg_feature(IMAGE write)

# 硬件加速
pkg_feature(IMAGE neon)

# 组合特性
pkg_feature_group(IMAGE decode
    jpeg
    png
    bmp
    gif
)

pkg_feature_group(IMAGE basic
    jpeg
    png
    resize
)

pkg_features_resolve(IMAGE)
```

注意这里与 Link SDK 的区别。

Link SDK：

```cmake
pkg_features_init(LINK_CMD
    DEFAULT ALL
)
```

图片库：

```cmake
pkg_features_init(IMAGE
    DEFAULT jpeg png resize write
)
```

每个库都可以决定自己的默认特性。

不要求所有组件默认全部开启。

---

## 6.2 图片库根据特性生成 STB 宏

`image/CMakeLists.txt`：

```cmake
include("${CMAKE_CURRENT_SOURCE_DIR}/../cmake/pkg_features.cmake")
include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/features.cmake")

add_library(stbtiny_img STATIC
    stb_impl.c
    stbtiny_img.c
)

pkg_feature_enabled(IMAGE jpeg enable_jpeg)
pkg_feature_enabled(IMAGE png enable_png)
pkg_feature_enabled(IMAGE bmp enable_bmp)
pkg_feature_enabled(IMAGE gif enable_gif)

if(enable_jpeg)
    target_compile_definitions(stbtiny_img PRIVATE
        STBI_ONLY_JPEG
    )
endif()

if(enable_png)
    target_compile_definitions(stbtiny_img PRIVATE
        STBI_ONLY_PNG
    )
endif()

if(enable_bmp)
    target_compile_definitions(stbtiny_img PRIVATE
        STBI_ONLY_BMP
    )
endif()

if(enable_gif)
    target_compile_definitions(stbtiny_img PRIVATE
        STBI_ONLY_GIF
    )
endif()
```

实际上，这里还可以进一步简化。

```cmake
foreach(format IN ITEMS jpeg png bmp gif)

    pkg_feature_enabled(IMAGE ${format} enabled)

    if(enabled)
        string(TOUPPER "${format}" format_upper)

        target_compile_definitions(stbtiny_img PRIVATE
            "STBI_ONLY_${format_upper}"
        )
    endif()

endforeach()
```

这样用户只要：

```cmake
set(IMAGE_FEATURES jpeg png)
```

就自动转换为：

```c
#define STBI_ONLY_JPEG
#define STBI_ONLY_PNG
```

当然，你目前图片库中写死的白名单宏需要同步调整，避免与 CMake 配置冲突。`stbtiny_img.c` 对缩放、写入功能的调用也需要同步处理，不能只关闭底层实现而保留对它们的引用。

还需要注意：如果一个解码格式都没有开启，不能简单地不传任何 `STBI_ONLY_*` 宏，否则 STB 可能重新默认开启其他格式。此时应由图片库自身校验配置或显式关闭解码实现。

---

## 6.3 控制图片缩放与写入

例如将 `stb_impl.c` 中的实现改成：

```c
#include "image_features.h"

#define STB_IMAGE_IMPLEMENTATION
#include "stb_image.h"

#if IMAGE_ENABLE_RESIZE

#define STB_IMAGE_RESIZE_IMPLEMENTATION
#include "stb_image_resize2.h"

#endif

#if IMAGE_ENABLE_WRITE

#define STB_IMAGE_WRITE_IMPLEMENTATION
#include "stb_image_write.h"

#endif
```

此时：

```cmake
set(IMAGE_FEATURES jpeg png resize)
```

那么：

```text
image
|
|-- JPEG 解码       [开启]
|-- PNG 解码        [开启]
|-- BMP 解码        [关闭]
|-- GIF 解码        [关闭]
|-- 图片缩放        [开启]
|-- 图片写入        [关闭]
+-- NEON 加速       [关闭]
```

对于 NEON 这类硬件相关能力，还需要由组件判断目标架构和工具链是否支持，不应仅根据用户开启特性就盲目添加编译参数。

---

# 七、以日志库为例，如何接入

假设你的日志库支持：

- 控制台输出。
- 文件输出。
- 网络输出。
- 异步输出。
- 日志轮转。

可以定义：

`pkg_logger/cmake/features.cmake`：

```cmake
pkg_features_init(LOGGER
    DEFAULT console file
)

pkg_feature(LOGGER console)
pkg_feature(LOGGER file)
pkg_feature(LOGGER network)
pkg_feature(LOGGER async)
pkg_feature(LOGGER rotate)

pkg_features_resolve(LOGGER)
```

在日志库内部：

```cmake
pkg_feature_enabled(LOGGER file enable_file)

if(enable_file)
    target_sources(pkg_logger PRIVATE
        src/logger_file.c
    )
endif()

pkg_feature_enabled(LOGGER network enable_network)

if(enable_network)
    target_sources(pkg_logger PRIVATE
        src/logger_network.c
    )
endif()
```

用户项目：

```cmake
set(LOGGER_FEATURES
    console
)
```

那么文件日志、网络日志等未选择的实现就不参与编译。

但是假设日志轮转必须依赖文件输出：

```text
rotate
   |
   v
 file
```

可以由日志库自己做校验：

```cmake
pkg_feature_enabled(LOGGER rotate enable_rotate)
pkg_feature_enabled(LOGGER file enable_file)

if(enable_rotate AND NOT enable_file)
    message(FATAL_ERROR
        "日志轮转功能必须启用文件日志功能"
    )
endif()
```

这里我建议第一版不要将所有依赖逻辑都放入通用 Features 模块。

因为不同组件的依赖关系不同，应该由对应组件自己决定。

---

# 八、通用 pkg_features.cmake 的内部应该如何实现

前面都是使用方式，现在详细说一下这个公共文件。

我建议它第一版只做以下事情：

```text
pkg_features.cmake
|
|-- pkg_features_init()
|   +-- 初始化组件和默认特性
|
|-- pkg_feature()
|   +-- 注册单个特性
|
|-- pkg_feature_group()
|   +-- 注册特性组
|
|-- pkg_features_resolve()
|   +-- 解析用户白名单、黑名单及默认配置
|
|-- pkg_feature_enabled()
|   +-- 查询某个特性是否启用
|
|-- pkg_features_get()
|   +-- 获取全部启用特性
|
|-- pkg_features_generate_header()
|   +-- 生成 C 语言配置头文件
|
+-- pkg_features_print()
    +-- 输出特性摘要
```

下面给出一个关键实现原型，用于说明这种机制如何落地。

## 8.1 为什么需要组件前缀

假设存在：

```cmake
pkg_feature(IMAGE file)
pkg_feature(LOGGER file)
pkg_feature(HTTP_CLIENT file)
```

三个组件都可能有一个叫 `file` 的特性。

因此必须通过组件前缀隔离。

内部存储可以使用 CMake 的 `GLOBAL PROPERTY`。

例如：

```cmake
set_property(GLOBAL PROPERTY
    PKG_FEATURES_IMAGE_REGISTERED
    "jpeg;png;resize"
)

set_property(GLOBAL PROPERTY
    PKG_FEATURES_LOGGER_REGISTERED
    "console;file;network"
)
```

这样不同组件之间不会因为特性名称相同而冲突。

使用普通 CMake 函数局部变量也可以实现，但使用带有组件前缀的属性，跨目录查询和封装会比较方便。

---

## 8.2 初始化函数

```cmake
include_guard(GLOBAL)

function(pkg_features_init prefix)

    cmake_parse_arguments(
        ARG
        ""
        ""
        "DEFAULT"
        ${ARGN}
    )

    set_property(GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_REGISTERED"
        ""
    )

    set_property(GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_DEFAULT"
        "${ARG_DEFAULT}"
    )

    set_property(GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_ENABLED"
        ""
    )

endfunction()
```

调用：

```cmake
pkg_features_init(LINK_CMD DEFAULT ALL)
```

作用：

```text
组件名称：LINK_CMD
默认特性：ALL
已注册特性：空
已开启特性：空
```

正式实现时还应检查同一个前缀是否重复初始化，避免其他组件不小心覆盖已经注册的信息。

---

## 8.3 特性注册函数

```cmake
function(pkg_feature prefix name)

    get_property(
        registered
        GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_REGISTERED"
    )

    if(name IN_LIST registered)
        message(FATAL_ERROR
            "[${prefix}] 重复注册特性：${name}"
        )
    endif()

    set_property(
        GLOBAL APPEND PROPERTY
        "PKG_FEATURES_${prefix}_REGISTERED"
        "${name}"
    )

endfunction()
```

调用：

```cmake
pkg_feature(LINK_CMD fan)
pkg_feature(LINK_CMD air_condit)
```

内部就会记录：

```text
PKG_FEATURES_LINK_CMD_REGISTERED
    fan
    air_condit
```

---

## 8.4 解析用户配置

下面是基础版本，暂时不包含组合特性展开等完整校验：

```cmake
function(pkg_features_resolve prefix)

    get_property(
        registered
        GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_REGISTERED"
    )

    get_property(
        defaults
        GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_DEFAULT"
    )

    # 白名单和黑名单不允许同时配置
    if(DEFINED ${prefix}_FEATURES AND
       DEFINED ${prefix}_EXCLUDE)

        message(FATAL_ERROR
            "[${prefix}] FEATURES 与 EXCLUDE 不允许同时配置"
        )

    endif()

    # 用户指定白名单
    if(DEFINED ${prefix}_FEATURES)

        set(enabled "${${prefix}_FEATURES}")

    # 用户未指定时使用组件默认配置
    else()

        set(enabled "${defaults}")

    endif()

    # 展开全部特性
    if("${enabled}" STREQUAL "ALL")
        set(enabled "${registered}")
    endif()

    # 校验白名单
    foreach(feature IN LISTS enabled)

        if(NOT feature IN_LIST registered)

            message(FATAL_ERROR
                "[${prefix}] 未知特性：${feature}"
            )

        endif()

    endforeach()

    # 处理黑名单
    if(DEFINED ${prefix}_EXCLUDE)

        foreach(feature IN LISTS ${prefix}_EXCLUDE)

            if(NOT feature IN_LIST registered)

                message(FATAL_ERROR
                    "[${prefix}] 未知排除特性：${feature}"
                )

            endif()

            list(REMOVE_ITEM enabled "${feature}")

        endforeach()

    endif()

    list(REMOVE_DUPLICATES enabled)

    set_property(
        GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_ENABLED"
        "${enabled}"
    )

endfunction()
```

这里有一个值得强调的规则：

**黑名单建议从组件默认集合中排除，而不是一定从所有已注册特性中排除。**

例如图片库默认：

```cmake
DEFAULT jpeg png resize write
```

如果用户配置：

```cmake
set(IMAGE_EXCLUDE write)
```

最终应该是：

```text
jpeg
png
resize
```

而不是自动开启原本没有启用的：

```text
bmp
gif
neon
```

这种设计更加符合用户预期，也避免意外启用实验性功能或者不适合当前硬件的功能。

Link SDK 因为默认是 `ALL`，所以其黑名单行为与我们之前讨论的方案 B 一致。

---

## 8.5 查询某一个特性

```cmake
function(pkg_feature_enabled prefix name output)

    get_property(
        enabled
        GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_ENABLED"
    )

    if(name IN_LIST enabled)
        set(${output} ON PARENT_SCOPE)
    else()
        set(${output} OFF PARENT_SCOPE)
    endif()

endfunction()
```

使用：

```cmake
pkg_feature_enabled(LINK_CMD fan enabled)

if(enabled)
    message(STATUS "标准风扇已启用")
endif()
```

或者：

```cmake
pkg_feature_enabled(IMAGE jpeg enabled)

if(enabled)
    target_compile_definitions(stbtiny_img PRIVATE
        STBI_ONLY_JPEG
    )
endif()
```

---

## 8.6 获取全部启用特性

```cmake
function(pkg_features_get prefix output)

    get_property(
        enabled
        GLOBAL PROPERTY
        "PKG_FEATURES_${prefix}_ENABLED"
    )

    set(${output} "${enabled}" PARENT_SCOPE)

endfunction()
```

使用：

```cmake
pkg_features_get(LINK_CMD enabled_devices)
```

返回：

```text
fan;air_condit
```

---

## 8.7 自动生成特性头文件

每个组件都可以生成独立的能力声明头文件。

例如：

```cmake
pkg_features_generate_header(
    LINK_CMD
    "${CMAKE_CURRENT_BINARY_DIR}/include/link_cmd_features.h"
)
```

生成：

```c
#ifndef LINK_CMD_FEATURES_H
#define LINK_CMD_FEATURES_H

/** @brief 当前 SDK 是否支持标准风扇。 */
#define LINK_CMD_ENABLE_FAN 1

/** @brief 当前 SDK 是否支持空调。 */
#define LINK_CMD_ENABLE_AIR_CONDIT 1

/** @brief 当前 SDK 是否支持 RGB 灯。 */
#define LINK_CMD_ENABLE_LIGHT_RGB 0

#endif /* LINK_CMD_FEATURES_H */
```

图片库：

```cmake
pkg_features_generate_header(
    IMAGE
    "${CMAKE_CURRENT_BINARY_DIR}/include/image_features.h"
)
```

生成：

```c
#ifndef IMAGE_FEATURES_H
#define IMAGE_FEATURES_H

#define IMAGE_ENABLE_JPEG    1
#define IMAGE_ENABLE_PNG     1
#define IMAGE_ENABLE_RESIZE  1
#define IMAGE_ENABLE_WRITE   0

#endif /* IMAGE_FEATURES_H */
```

如果希望自动生成中文描述，注册函数可以扩展可选的 `DESCRIPTION` 参数：

```cmake
pkg_feature(LINK_CMD fan
    DESCRIPTION "标准风扇"
)
```

所有配置头文件均在构建目录生成，不修改组件源码。

---

# 九、统一配置规则应该如何制定

我建议所有公共组件使用相同的配置规则。

## 9.1 变量统一命名

| 组件 | 白名单 | 黑名单 |
|---|---|---|
| Link SDK | `LINK_CMD_FEATURES` | `LINK_CMD_EXCLUDE` |
| 图片库 | `IMAGE_FEATURES` | `IMAGE_EXCLUDE` |
| 日志库 | `LOGGER_FEATURES` | `LOGGER_EXCLUDE` |
| HTTP 客户端 | `HTTP_CLIENT_FEATURES` | `HTTP_CLIENT_EXCLUDE` |
| MQTT 客户端 | `MQTT_CLIENT_FEATURES` | `MQTT_CLIENT_EXCLUDE` |

## 9.2 行为统一

| 用户配置 | 处理行为 |
|---|---|
| 不配置 | 使用组件默认特性 |
| `FEATURES ALL` | 开启全部注册特性，仍需通过硬件及依赖校验 |
| `FEATURES fan` | 仅开启指定特性 |
| `FEATURES fan air_condit` | 开启多个指定特性 |
| `FEATURES lighting` | 展开对应特性组 |
| `EXCLUDE fan` | 从默认特性中移除风扇 |
| 重复特性 | 自动去重 |
| 未知特性 | 配置阶段报错 |
| 同时配置白名单和黑名单 | 配置阶段报错 |
| 显式空列表 | 配置阶段报错 |
| 重复注册特性 | 配置阶段报错 |
| 特性组与特性重名 | 配置阶段报错 |

## 9.3 统一开发原则

- 特性名称统一使用小写下划线。
- 组件前缀统一使用大写下划线。
- 特性注册只由对应组件负责。
- 默认特性由对应组件自己决定。
- 通用层不理解业务含义。
- 通用层不直接调用 `add_library()`。
- 通用层不直接决定哪些 `.c` 文件参与编译。
- 通用层不允许修改用户传入的原始配置。
- 通用层不强制启用任何编译优化。
- 特性配置只影响当前组件。
- 不允许不同组件之间通过同名特性产生隐式联动。

---

# 十、建议统一输出编译信息

这样以后你调试整个嵌入式项目，就可以直接看到各个组件实际开启了什么。

例如执行 CMake 配置时：

```text
========================================================
                 Package Features
========================================================

[LINK_CMD]
    Mode         : WHITELIST
    Registered   : 27
    Enabled      : 2
    Disabled     : 25

    [ON]  fan
    [ON]  air_condit

--------------------------------------------------------

[IMAGE]
    Mode         : WHITELIST
    Registered   : 7
    Enabled      : 3
    Disabled     : 4

    [ON]  jpeg
    [ON]  png
    [ON]  resize

--------------------------------------------------------

[LOGGER]
    Mode         : DEFAULT
    Registered   : 5
    Enabled      : 2
    Disabled     : 3

    [ON]  console
    [ON]  file

--------------------------------------------------------

[HTTP_CLIENT]
    Mode         : WHITELIST
    Enabled      : 2

    [ON]  get
    [ON]  post

========================================================
```

对于后期产品裁剪、固件体积优化以及问题排查，都很有帮助。

---

# 十一、公共的 pkg_features.cmake 如何分发？

这一点我认为非常重要，因为你的 `pkg/` 下很可能每个组件都是独立的 Git 仓库。

如果直接写：

```cmake
include("${CMAKE_CURRENT_SOURCE_DIR}/../cmake/pkg_features.cmake")
```

那么当你只下载一个组件时：

```text
link_client_cmd_sdk/
```

它就可能因为找不到公共 `pkg_features.cmake` 而无法独立构建。

这会破坏你 SDK 独立交付的能力。

因此需要考虑分发方式。

## 方案 A：所有组件直接引用上级公共文件

```text
pkg/
|
|-- cmake/
|   +-- pkg_features.cmake
|
|-- image/
|-- pkg_logger/
+-- link_client_cmd_sdk/
```

优点：

- 只有一份实现。
- 更新方便。
- 不重复维护。

缺点：

- 依赖固定目录结构。
- 单独下载某个 SDK 时可能无法直接构建。
- 修改公共文件可能影响所有组件。

适用于统一管理的单仓库项目。

---

## 方案 B：每个组件内部携带一份公共模块

```text
pkg/
|
|-- image/
|   +-- cmake/
|       +-- pkg_features.cmake
|
|-- pkg_logger/
|   +-- cmake/
|       +-- pkg_features.cmake
|
+-- link_client_cmd_sdk/
    +-- cmake/
        +-- pkg_features.cmake
```

优点：

- 每个组件可以独立构建。
- 不依赖固定目录结构。
- 可离线构建。
- 每个组件可以固定自己验证通过的版本。

缺点：

- 文件存在重复。
- 后期统一升级需要同步。

但对于一个轻量级 CMake 文件，这种重复是可以接受的。

需要注意，同一 CMake 构建树中，来自不同组件的同名 CMake 函数仍可能发生版本冲突，因此应保证 API 版本兼容，并增加版本检查。

---

## 方案 C：独立维护一个公共 CMake 工具仓库（推荐）

建议创建一个独立的组件，例如：

```text
pkg/
|
|-- pkg_cmake/
|   |-- README.md
|   |-- LICENSE
|   |-- cmake/
|   |   +-- pkg_features.cmake
|   |
|   +-- tests/
|
|-- image/
|-- pkg_logger/
|-- link_client_cmd_sdk/
|-- http_client/
+-- mqtt_client/
```

`pkg_cmake` 是你的公共 CMake 工具库。

后续不仅可以维护：

```text
pkg_features.cmake
```

还可以慢慢增加其他真正通用的能力：

```text
pkg_cmake/
|
|-- cmake/
|   |-- pkg_features.cmake       # 特性管理
|   |-- pkg_version.cmake        # 版本管理
|   |-- pkg_toolchain.cmake      # 工具链辅助
|   |-- pkg_tests.cmake          # 单元测试辅助
|   +-- pkg_install.cmake        # 安装与交付辅助
```

但建议第一版只实现特性管理，不要一开始就做成庞大的构建框架。

各组件可以通过固定版本的子模块、同步脚本或随源码附带的发布副本获得对应文件。

这样可以同时满足：

- 公共逻辑统一维护。
- 各组件独立构建。
- 不强制依赖网络。
- 支持版本管理。
- 便于统一升级。

---

# 十二、从你的项目出发，我推荐的最终结构

```text
pkg/
|
|-- pkg_cmake/                         # 独立公共构建工具库
|   |-- cmake/
|   |   +-- pkg_features.cmake
|   |-- tests/
|   +-- README.md
|
|-- link_client_cmd_sdk/
|   |-- cmake/
|   |   |-- pkg_features.cmake         # 固定版本的公共模块副本
|   |   +-- features.cmake             # 当前库自己的特性注册
|   |-- src/
|   |-- tests/
|   +-- CMakeLists.txt
|
|-- image/
|   |-- cmake/
|   |   |-- pkg_features.cmake
|   |   +-- features.cmake
|   +-- CMakeLists.txt
|
|-- pkg_logger/
|   |-- cmake/
|   |   |-- pkg_features.cmake
|   |   +-- features.cmake
|   +-- CMakeLists.txt
|
|-- http_client/
|   |-- cmake/
|   |   |-- pkg_features.cmake
|   |   +-- features.cmake
|   +-- CMakeLists.txt
|
+-- mqtt_client/
    |-- cmake/
    |   |-- pkg_features.cmake
    |   +-- features.cmake
    +-- CMakeLists.txt
```

各组件自己的 `CMakeLists.txt` 统一使用：

```cmake
include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/pkg_features.cmake")
include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/features.cmake")
```

无需关注自己处在什么目录，也无需依赖上级项目。

---

# 十三、这个方案与之前方案 B 的区别

| 对比项 | 原方案 B | 通用 Features 管理方案 |
|---|---|---|
| 适用范围 | Link SDK | 所有 C/C++ 组件 |
| 设备裁剪 | 支持 | 支持 |
| 图片格式裁剪 | 需要另外实现 | 复用同一套选择机制 |
| 日志后端裁剪 | 需要另外实现 | 复用同一套选择机制 |
| 白名单 | 支持 | 支持 |
| 黑名单 | 支持 | 支持 |
| 默认特性 | 默认全部设备 | 每个组件自行决定 |
| 特性组合 | 可扩展 | 统一支持 |
| 能力声明头文件 | Link 专属 | 各组件统一生成 |
| 依赖解析 | 计划由 SDK 实现 | 第一版由各组件自行校验 |
| 业务耦合 | 设备专用 | 通用层不理解设备 |
| 后续维护 | 各组件可能重复开发 | 公共模块统一维护 |
| 新增普通特性 | 注册设备及对应文件 | 一行注册，组件按约定映射 |

---

# 十四、我建议分三个阶段实施

## 第一阶段：先完成通用 Features 模块

只实现：

- [ ] `pkg_features_init()`
- [ ] `pkg_feature()`
- [ ] `pkg_feature_group()`
- [ ] `pkg_features_resolve()`
- [ ] `pkg_feature_enabled()`
- [ ] `pkg_features_get()`
- [ ] `pkg_features_generate_header()`
- [ ] `pkg_features_print()`
- [ ] 白名单、黑名单、默认特性。
- [ ] 特性名称校验。
- [ ] 多组件隔离测试。
- [ ] CMake 3.16 兼容性测试。

独立验证这一层，不依赖任何具体的 C 语言业务代码。

## 第二阶段：接入 Link SDK

验证通用模块能否支持：

- [ ] 27 个设备独立注册。
- [ ] 设备特性选择。
- [ ] 按设备筛选 `.c` 文件。
- [ ] 按设备筛选 `.h` 文件。
- [ ] 自动生成 `link_cmd_features.h`。
- [ ] 单元测试同步裁剪。
- [ ] 静态库、动态库同步裁剪。
- [ ] 保持原有 SDK 使用方式兼容。

## 第三阶段：接入图片库

验证通用模块能否支持另一种完全不同的裁剪机制：

- [ ] JPEG、PNG、BMP、GIF 解码特性。
- [ ] 缩放特性。
- [ ] 图片写入特性。
- [ ] NEON 加速特性。
- [ ] STB 编译宏自动映射。
- [ ] 自动生成 `image_features.h`。
- [ ] 图片处理业务接口与裁剪能力一致。

如果 Link SDK 和图片库都能够顺利接入，并且不需要在 `pkg_features.cmake` 中添加任何针对具体业务的特殊判断，就说明这套抽象是比较合理的。

---

# 十五、我的最终建议

你目前已经有多个公共组件库，我建议不要在 `link_client_cmd_sdk` 内部独立开发一套几百行的设备裁剪逻辑。

而是单独维护：

```text
pkg_cmake/
    cmake/
        pkg_features.cmake
```

将它作为你所有公共组件的基础构建能力。

遵循一条核心原则：

> **通用层决定哪些特性被启用，组件层决定特性被启用之后具体做什么。**

这样以后你开发任何一个新的 C 语言库，只需要：

```cmake
pkg_features_init(MY_LIB DEFAULT ALL)

pkg_feature(MY_LIB feature_a)
pkg_feature(MY_LIB feature_b)
pkg_feature(MY_LIB feature_c)

pkg_features_resolve(MY_LIB)
```

用户就可以统一使用：

```cmake
set(MY_LIB_FEATURES feature_a feature_b)
```

或者：

```cmake
set(MY_LIB_EXCLUDE feature_c)
```

最终达到与你使用 Rust Cargo Features 类似的体验，而且不强制改变现有 C 语言项目的组织方式。

**这套机制本质上不是 Link SDK 的功能，而是你整个 `pkg/` 公共组件体系的基础设施。**

以上为设计方案与关键代码原型，尚未修改任何项目文件。
