# 通用 CMake Features 管理机制：AI 实施方案与示例项目

**交付目标：** 从空目录实现一个可独立分发的 `pkg_features.cmake`。用一个可编译、可运行的 C11 示例证明：同一宿主能为不同组件选择特性，同时支持源文件裁剪、编译宏裁剪和公开能力头文件。

**状态：待实施。** 这是一份可独立使用的任务书，不需要历史对话。第 5 节给出完整的示例项目源码，依赖第 3 节要求实现的模块。命令和输出是验收要求，不是已经运行的结果。

## 1. 下次直接发给 AI 的指令

> 请按本文实施通用 CMake Features V1，执行第 2～8 节，不要只回复设计思路。先检查当前仓库规则、已有文件和工具版本，再实现通用模块、可运行示例、自动化测试和中文 README。按第 7 节实际配置、构建、运行并报告结果。未经我明确授权，不改造现有业务库、不跨仓库写入、不提交 Git。若目录或接口存在实质冲突，先说明并向我确认。缺少工具时完成不受阻的部分，明确列出未验证项。第 9 节只作后续接入指南。

**交付目录约定：** 若打开的是独立 `pkg_cmake` 项目，直接使用其根目录；若打开的是 `link_client_cmd_sdk` 或其他现有业务仓库，使用当前根目录下独立的 `pkg_cmake/` 子目录，不改宿主根 `CMakeLists.txt`。用户另行指定位置时以其为准。若目标已有实现，先比对本契约再增量修改，不覆盖无关文件。下文所有路径和命令均相对于选定的 `pkg_cmake` 根目录。

## 2. 范围、依赖与目录

- 通用模块只处理名称、默认集合、白名单、黑名单、组合、查询、能力头和摘要。**组件自行决定启用后编译哪些文件、定义哪些宏、校验哪些业务依赖。**
- 兼容 CMake 3.16；示例用 C11。只依赖 CMake、CTest、可用的 C 编译器及构建工具；支持离线构建。不得要求 Python、网络、第三方包、实际设备或真实 SDK。脚本测试用 `cmake -P`，不使用 3.16 之后才有的 CMake API。
- 不实现包下载、依赖求解、跨消费者特性自动合并、全局编译优化或统一安装框架。V1 不支持嵌套组。一个构建树内同一前缀只有一个实例。

```text
pkg_cmake/
|-- CMakeLists.txt                 # 根构建入口，注册示例与测试
|-- README.md                      # 安装、配置、异常和验证说明
|-- cmake/
|   +-- pkg_features.cmake         # 可单文件复制的通用模块
|-- examples/
|   +-- demo/
|       |-- CMakeLists.txt         # 可独立配置，也可从根目录加入
|       |-- main.c
|       |-- link/
|       |   |-- CMakeLists.txt
|       |   |-- core.c
|       |   |-- fan.c
|       |   +-- air_condit.c
|       +-- image/
|           |-- CMakeLists.txt
|           +-- image.c
+-- tests/
    |-- CMakeLists.txt
    |-- cases.cmake                # 正常与非法配置，各用独立进程执行
    |-- expect_error.cmake         # 同时断言失败退出码和预期诊断
    +-- integration.cmake          # 配置、构建、运行、重配置与交付物检查
```

目录结构允许按测试需要补充文件。示例的两个组件是本地最小实现，名称仅用于演示，不能把它们加入真实 SDK 交付包。

## 3. 通用模块接口契约

文件：`cmake/pkg_features.cmake`。使用 `function()` 封装，中文注释说明每个函数的输入、输出、调用时机和失败条件。示例接口名固定，不另设同义接口。

