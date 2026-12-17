# SDK 设备模块按需编译方案 B：实施与验收清单

依据：[方案 B 原文及第十八节扩展](SDK设备模块按需编译方案B.md)。状态：待实施。本文是执行计划，不代表仓库已支持下列裁剪参数。命令在 Linux 仓库根目录执行；所有验收项初始均未勾选。

**首个交付目标：** 宿主只选 `fan` 和 `air_condit` 时，仅构建 3 个基础源文件和 3 个设备源文件，交付 6 个公开头文件，运行 3 个测试目标。未配置时保持原有全量接入方式。

## 0. 确认配置契约，记录基线

- [ ] 确认白名单名称。以下按第十八节推荐的 `LINK_CMD_ONLY` 编写，黑名单使用 `LINK_CMD_EXCLUDE`。若决定沿用前文的 `LINK_CMD_DEVICES`，统一替换白名单名，不同时维护两个入口。能力头沿用 `link_cmd_config.h`。
- [ ] 固定选择规则：两个变量均未定义时全量；只允许白名单单独使用 `ALL`；显式空值、空列表项、未知名称、两个入口同时定义、混用 `ALL`、最终无设备均在配置阶段报错。名称区分大小写，重复项去重。第一版不支持 `NONE`、组合特性和运行时切换。
- [ ] 在独立工作副本中实施。先记录工作区状态，不清理已有交付包。以下验收约定 `build/plan-b` 为本次专用的新目录；如已存在，换用未占用路径。当前顶层构建会同步公开头，**仅指定 `-B` 不足以保护原交付目录**。

```bash
git --no-optional-locks status --short
cmake --version
cmake --list-presets
cmake --preset linux-amd64 -B build/plan-b/baseline \
  -DSDK_INCLUDE_DIR="$PWD/build/plan-b/baseline/dist/include" \
  -DSDK_LIB_DIR="$PWD/build/plan-b/baseline/dist/lib" \
  -DLINK_CLIENT_CMD_SDK_BUILD_TESTS=ON
cmake --build build/plan-b/baseline --parallel 4
ctest --test-dir build/plan-b/baseline --output-on-failure --no-tests=error
```

**通过标准：** 保存原始测试名、公开头列表、库符号和测试结果。当前预期 27 个单项加 `test_all`，共 28 个。若工具链、匹配的 `libpkg_logger.a` 或基线测试有问题，先记录并排查，不能用关闭测试代替验证。

## 1. 建立唯一设备注册表

文件：新增 `cmake/devices.cmake`、`cmake/device_select.cmake`，由 `CMakeLists.txt` 在创建目标前按先函数、后数据的顺序加载。

- [ ] 在 `device_select.cmake` 定义 `link_cmd_register_device()`，用 `cmake_parse_arguments()` 解析名称、中文说明、源码、公开头、测试文件和必要的测试入口覆盖值。将注册结果保存到调用方可读取的作用域，文件路径以 SDK 自身目录为准。
- [ ] 在 `devices.cmake` 按原文第 5.1 节登记 27 个模块，逐一核对 `src/`、`tests/` 和 `tests/test_all.c`。保留汇总测试原有筛选名和入口，不能只靠设备名推导。
- [ ] 单列基础源码 `command.c`、`command_priv.c`、`parameters.c` 和公开头 `command.h`、`device_spk.h`、`parameters.h`。`command_priv.h` 永不交付。`test_common.c`、`test_all.c` 不作为设备登记。
- [ ] 配置阶段检查重名、文件缺失、重复归属、能力宏冲突、未登记设备。目录扫描只用于检查遗漏，不直接作为编译清单。测试关闭时不要求宿主安装测试依赖。

| 重点模块 | 源文件 | 公开头 | 测试入口 |
| --- | --- | --- | --- |
| `fan` | `fan.c` | `fan.h` | `run_test_fan` |
| `air_condit` | `air_condit.c`、`air_condit_xlan.c` | `air_condit.h` | `run_test_air_conditioner` |
| `switch_panel_socket` | `switch_panel_socket.c` | `switch_panel_socket.h` | `run_test_panel_socket` |