| 接口 | 必须实现的行为 |
| --- | --- |
| `pkg_features_init(PREFIX DEFAULT ALL)` | 新建组件，默认启用全部已注册基础特性。也允许 `DEFAULT jpeg png` 这样的非空默认列表，等注册结束后再校验和展开。 |
| `pkg_feature(PREFIX name [DESCRIPTION "中文说明"])` | 注册一个基础特性，保存顺序与可选说明。 |
| `pkg_feature_group(PREFIX group member...)` | 注册非空组合，仅含同组件的基础特性；允许先声明组、后注册成员。 |
| `pkg_features_resolve(PREFIX)` | 校验全部元数据及输入，计算并冻结启用集合。只允许调用一次。 |
| `pkg_feature_enabled(PREFIX name out)` | 查询已注册的基础特性，在调用者作用域写 `ON` 或 `OFF`；未知名和组名报错，不能默认为关。 |
| `pkg_features_get(PREFIX out)` | 在调用者作用域返回按注册顺序排列、去重后的基础特性列表，不包含组名。 |
| `pkg_features_generate_header(PREFIX path)` | 向指定绝对路径生成能力头，创建父目录，内容不变时不重写。 |
| `pkg_features_print(PREFIX)` | 用 `STATUS` 输出前缀、模式、注册数、启用数、关闭数和实际启用列表。 |

### 3.1 生命周期与隔离

```text
init -> feature / feature_group -> resolve -> enabled / get / generate_header / print
```

- 前缀匹配 `^[A-Z][A-Z0-9_]*$`，基础特性和组名匹配 `^[a-z][a-z0-9_]*$`。`ALL` 为保留字。禁止重复初始化、同组件重名、组与特性同名、空组、未初始化即调用、解析后注册、重复解析或解析前查询。拒绝未知参数与缺值参数。
- 先注册，后解析。没有基础特性、默认值无效、组含未知成员或嵌套组均报错，即使用户没有选择该组。组内重复成员可去重。
- 通过带组件命名空间的 `GLOBAL PROPERTY` 保存注册表、组成员、默认值、阶段、模式与结果。键要有明确分隔，例如 `PKG_FEATURES::LINK_CMD::GROUP::hvac`。不得用全局缓存变量保存运行状态。查询结果显式写回 `PARENT_SCOPE`。
- 同一路径重复 `include()` 应安全；组件前缀重复初始化仍须报错。多个组件携带模块副本时，不能只依赖 `include_guard(GLOBAL)` 判定不同路径的文件：增加全局 API 版本标记，同版复用、不兼容版报错，不静默重定义函数。
- 特性名可为 `off`、`no` 等 CMake 假值字符串。判断输入存在用 `DEFINED`，判断空值用字符串比较或列表长度，不用 `if(list_value)` 判断是否配置。不得 `FORCE` 覆盖用户的普通或缓存变量。

### 3.2 选择规则

令 `R` 为已注册基础集合，`D` 为展开后的组件默认集合。示例使用 `LINK_CMD_FEATURES`、`LINK_CMD_EXCLUDE`、`IMAGE_FEATURES`、`IMAGE_EXCLUDE`。不再并行引入 `LINK_CMD_ONLY`、`LINK_CMD_DEVICES` 或独立的默认开关。

| 用户输入 | 结果 | 模式 |
| --- | --- | --- |
| 两个变量均未定义 | `D` | `DEFAULT` |
| `<PREFIX>_FEATURES=ALL` | `R` | `WHITELIST` |
| `<PREFIX>_FEATURES=a;group` | 展开指定集合，**替换**默认值 | `WHITELIST` |
| `<PREFIX>_EXCLUDE=a;group` | `D` 减去展开的排除集合，不启用默认关闭项 | `EXCLUDE` |
| 两个变量同时定义 | 配置失败，即使其中一个为空 | — |
| 空字符串、首尾或中间空项、未知名、`ALL` 混用、排除 `ALL`、`NONE` | 配置失败 | — |

- 默认值与白名单仅允许 `ALL` 单独出现。检查原始分号字符串中的空项，再执行列表处理。按注册表遍历生成最终列表，避免用户输入顺序改变输出。
- 排除已注册但默认关闭的特性是合法的无操作。排除后为空时，通用层返回空集合和全 `0` 头文件；是否允许无特性由组件自己决定。示例图片库必须至少有一种解码格式，Link 示例允许仅保留核心。
- 所有配置错误使用 `message(FATAL_ERROR ...)`，诊断包含组件前缀、出错名称或输入变量和原因。测试匹配稳定的错误标识，例如 `UNKNOWN_FEATURE`、`CONFLICT`、`EMPTY_INPUT`，避免只匹配整句中文。

### 3.3 生成头文件

每个已注册基础特性都生成一个 `<PREFIX>_ENABLE_<大写名称>`，值固定为 `0` 或 `1`。组不是独立能力，不生成组宏。保护宏为 `<PREFIX>_FEATURES_H`。文件顶部注明自动生成、禁止手改。描述可写为中文注释，需防止换行或 `*/` 破坏注释。不得嵌入时间戳、绝对路径和设备业务范围。

模块应能单文件分发，不依赖旁边的模板。可先拼接完整字符串，再比较旧内容，必要时才写入。组件负责将输出定位在自身构建目录、向消费者公开包含路径。不同前缀不得写同一文件。

## 4. 实施顺序

- [ ] **步骤 1：环境核对。** 记录 `cmake --version`、`ctest --version`、C 编译器和已有文件。根项目设 `cmake_minimum_required(VERSION 3.16)`、`project(pkg_cmake LANGUAGES C)`、`include(CTest)`，加入 `examples/demo`，仅在 `BUILD_TESTING` 开启时加入 `tests`。不得依赖宿主源码根路径。
- [ ] **步骤 2：先写配置用例。** 用 `tests/cases.cmake` 固定第 6 节的输入与期望，在独立进程测试错误场景。先验证缺少实现时确实失败，再实现初始化、注册、选择和查询。
- [ ] **步骤 3：实现头文件和摘要。** 覆盖所有基础特性、输出稳定性、组件隔离和同一模块重复加载。通用文件中不得出现 `fan`、`jpeg`、`STBI_ONLY_*` 或业务库目标名。
- [ ] **步骤 4：创建第 5 节示例。** 必须实际创建文件，不仅把代码放在 README。分别从根目录及 `examples/demo` 构建，运行程序并检查输出。
- [ ] **步骤 5：接入自动验收。** 增加独立测试目录、同目录配置切换、非法配置、源码未编译和跨组件隔离验证。测试必须能重复运行，不能依赖上一次留下的缓存。
- [ ] **步骤 6：交付。** 完善中文 README，记录接口、默认值、版本、如何复制模块、如何选择特性、如何退出旧缓存和如何运行测试。按第 8 节报告实际结果。

## 5. 必须交付的可运行示例项目

将下面各代码块分别保存到标注的文件。示例故意采用两种裁剪方式：Link 组件按源文件选择，图片组件在同一个 `.c` 中使用私有编译宏。它们不依赖 STB 或真实设备，实现只返回可验证的字符串。

### 5.1 `examples/demo/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.16)
project(pkg_features_demo LANGUAGES C)

include("${CMAKE_CURRENT_LIST_DIR}/../../cmake/pkg_features.cmake")
add_subdirectory(link)
add_subdirectory(image)

add_executable(features_demo main.c)
target_compile_features(features_demo PRIVATE c_std_11)
target_link_libraries(features_demo PRIVATE demo_link demo_image)
```

`examples/demo` 可单独作为 CMake 源目录，但仍需保留上述相对位置的通用模块。示例不写死宿主输入，接受命令行 `-D` 或父工程在 `add_subdirectory()` 之前设置的变量。

### 5.2 `examples/demo/link/CMakeLists.txt`

```cmake
pkg_features_init(LINK_CMD DEFAULT ALL)
pkg_feature(LINK_CMD fan DESCRIPTION "标准风扇")
pkg_feature(LINK_CMD air_condit DESCRIPTION "空调")
pkg_feature_group(LINK_CMD hvac fan air_condit)
pkg_features_resolve(LINK_CMD)
pkg_features_get(LINK_CMD devices)
pkg_features_print(LINK_CMD)