**通过标准：** 注册清单与全量基线逐项一致。标准空调和青鸾作为一个模块，`fan` 不隐含 `fan_infrared`。不为通过单模块构建而引入其他设备私有实现。

## 2. 实现白名单与黑名单解析

文件：`cmake/device_select.cmake`、`CMakeLists.txt`。

- [ ] 用 `DEFINED` 区分未配置与显式空值。先校验，再生成输出，不用 `CACHE ... FORCE` 覆盖宿主值。未知名称报错时列出有效模块名。
- [ ] 统一计算结果：默认取注册全集；白名单取指定项；黑名单取全集减去排除项。按注册顺序输出，保证输入顺序和重复项不影响结果。
- [ ] 从最终清单一次性生成源码、公开头、测试列表与能力宏。打印选择模式、已启用设备、数量、测试状态和实际输出路径。

```text
  默认全量       ONLY 指定项       EXCLUDE 差集
      |               |                |
      +---------------+----------------+
                      v
             唯一的启用设备清单
                      |
         +------------+------------+
         v            v            v
      对象库      公开头和宏      测试注册
```

**通过标准：** `fan;air_condit;fan` 得到 2 个模块，排除 `music_host;fan_infrared` 得到 25 个。以下步骤 3～5 必须一起完成后再执行裁剪构建，避免旧测试仍引用禁用模块。

## 3. 接入静态库、动态库与交付目录

文件：`CMakeLists.txt`。重点检查原有 `file(GLOB ...)`、`SDK_INCLUDE_DIR`、`SDK_LIB_DIR` 和 `link_client_cmd_sdk_headers`。

- [ ] 用基础源码加已选设备源码替换全量 `LINK_CLIENT_CMD_SDK_SOURCES`。继续由 `link_client_cmd_sdk_objects` 同时生成静态库和动态库，保留目标别名、版本、PIC、数学库及日志链接边界。
- [ ] 默认全量构建兼容现有路径；子项目及裁剪构建默认进入各自构建目录。不同设备配置、不同平台不得覆盖彼此的交付物。验收命令显式指定独立路径，另测不传路径时的默认行为。
- [ ] 同时修改配置阶段的 `file(COPY ...)`、构建阶段的 `copy_if_different` 和 `PUBLIC_HEADER`，三者使用同一份公开头清单。删除旧头时仅处理 SDK 生成清单记录的文件，不清空用户共享目录，不删除无关 `.h`。
- [ ] 保持 `src/` 为私有包含路径。配置切换后核对原有静态归档中无旧设备对象，动态库版本链接仍正确。

**通过标准：** 两种库采用相同模块集合。宿主不能通过公开包含路径访问已禁用设备头或 `command_priv.h`。

## 4. 生成能力声明头文件

文件：新增 `cmake/link_cmd_config.h.in`，修改 `CMakeLists.txt`。

- [ ] 遍历全部已注册模块生成 `LINK_CMD_ENABLE_<大写模块名>`，启用为 `1`，禁用为 `0`。模板仅保留头文件保护、自动生成提示和宏正文占位符。
- [ ] 用 `configure_file(... @ONLY)` 输出到构建目录的生成区，再加入公开头清单；不在源码目录生成，不把范围、步长或业务协议写入该头。
- [ ] 宿主用 `#if LINK_CMD_ENABLE_FAN` 判断，不用 `#ifdef`。能力宏仅描述已编译结果，不作为第二套选择输入。

**通过标准：** 当前应有 27 个设备宏；风扇与空调配置恰好两个值为 `1`。宿主仅使用交付目录即可编译，修改头文件不会被当作开启设备的方式。

## 5. 同步裁剪单元测试

文件：`CMakeLists.txt`、`tests/test_all.c`，新增 `cmake/test_registry.h.in`，检查 `tests/test_common.h` 和 `tests/test_common.c`。