set(public_dir "${CMAKE_CURRENT_BINARY_DIR}/include")
pkg_features_generate_header(LINK_CMD "${public_dir}/link_cmd_features.h")
add_library(demo_link STATIC core.c)
target_compile_features(demo_link PRIVATE c_std_11)
target_include_directories(demo_link PUBLIC "${public_dir}")
foreach(device IN LISTS devices)
    target_sources(demo_link PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/${device}.c")
endforeach()
```

### 5.3 `examples/demo/link/core.c`

```c
const char* demo_link_name(void) { return "link"; }
```

### 5.4 `examples/demo/link/fan.c`

```c
const char* demo_fan(void) { return "fan"; }
```

### 5.5 `examples/demo/link/air_condit.c`

```c
const char* demo_air_condit(void) { return "air_condit"; }
```

### 5.6 `examples/demo/image/CMakeLists.txt`

```cmake
pkg_features_init(IMAGE DEFAULT jpeg png)
pkg_feature(IMAGE jpeg DESCRIPTION "JPEG 解码")
pkg_feature(IMAGE png DESCRIPTION "PNG 解码")
pkg_feature(IMAGE bmp DESCRIPTION "BMP 解码")
pkg_feature_group(IMAGE basic jpeg png)
pkg_features_resolve(IMAGE)
pkg_features_get(IMAGE formats)
list(LENGTH formats format_count)
if(format_count EQUAL 0)
    message(FATAL_ERROR "[IMAGE] NO_DECODER: 至少启用一种解码格式")
endif()
pkg_features_print(IMAGE)

set(public_dir "${CMAKE_CURRENT_BINARY_DIR}/include")
pkg_features_generate_header(IMAGE "${public_dir}/image_features.h")
add_library(demo_image STATIC image.c)
target_compile_features(demo_image PRIVATE c_std_11)
target_include_directories(demo_image PUBLIC "${public_dir}")
foreach(format IN ITEMS jpeg png bmp)
    pkg_feature_enabled(IMAGE "${format}" enabled)
    if(enabled)
        string(TOUPPER "${format}" upper)
        target_compile_definitions(demo_image PRIVATE "DEMO_DECODE_${upper}=1")
    endif()
endforeach()
```

### 5.7 `examples/demo/image/image.c`

```c
#include "image_features.h"

/* 私有实现宏与公开能力声明必须相符。 */
#if defined(DEMO_DECODE_JPEG) != IMAGE_ENABLE_JPEG || \
    defined(DEMO_DECODE_PNG) != IMAGE_ENABLE_PNG || \
    defined(DEMO_DECODE_BMP) != IMAGE_ENABLE_BMP
#error "图片解码实现与公开能力不一致"
#endif

const char* demo_formats(void)
{
    return "image:"
#ifdef DEMO_DECODE_JPEG
           " jpeg"
#endif
#ifdef DEMO_DECODE_PNG
           " png"
#endif
#ifdef DEMO_DECODE_BMP
           " bmp"
#endif
           ;
}
```

### 5.8 `examples/demo/main.c`

```c
#include <stdio.h>
#include "link_cmd_features.h"
#include "image_features.h"

#if defined(DEMO_DECODE_JPEG) || defined(DEMO_DECODE_PNG) || defined(DEMO_DECODE_BMP)
#error "图片组件私有实现宏泄漏到了宿主"
#endif

const char* demo_link_name(void);
const char* demo_formats(void);
#if LINK_CMD_ENABLE_FAN
const char* demo_fan(void);
#endif
#if LINK_CMD_ENABLE_AIR_CONDIT
const char* demo_air_condit(void);
#endif

int main(void)
{
    printf("%s:", demo_link_name());
#if LINK_CMD_ENABLE_FAN
    printf(" %s", demo_fan());
#endif
#if LINK_CMD_ENABLE_AIR_CONDIT
    printf(" %s", demo_air_condit());
#endif
    putchar('\n');
    puts(demo_formats());
    return 0;
}
```

## 6. 自动化测试要求

所有配置失败用例通过独立 `cmake -P` 或子配置进程运行。父测试用 `execute_process()` 捕获退出码与标准输出、错误输出，必须同时验证非零退出码及预期诊断。不能把缺少文件、找不到编译器等错误误判为合法拒绝。每个脚本开头指定 CMake 3.16 策略版本。

### 6.1 通用模块测试（不依赖真实库）

| 编号 | 场景 | 通过标准 |
| --- | --- | --- |
| U01 | `DEFAULT ALL` 与默认子集 | 未配置时各自生效；显式 `ALL` 能开启默认关闭项 |
| U02 | 白名单替换、重复项、逆序、组与单项重叠 | 只返回去重后的基础特性，按注册顺序输出 |
| U03 | 从默认集合排除单项、组、默认未启用项 | 不意外启用其他项；可得到空集合 |
| U04 | 两组件都注册 `file`，各自配置相反 | 查询、头文件及结果互不影响，原始输入不变 |
| U05 | 重复初始化、未初始化调用、解析前查询、冻结后注册、重复解析 | 每类独立报错 |
| U06 | 重复注册、名称非法、组重名、空组、未知成员、嵌套组、无效默认值 | 包含未选组也必须报错 |
| U07 | 未知输入、空值、`a;;b`、`;a`、`a;`、混用 `ALL`、排除 `ALL`、同时定义两个入口 | 不静默回退默认集合 |
| U08 | 合法特性 `off`、查询未知名、查询组名 | `off` 可被正常启用；其余报错 |
| U09 | 生成头文件两次、改变选择后再生成 | 相同内容不重写；切换后 `0/1` 正确；无组宏、无残留 |
| U10 | 多目录加载同版模块、不同版模块、不同前缀写同一文件 | 同版安全复用，版本不兼容及输出冲突明确失败 |

### 6.2 示例集成测试

为每个用例创建独立构建目录，配置 `examples/demo`，构建 `features_demo` 并执行。比较下表的两行标准输出，只允许归一化平台换行。再检查两个生成头的宏值，不能仅断言进程返回 0。

| 编号 | 传入 CMake 的选择变量 | 第一行 | 第二行 |
| --- | --- | --- | --- |
| I01 | 不传 | `link: fan air_condit` | `image: jpeg png` |
| I02 | `LINK_CMD_FEATURES=fan`，`IMAGE_EXCLUDE=png` | `link: fan` | `image: jpeg` |
| I03 | `LINK_CMD_EXCLUDE=fan`，`IMAGE_FEATURES=bmp` | `link: air_condit` | `image: bmp` |
| I04 | `LINK_CMD_FEATURES=hvac;fan;fan`，`IMAGE_FEATURES=ALL` | `link: fan air_condit` | `image: jpeg png bmp` |
| I05 | `LINK_CMD_EXCLUDE=hvac`，`IMAGE_FEATURES=basic` | `link:` | `image: jpeg png` |
| I06 | `IMAGE_EXCLUDE=basic` | 配置失败 | 包含 `[IMAGE]` 和 `NO_DECODER` |

额外验证：

- [ ] I02 使用 Makefiles 或 Ninja 的 `compile_commands.json` 核对 `fan.c` 存在、`air_condit.c` 不存在；不能只用 `#if` 隐藏调用。其他生成器可用目标 `SOURCES` 属性验证。
- [ ] 同一构建目录执行 I01 → I02 → I01，切换时清除旧输入，验证程序输出和头文件恢复。多配置生成器指定相同 `--config`，用实际目标路径运行，不能猜测可执行文件位置。
- [ ] 子配置传分号列表时，确保一个 `-D` 对应一个完整参数；不得因 CMake 的列表展开丢失第二项。多用例并行时不得共用生成路径。
- [ ] 复制单独的 `pkg_features.cmake` 到临时目录并运行最小注册与生成用例，证明不依赖原仓库文件。测试只写构建目录。

## 7. 可直接执行的验收命令

完成实现后在 `pkg_cmake/` 下执行。以下按 Linux、Bash、单配置生成器编写。为兼容 CMake 3.16，进入构建目录执行 CTest；请检查实际测试数量，不能把没有注册测试当成成功。

```bash
set -eu
cmake --version
cmake -S . -B build/check -DBUILD_TESTING=ON
cmake --build build/check --parallel 4
(cd build/check && ctest -N && ctest --output-on-failure)
```

独立运行示例，验证默认值和选择结果：

```bash
cmake -S examples/demo -B build/demo-default
cmake --build build/demo-default
./build/demo-default/features_demo

cmake -S examples/demo -B build/demo-small \
    -DLINK_CMD_FEATURES=fan -DIMAGE_EXCLUDE=png \
    -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build/demo-small
./build/demo-small/features_demo
cat build/demo-small/link/include/link_cmd_features.h
cat build/demo-small/image/include/image_features.h
```

第二次运行预期输出：

```text
link: fan
image: jpeg
```

同目录从白名单切换到黑名单，再恢复默认；`-U` 仅清除这两个组件的选择变量：

```bash
cmake -S examples/demo -B build/demo-small \
    -U LINK_CMD_FEATURES -U IMAGE_EXCLUDE \
    -DLINK_CMD_EXCLUDE=fan -DIMAGE_FEATURES=bmp
cmake --build build/demo-small
./build/demo-small/features_demo

cmake -S examples/demo -B build/demo-small \
    -U LINK_CMD_FEATURES -U LINK_CMD_EXCLUDE \
    -U IMAGE_FEATURES -U IMAGE_EXCLUDE
cmake --build build/demo-small
./build/demo-small/features_demo
```

预期依次对应 I03、I01。另用全新目录验证非法输入，以下配置**必须失败**且应指明两个变量冲突：

```bash
cmake -S examples/demo -B build/demo-conflict \
    -DLINK_CMD_FEATURES=fan -DLINK_CMD_EXCLUDE=fan
```

## 8. 完成标准与 AI 交付报告

- [ ] 八个接口均已实现并有测试；通用模块可单文件离线使用，不包含组件名或设备业务判断。
- [ ] 两个示例组件和宿主完整落盘，根构建及独立示例构建通过，U01～U10、I01～I06 与切换场景均有可复核结果。
- [ ] 核对现有文件未被覆盖，源码目录未生成配置头或二进制产物；若在 Git 仓库，执行 `git diff --check` 和 `git --no-optional-locks status --short`。
- [ ] 报告新增或修改文件、实际工具版本、运行命令、测试数、失败原因及未验证场景。只在实际使用 CMake 3.16 跑过时声称 3.16 验证通过。未授权不提交、不发布。

## 9. 后续真实组件接入（需另行授权）

1. **Link SDK**：以 `LINK_CMD` 为前缀，默认 `ALL`。由 SDK 自己登记 27 个模块并维护特殊映射，如空调的两个实现文件和 `test_air_conditioner.c`。用统一结果筛选对象库、公开头和测试，生成 `link_cmd_features.h`。迁移前统一旧提案与新接口命名，不引入多个白名单入口。
2. **图片库**：仅在核对真实接口后将格式映射为 `STBI_ONLY_*`。取消冲突的写死宏，防止空解码列表意外恢复 STB 全格式；关闭缩放或写入时同步处理调用方，NEON 由组件校验平台。
3. **日志、HTTP、MQTT**：先核对各库实际能力和默认行为，再分别选择 `LOGGER`、`HTTP_CLIENT`、`MQTT_CLIENT` 等前缀。业务依赖由组件校验，不能假设示例名称已存在。
4. **分发**：统一维护一份源实现，各库携带经过验证的固定版本副本，离线可构建。升级时复跑多组件隔离及版本冲突测试，不依赖固定的 `../cmake/` 目录。