- [ ] 替换 `TEST_DEVICE_SRCS` 全量扫描。独立测试目标和 `test_all` 共用已选测试源；保留现有顶层构建、测试开关和 `sdk_test_logger` 限制。
- [ ] 从注册表生成测试入口声明和 `g_suites`，在 `test_suite_registry_t` 定义后引入生成文件。只给 `test_all` 增加私有生成目录，不向宿主发布测试头。
- [ ] 保留命令行筛选、日志、统计和错误返回。检查公共测试文件是否直接包含禁用设备头或引用禁用函数，不得通过重新加入全部设备绕过失败。

**通过标准：** `fan;air_condit` 下 `ctest -N` 只列出 `test_fan`、`test_air_conditioner`、`test_all`，汇总测试实际运行两个设备套件，而不只是链接成功。

## 6. 执行 AMD64 构建与验收

以下命令在步骤 1～5 实现后执行。使用 Bash，在同一会话中运行。前两个 `-U` 只清除本次专用构建目录里可能遗留的选择项，再应用本次参数。

```bash
set -euo pipefail
build_case() {
    local dir="$PWD/build/plan-b/$1"
    shift
    cmake --preset linux-amd64 -B "$dir" \
        -U LINK_CMD_ONLY -U LINK_CMD_EXCLUDE \
        -DSDK_INCLUDE_DIR="$dir/dist/include" \
        -DSDK_LIB_DIR="$dir/dist/lib" \
        -DLINK_CLIENT_CMD_SDK_BUILD_TESTS=ON "$@"
    cmake --build "$dir" --parallel 4
    ctest --test-dir "$dir" -N
    ctest --test-dir "$dir" --output-on-failure --no-tests=error
}

build_case default
build_case all -DLINK_CMD_ONLY=ALL
build_case fan-ac '-DLINK_CMD_ONLY=fan;air_condit'
build_case exclude '-DLINK_CMD_EXCLUDE=music_host;fan_infrared'
build_case dedup '-DLINK_CMD_ONLY=fan;air_condit;fan'
```

- [ ] 依次核对测试总数为 **28、28、3、26、3**，每项均通过。检查配置日志没有“手动指定变量未使用”的警告。
- [ ] 核对交付物与符号，而不只看测试通过率：

```bash
base=build/plan-b/fan-ac/dist
inc="$base/include/link_client_cmd_sdk"
lib="$base/lib/liblink_client_cmd_sdk"
ls -1 "$inc"
grep '^#define LINK_CMD_ENABLE_' "$inc/link_cmd_config.h"
ar t "$lib.a"
nm -g --defined-only "$lib.a" | grep 'device_cmd_'
nm -D --defined-only "$lib.so" | grep 'device_cmd_'
```

预期公开头仅为 `command.h`、`device_spk.h`、`parameters.h`、`fan.h`、`air_condit.h`、`link_cmd_config.h`。归档仅有 3 个基础对象和 `fan.c`、`air_condit.c`、`air_condit_xlan.c` 对应对象。两种库均应包含 `device_cmd_fan_power` 与 `device_cmd_air_conditioner_power`，不包含红外风扇、灯光、音乐主机等未选模块的定义。

- [ ] 验证同目录切换，分别检查每次构建的头、宏、归档、动态符号和测试数，而不是只检查最后一次：

```bash
build_case switch -DLINK_CMD_ONLY=ALL
build_case switch -DLINK_CMD_ONLY=fan
build_case switch -DLINK_CMD_ONLY=ALL
```

- [ ] 验证错误输入。以下命令必须在**配置阶段**失败，并检查失败原因确实为设备配置错误，不能把环境故障算作通过：

```bash
reject_case() {
    local dir="$PWD/build/plan-b/reject-$1"
    shift
    if cmake --preset linux-amd64 -B "$dir" \
        -U LINK_CMD_ONLY -U LINK_CMD_EXCLUDE \
        -DSDK_INCLUDE_DIR="$dir/dist/include" \
        -DSDK_LIB_DIR="$dir/dist/lib" "$@"; then
        echo "错误：非法配置被接受：$dir" >&2
        return 1
    fi
}
reject_case unknown -DLINK_CMD_ONLY=abc
reject_case exclude-unknown -DLINK_CMD_EXCLUDE=abc
reject_case empty -DLINK_CMD_ONLY=
reject_case mixed '-DLINK_CMD_ONLY=ALL;fan'
reject_case conflict -DLINK_CMD_ONLY=fan -DLINK_CMD_EXCLUDE=music_host
```

## 7. 覆盖所有设备及两种选择模式

- [ ] 在同一 Bash 会话中，使用全量生成的宏提取当前模块名称，先对照原方案 5.1 节核实 27 个名称，再逐个构建。每项预期只有单设备测试和 `test_all`。

```bash
config=build/plan-b/default/dist/include/link_client_cmd_sdk/link_cmd_config.h
mapfile -t devices < <(awk '/^#define LINK_CMD_ENABLE_/ {sub(/^LINK_CMD_ENABLE_/, "", $2); print tolower($2)}' "$config" | sort -u)
test "${#devices[@]}" -eq 27
for device in "${devices[@]}"; do
    build_case "single-$device" "-DLINK_CMD_ONLY=$device"
done
others=$(printf '%s\n' "${devices[@]}" | grep -vxE 'fan|air_condit' | paste -sd ';' -)
build_case inverse "-DLINK_CMD_EXCLUDE=$others"
diff -ru build/plan-b/fan-ac/dist/include build/plan-b/inverse/dist/include
reject_case exclude-all "-DLINK_CMD_EXCLUDE=$others;fan;air_condit"
```

- [ ] 比较 `fan-ac` 与 `inverse` 的归档成员、导出符号和测试名称，忽略地址与构建路径差异。两种输入选出同样的设备时结果必须一致。
- [ ] 在临时副本登记一个最小测试设备，验证固定白名单不会自动接入新设备，而黑名单默认接入。另测遗漏注册、重复名称、文件缺失均能定位到具体模块。
- [ ] 用两个独立宿主项目分别选择风扇与灯光，通过 `add_subdirectory()` 构建并链接；另用预编译包测试静态和动态接入。检查共享 SDK 源码目录未被覆盖，宿主日志依赖正常，禁用设备头无法被意外包含。

## 8. 接入脚本、交叉编译与交付说明

- [ ] 修改 `script/build.sh`：保留原平台入口；沿用原文 `--devices` 表示白名单，建议新增 `--exclude` 表示黑名单。两者互斥，逗号转分号，带引号传入 CMake。脚本不再单独计算设备集合。
- [ ] 同步处理脚本当前显式传递的 `SDK_INCLUDE_DIR` 和 `SDK_LIB_DIR`，不能只改 CMake 默认目录。隔离裁剪包与全量包，保留现有动态库版本链接校验，旧版本清理仅限对应平台和配置目录。无参数构建不得沿用旧选择。
- [ ] 在独立副本执行以下示例，确认脚本与 CMake 直接配置的结果一致。`all` 表示两个平台，不表示全量设备。

```bash
bash -n script/build.sh
./script/build.sh amd64 --devices fan,air_condit
./script/build.sh amd64 --exclude music_host,fan_infrared
./script/build.sh amd64
./script/build.sh all --devices fan,air_condit
```

- [ ] SSD202 使用匹配的交叉工具链检查库架构和符号；两平台共享头文件前先比较设备宏。无工具链则记录阻塞，无目标运行环境则只报告交叉构建结果。
- [ ] 更新 `README.md` 的配置规则、缓存切换、交付示例和新增设备步骤；在 `AGENTS.md` 补充注册及单模块验证要求。不要修改原始对话文档或设备协议逻辑。
- [ ] 执行 `git diff --check` 和 `git --no-optional-locks status --short`，检查新增文件、无关改动与生成物。记录各场景命令、实际测试数、失败原因和未验证平台，完成后再勾选对应步骤。

**完成条件：** 默认全量兼容、两种选择模式等价、单模块独立构建、交付头与库符号一致、配置切换无残留、非法输入明确失败。未通过或未执行的项目单独列出，不以计划中的预期结果代替验证证据。
