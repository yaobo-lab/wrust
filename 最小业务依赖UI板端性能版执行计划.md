# 最小业务依赖 UI（共享核心库 + 双目标装配）执行计划

**状态：重构设计方案，待审核。** 本文替代早期“全局 `APP_FULL_BUILD` 宏 + 6 个切点 + 双份 CMake 分支”的方案。

核心目标：在一套代码、同一套核心静态库上构建两个可执行目标——**零 `#if APP_FULL_BUILD` 业务侵入、零 CMake 重复逻辑、编译器自动守住依赖边界**：
- **`app`（完整产品版）**：链接 `business_core` + `ui_core` + `profile_full` + 全部业务模块与 `sdk/{cloud,link,voice,call}` + `business_media`，行为与现有版本 100% 一致。
- **`app_minimal`（最小 UI 闭环）**：链接 `business_core` + `ui_core` + `profile_minimal`——真实产品页面、真实 SQLite（支持 [样品模拟数据.db](../db/样品模拟数据.db)）、演示模式、真实字体图片、LVGL 与板端显示/触摸（`LinuxHAL::display` / `LinuxHAL::input`），**零 Link 传输 / SIP / 语控 / Cloud / MQTT / FFmpeg / Curl 依赖**。

不另造第二套 UI，不以五份 HAL/SDK 全部重构完成为前置条件。

---

## 1. 为什么要淘汰“全局 `APP_FULL_BUILD` 宏”方案

基于当前仓库实测，早期方案虽然已经跑通最小闭环，但在演进中暴露出 4 个结构性问题：

| 病灶 | 仓库实测现状 | 根本原因 |
| --- | --- | --- |
| 宏已经严重扩散 | 原计划要求“只留 6 个切点、严禁散落业务页”，实际 `src/` 下已扩散到 **16 个文件、58 处 `#if APP_FULL_BUILD`**（含 `air_condit_xlan.c`、`home/sync.c`、`space.c`、`device/music.c`、`device/spk.c`、`context.h`、`startup.c` 14 处、`app.c` 10 处） | 缺乏结构化边界约束，只能靠宏打补丁 |
| CMake 双轨复制粘贴 | [CMakeLists.txt](../../CMakeLists.txt#L164-L459) 用 `if(NOT APP_FULL_BUILD) ... return() endif()` 复制了近 300 行逻辑（`import_basic_sdk`、`lvgl_core`、`png_assets_external`、`ASSET_CACHE_ROOT`、编译选项、RPATH 全写双份），完整版还要靠 `REMOVE_ITEM` 反向排除 `*_local.c` / `*_core.c`（[CMakeLists.txt](../../CMakeLists.txt#L617-L623)） | 单目标 `add_executable(app)` 硬切两个分支，无法共享构建图 |
| 无法在编译期防腐蚀 | 普通页面误 `#include` 云端/语控/设置页头文件时，只有切到 `-DAPP_FULL_BUILD=OFF` 才会爆链接错误 | 共享代码仍能看到全部 `sdk/*` include 目录和链接库 |
| 表达力太弱、切换成本高 | 切模式需重跑 configure、重建 `lvgl_core`、互相覆盖 `compile_commands.json`；且单一布尔宏无法表达“UI + 真实 Link 但无语控/对讲”等中间诊断形态 | 把“能力组合”压扁成一个非黑即白的全局宏 |

仓库中**已经验证成功的好范式**反而是链接期替换（Link-time Seam）：`control.c` vs `control_local.c`、`scene/control.c` vs `scene_local.c`、`dal.c` vs `dal_minimal.c`——**同一头文件、零 `#if`、由 CMake 决定链哪份 `.c`**。本方案就是把这一范式贯彻到底。

---

## 2. 闭环核查：`样品模拟数据.db` + 演示模式现状（复用）

已直接核查 [样品模拟数据.db](../db/样品模拟数据.db) 与 [control_demo.c](../../src/business/device/control_demo.c)、[control_local.c](../../src/business/device/control_local.c)、[debug.c](../../src/business/system/debug.c)，数据和演示控制闭环均已具备：

| 核查项 | 当前现状（实测） | 结论 |
| --- | --- | --- |
| 演示模式控制闭环 | `debug.c` 默认 `g_demo_mode = true`；`control_demo.c` 的 `demo_command_apply_locked()` 已实现属性校验、卷帘 `on_off ↔ percent` 派生联动、缺失属性补建、内存更新和通知发布 | 已就绪；`control_local.c` 已直接复用，无需改动 |
| `样品模拟数据.db` 表数据 | `hdl_device`=29（覆盖 29 种 SPK）、`hdl_favorite`=16、`hdl_space`=6、`hdl_space_map`=29、`hdl_config`=37、`LOG`=359；`hdl_alarm` / `hdl_schedule` / `hdl_sip_contact` / `hdl_sip_contact_sync` 均为 **0 行** | 与 7 表最小初始化 `dal_minimal.c` 完全吻合 |
| 场景页数据 | `hdl_scenes` = 0 行（当前可接受） | 场景页呈现空状态；后续如需测场景卡片再补夹具 |
| `hdl_config` 引导标记 | `welcome = 'false'`（`guide.c` 按 `value[0] != '\0'` 判为已完成引导） | 可直达首页，测试副本无需额外清洗 |

---

## 3. 目标架构：共享核心静态库 + 链接期组合根 + 双可执行目标

```text
                lvgl_core + app_png_assets + basic_* (只定义、只构建一次)
                                      │
                                      ▼
                    ┌───────────────────────────────────┐
                    │           business_core           │
                    │  纯本地：DAL(7表)/模型/主题/语言   │
                    │  control_demo / display_core      │
                    │  touch_core / 基础 notify 发布者   │
                    │  (无权访问 sdk/*、curl、ffmpeg)   │
                    └─────────────────┬─────────────────┘
                                      │
                                      ▼
                    ┌───────────────────────────────────┐
                    │              ui_core              │
                    │  根容器/主题/字体/首页/常用/场景   │
                    │  全部 26 个设备详情页/基础通知队列 │
                    │  (无权访问设置/网络/屏保/语控/云)  │
                    └────────┬─────────────────┬────────┘
                             │                 │
         ┌───────────────────┘                 └───────────────────┐
         ▼                                                         ▼
┌─────────────────────┐                                 ┌─────────────────────────┐
│    app_minimal      │                                 │           app           │
│ + profile_minimal   │                                 │ + profile_full          │
│ + dal_minimal       │                                 │ + dal_full / 产品业务   │
│ + control_local     │                                 │ + control.c (含 Link)   │
│ + scene_local       │                                 │ + scene/control.c       │
│ + app_stubs_minimal │                                 │ + setting/network/屏保  │
│ + display+input HAL │                                 │ + sdk/{cloud,link,      │
│                     │                                 │        voice,call}      │
│ (零重型 SDK 依赖)   │                                 │ + business_media + 全HAL│
└─────────────────────┘                                 └─────────────────────────┘
```

### 核心设计原则

1. **`src/` 中业务与 UI 零 `#if APP_FULL_BUILD`**：所有差异收敛为三种显式机制——**链接期同名实现替换**（`profile_*`、`dal_*`、`control_*`、`scene_*`）、**可选回调表（Hooks）**（运行时注册，未注册默认 `NULL`）、**空实现 Stub 文件**（仅 `profile_minimal` 链接）。
2. **CMake 目标图即架构防火墙**：`business_core` 与 `ui_core` 只接收基础库（`basic_*`、`link_client_cmd_sdk`、`zdb`、`sqlite3`、`lvgl_core`）的 include 路径与依赖；任何代码若偷偷 `#include` `cloud.h`、`voice.h`、`intercom.h` 或设置页内部头，**平时编完整版就会直接报错**。
3. **单一构建图、可同时产出两个目标**：在同一个构建目录里 `lvgl_core`、`app_png_assets`、`business_core`、`ui_core` 只编一次；`app` 和 `app_minimal` 并存，互不覆盖 `compile_commands.json`。
4. **不要用 `__attribute__((weak))` 做默认空实现**：在 SSD202 交叉工具链 + x86 双平台静态库场景下，弱符号容易在“漏链某 `.c`”时静默退化为空操作；坚持使用**显式 `profile_*.c` / `app_stubs_minimal.c`**，保证链接报错透明、`app_minimal.map` 符号归属清晰。
5. **HAL 开关与多目标解耦**：完整版需要全部 8 个 HAL 模块，最小版只链接 `LinuxHAL::display` 与 `LinuxHAL::input`。`src/hal/CMakeLists.txt` 按独立目标暴露 `LinuxHAL::display`、`LinuxHAL::input`、`LinuxHAL::all` 时，两者天然共存；若当前 `HAL_ENABLE_*` 仍是互斥全局选项，则先保持一个构建目录按 `BUILD_APP_MINIMAL` 切换，或同步去掉 `src/hal/CMakeLists.txt` 的互斥假设（优先让 `app_minimal` 仅显式链接 `LinuxHAL::display LinuxHAL::input`）。

---

## 4. 组合根契约（`app_profile.h` / `profile_full.c` / `profile_minimal.c`）

把分散在 `app.c`、`startup.c`、`signal.c`、`startup_trace.c`、`dal/init.c` 中的生命周期差异收口到一份极薄的装配契约，主入口文件保持**零宏、纯顺序流程**：

```c
/* src/app/app_profile.h — 组合根接口，由 profile_full.c 或 profile_minimal.c 各实现一份 */
typedef struct {
    const char* mode_name;                       /* "full" / "minimal"（供 startup_trace 输出） */
    bool (*before_init)(int argc, char** argv);  /* full: sync+sleep(2); minimal: no-op */
    const char* (*resolve_db_path)(int argc, char** argv); /* full: DATABASE_PATH; minimal: --db= 或默认 */
    bool (*after_db_init)(int gui_major, int gui_minor, int gui_patch); /* full: curl/version/hw_prepare; minimal: true */
    bool (*business_startup_extra)(void);        /* full: crash/watchdog/hw/audio/threadpool/datapool; minimal: true */
    void (*ui_register_port_hooks)(void);        /* full: 注册滚动暂停语音/触摸唤醒; minimal: NULL */
    void (*ui_register_extra_notifies)(void);    /* full: 注册其余 9 类通知; minimal: no-op */
    void (*ui_unregister_extra_notifies)(void);  /* 与注册对称 */
    void (*ui_home_register_extensions)(lv_obj_t* talkie_page); /* full: 下拉菜单+通话页签; minimal: 占位文案 */
    void (*ui_after_theme_init)(void);           /* full: 引导页/屏保/闹钟/看门狗定时器; minimal: 直接 ui_app_logic_init() */
    void (*ui_after_home_init)(void);            /* full: 设置/网络/升级/语控/水印/启动服务; minimal: 演示模式 */
    void (*ui_before_shutdown)(void);            /* full: 清理定时器和屏保; minimal: no-op */
    void (*services_stop)(void);                 /* full: intercom_stop + link_bridge_stop; minimal: no-op */
    void (*on_gui_fail)(void);                   /* full: hardware_stop; minimal: no-op */
    void (*on_hardware_shutdown)(void);          /* full: hardware_shutdown; minimal: no-op */
    void (*on_crash_signal)(int signum);         /* full: business_crash_log_crate; minimal: no-op */
} app_profile_t;

const app_profile_t* app_profile_get(void);
```

效果对比：
- `src/app/app.c` 里的 **10 处 `#if`** → **0 处**；
- `src/business/startup.c` 里的 **14 处 `#if`** → **0 处**（`--db=` 参数解析、演示模式强制开启、无 `sleep(2)` 只留在 `profile_minimal.c`，完全不污染正式版）；
- `src/business/signal.c` 里的 **3 处 `#if`** → **0 处**；
- `src/business/dal/init.c` 里的 **3 处 `#if`** → **0 处**（由 CMake 在 `dal.c` 与 `dal_minimal.c` 之间二选一，或各自提供同名 `dal_database_init()` / `dal_database_stop()`）；
- `src/business/system/startup_trace.c` 里的 **1 处 `#if`** → **0 处**（改读 `app_profile_get()->mode_name`）。

---

## 5. 现有 16 个文件 / 58 处 `#if APP_FULL_BUILD` 逐项清零清单

按当前仓库实测行号，把全部 58 处宏彻底消除的映射方案如下（目标：`grep -rn "APP_FULL_BUILD" src/` **归零**）：

| # | 文件（实测 `#if` 数 / 关键行） | 当前做法（泄漏点） | 优雅替代方案（零 `#if`） | 归属目标 |
| --- | --- | --- | --- | --- |
| 1 | [src/app/app.c](../../src/app/app.c)（10 处：L21/90/110/127/142/148/193/212/250/314） | 入口直接包含设置/网络/屏保/语控/alisls 头文件并按宏分叉 | 调用 `app_profile_get()` 生命周期钩子；定时器与屏保/设置/网络装配迁入 `profile_full.c` | `ui_core` + `profile_*` |
| 2 | [src/business/startup.c](../../src/business/startup.c)（14 处：L24/84/97/124/153/159/169/175/186/194/204/231/250/258） | 包含 cloud/link/voice/intercom/curl/datapool 等大量头文件，混入 `--db=` 解析与网关/天气/线程池宏分支 | 流程收口为 `app_profile_t`；`business_gateway_is_online` / `business_server_is_test` / `business_weather_snapshot_get` / `business_watchdog_*` / `business_async_task_submit` 由 `profile_full.c` 与 `app_stubs_minimal.c` 分别实现 | `business_core` + `profile_*` |
| 3 | [src/business/signal.c](../../src/business/signal.c)（3 处：L7/50/66） | 直接 `#include "hal.h"` 与 `"crash.h"` | 通过 `on_hardware_shutdown` / `on_crash_signal` 回调或统一 stub 实现 | `business_core` + `profile_*` |
| 4 | [src/business/dal/init.c](../../src/business/dal/init.c)（3 处：L4/20/34） | `#if` 切换 `dal_init` / `dal_init_minimal` | 统一由 `dal.c` 与 `dal_minimal.c` 直接实现同名 `dal_database_init()` / `dal_database_stop()`，删除 `init.c` 中宏 | `profile_full` / `profile_minimal` |
| 5 | [src/business/system/startup_trace.c](../../src/business/system/startup_trace.c)（1 处：L33） | `#if` 打印 `"full"` / `"minimal"` | 改为传入或读取 `profile->mode_name` | `business_core` |
| 6 | [src/business/context.h](../../src/business/context.h)（2 处：L10/48） | 全局公共头暴露 `DATAPOOL_T* link_recv_pools` / `link_send_pools` | 迁回 `src/business/link/` 内部头文件（`business_core` 不应感知链路缓冲池） | `business/link`（私有） |
| 7 | [src/business/system/debug.c](../../src/business/system/debug.c)（4 处：L10/34/72/201） | 直接调用 `alisls_log_add()`、`business_system_reboot()` | 抽薄接口 `business_cloud_log_add()` 与 `business_system_reboot()`；最小版在 `app_stubs_minimal.c` 落盘 `LOGGER_INFO` / 返回 no-op | `business_core` + `stub` |
| 8 | [src/business/system/language.c](../../src/business/system/language.c)（4 处：L22/454/541/788） | 直接调 `notify_common_event()` 与 `business_system_reboot()` | `notify_common_event()` 和 `business_system_reboot()` 走最小版空实现；去掉 `language.c` 中全部 `#if` | `business_core` + `stub` |
| 9 | [src/business/device/music.c](../../src/business/device/music.c)（1 处：L12） | `#if` 包裹 `notify_music_event()` | 无条件调用 `notify_music_event()`；最小版在 `app_stubs_minimal.c` 提供空函数 | `business_core` + `stub` |
| 10 | [src/business/device/spk.c](../../src/business/device/spk.c)（1 处：L6） | 直接 `#include "voice/voice.h"` 并用 `SPK_VOICE_CB` 宏切 `NULL` | 彻底移除 `spk.c` 对 `voice.h` 的依赖；改为由 `voice` 初始化时按 SPK 注册语控解析表（或单独的 `spk_voice_map.c` 仅编入 `profile_full`） | `business_core` + `profile_full` |
| 11 | [src/app/notify/notify.c](../../src/app/notify/notify.c)（2 处：L172/196） | `#if` 控制其余 9 类通知的注册/注销 | 只保留 4 类核心通知在 `ui_core`，其余 9 类收口到 `profile->ui_register_extra_notifies()` / `ui_unregister_extra_notifies()` | `ui_core` + `profile_*` |
| 12 | [src/app/home/home.c](../../src/app/home/home.c)（3 处：L8/92/166） | 直接 `#include "dropdown.h"` / `"intercom.h"`，硬编码通话页占位 | 改为调用 `profile->ui_home_register_extensions(talkie_obj)`；`dropdown`、`intercom` 与占位 label 各自归属 `profile_full.c` / `profile_minimal.c` | `ui_core` + `profile_*` |
| 13 | [src/app/home/sync.c](../../src/app/home/sync.c)（4 处：L6/203/351/544） | 直接调 `ui_setting_space_flex()`、`ui_setting_local_flex()` 并定义 `ui_talkie_set()` | 把 `ui_talkie_set()` 移入 `src/app/home/intercom.c`（仅 `profile_full`）；设置页空间/本机位置同步改为可选 `ui_setting_sync_hooks_t`（未注册即跳过） | `ui_core` + `profile_full` |
| 14 | [src/app/space/space.c](../../src/app/space/space.c)（1 处：L111） | 直接调设置页 `ui_space_set_select_all_icon_status()` | 并入上述可选 UI 回调钩子，空间模块不再感知设置页 | `ui_core` |
| 15 | [src/app/ui_basic.c](../../src/app/ui_basic.c)（2 处：L12/152） | 直接 `#include "keysound.h"` 并调 `business_keysound_play()` | 改为统一弱耦合钩子或 `app_stubs_minimal.c` 提供 `business_keysound_play()` 空实现 | `ui_core` + `stub` |
| 16 | [src/app/device/air_condit_xlan.c](../../src/app/device/air_condit_xlan.c)（3 处：L18/239/1075） | 直接 `#include "src/business/cloud/cloud.h"` 调 `air_qingluan_*` | 新增中立接口 `business_air_errcode_has_error()` / `business_air_errcode_query()`：`profile_full` 转发云端，`app_stubs_minimal.c` 固定返回 `false` / `NULL` | `ui_core` + `stub` |

> 注：以上 16 个文件合计 **58 处 `#if APP_FULL_BUILD`**（含 `#if !APP_FULL_BUILD`）。全部迁完后，`src/app/device/`、`src/app/home/`、`src/app/space/`、`src/business/` 中**没有任何文件再感知编译形态**。

---

## 6. `CMakeLists.txt` 重构蓝图（消除 300 行重复）

将现有 `if(NOT APP_FULL_BUILD) ... return() endif()` 拆成**一份公共定义 + 两个瘦身装配块**：

```cmake
# 1. 公共部分（永远只写一次）
#    - 平台检测、Freetype、app_version.h、sync_compile_commands
#    - import_basic_sdk(logger timer errno cjson list utils db watchdog)
#    - import_prebuilt_sdk(link_client_cmd_sdk)
#    - lvgl_core + ExternalProject_Add(png_assets_external) + app_png_assets
#    - 统一编译选项函数：apply_project_compile_options(<target>)

# 2. 公共核心静态库（编译器强制隔离：不得包含 sdk/*、cloud、voice、call、ffmpeg、curl 路径）
add_library(business_core STATIC ${BUSINESS_CORE_SOURCES})
target_include_directories(business_core PUBLIC
    "${ROOT_DIR}" "${ROOT_DIR}/src"
    "${ROOT_DIR}/lib/link_client_cmd_sdk/include"
    "${ROOT_DIR}/lib/sqlite3/include" "${ROOT_DIR}/lib/zdb/include"
)
target_link_libraries(business_core PUBLIC
    basic_logger basic_utils basic_timer basic_errno basic_cjson
    basic_db basic_list basic_watchdog link_client_cmd_sdk zdb sqlite3
)

add_library(ui_core STATIC ${UI_CORE_SOURCES})
target_link_libraries(ui_core PUBLIC
    business_core lvgl_core app_png_assets Freetype::Freetype
)

# 3. 目标 A：app_minimal（最小 UI 闭环）
add_executable(app_minimal
    src/main.c
    src/app/profile/profile_minimal.c
    src/business/profile/app_stubs_minimal.c
    src/business/dal/dal_minimal.c
    src/business/device/control_local.c
    src/business/scene/scene_local.c
    ${UI_PLATFORM_PORT_SRC}
)
target_link_libraries(app_minimal PRIVATE
    ui_core LinuxHAL::display LinuxHAL::input pthread m dl
)
target_link_options(app_minimal PRIVATE "-Wl,-Map=${CMAKE_BINARY_DIR}/app_minimal.map")

# 4. 目标 B：app（完整产品版；按需或默认开启，支持 BUILD_FULL_APP=ON）
if(BUILD_FULL_APP)
    # 仅此处导入 curl / ffmpeg / baresip / basic_httpclient / sdk/{cloud,voice,link,call}
    add_executable(app
        src/main.c
        src/app/profile/profile_full.c
        ${APP_FULL_ONLY_SOURCES}
        ${UI_PLATFORM_PORT_SRC}
    )
    target_link_libraries(app PRIVATE
        ui_core LinuxHAL::all
        cloud_sdk Voice::SDK Link::sdk Call::sdk
        business_media business_sip_h264_codec app_media_lvgl
        # 其余完整版依赖 ...
    )
endif()
```

### 相比旧方案的直接收益
- **零重复**：`lvgl_core`、`png_assets_external`、`import_basic_sdk`、RPATH、警告参数只维护一份；
- **零反向排除**：不再需要 `GLOB_RECURSE` 后再用 `REMOVE_ITEM` 手动剔除 `dal_minimal.c`、`control_local.c`、`scene_local.c`；
- **物理隔离验证**：只要 `BUILD_FULL_APP=OFF` 时连 `curl`/`ffmpeg`/`baresip` 都不查找，依然支持无重型 SDK 环境独立编译 `app_minimal`；而平时开着 `BUILD_FULL_APP=ON` 时，同一构建目录里还能**一次编出 `app` + `app_minimal`**，方便同板 A/B 对比且不破坏 `compile_commands.json`；
- **预设简化**：保留既有 `ssd202-release` / `linux-amd64-debug`（默认可同时编 `app` 与 `app_minimal`），另提供 `ssd202-minimal-release` / `linux-amd64-minimal-debug`（设 `BUILD_FULL_APP=OFF`，验证无重型 SDK 环境下独立构建）。

> 实施提示：需同步确认 `src/hal/CMakeLists.txt` 中 `LinuxHAL::display` 与 `LinuxHAL::input` 是否可以独立被 `app_minimal` 链接而不把 `audio/network/sensor/system/video/voice` 的重型库传递进来（若 `LinuxHAL::all` 与单模块目标是分开定义的，直接分别链接即可）。

---

## 7. 长期演进：与 `sdk/*` 重构合流为 Feature Backend

等 `sdk/cloud`、`sdk/link`、`sdk/voice`、`sdk/call` 独立化稳定后，本方案无需推翻，可以自然升级为统一的能力后端模型（与当前 [CMakeLists.txt](../../CMakeLists.txt#L833-L837) 已有的 `VOICE_BACKEND=stub/iflytek` 一致）：

| 维度 | 当前 `APP_FULL_BUILD` | 过渡态（本方案：双目标 + 组合根） | 终极态（Feature Backend） |
| --- | --- | --- | --- |
| 业务/UI 宏数量 | 16 文件 / 58 处 | **0 处** | **0 处** |
| CMake 重复代码 | ~300 行双份分支 | **0 重复** | **0 重复** |
| 编译期边界检查 | 仅 `OFF` 时暴露 | **`business_core`/`ui_core` 常态强制隔离** | 每个 SDK 边界独立强制隔离 |
| 中间诊断形态（如 UI+Link 无语控） | 不支持 | 通过新增 `profile_*.c` 即可组合 | `LINK_BACKEND=real`, `VOICE_BACKEND=stub` 等任意组合 |

---

## 8. 埋点、分阶段实施与板端 A/B（保留）

### 8.1 单调时钟埋点（A/B 共用）

复用现有 [startup_trace.c](../../src/business/system/startup_trace.c) 的 `CLOCK_MONOTONIC` 打点（唯一改动是将 `mode=%s` 改为读取 `app_profile_get()->mode_name`）：

| 时间戳字段 | 打点位置 | 说明 |
| --- | --- | --- |
| `t_entry` | `ui_app_startup()` 第一行 | 完整版同时记 `t_after_sleep2` 剥离 `sleep(2)` |
| `t_db_ready` | `dal_database_init()` 返回后 | DB 打开及建表耗时 |
| `t_model_ready` | `business_logic_init()` 返回后 | 5 类模型恢复耗时 |
| `t_first_flush` | `evt_handler_lvgl_display_flush()` 首次进入 | LVGL 首帧渲染完成 |
| `t_first_present` | `evt_handler_lvgl_frame_presented()` 首次触发 | 驱动首次成功提交/翻页 |
| `t_interactive` | 首页建完后下一次 `lv_timer_handler()` 返回 | 可交互里程碑 |

### 8.2 分阶段重构工单

| 阶段 | 工作内容 | 放行条件 |
| --- | --- | --- |
| R1 CMake 去重与静态库边界 | 抽出 `business_core`、`ui_core` 公共部分；合并 `if(NOT APP_FULL_BUILD)` 重复块；保留 `app_minimal` 与 `app` 双目标（先允许过渡期暂存宏） | `linux-amd64` 与 `ssd202` 均能同时构建 `app` 和 `app_minimal`；`BUILD_FULL_APP=OFF` 不查找重型 SDK |
| R2 组合根落地 | 新增 `app_profile.h`、`profile_full.c`、`profile_minimal.c`、`app_stubs_minimal.c`；先清零第 5 节 #1～#5（`app.c` / `startup.c` / `signal.c` / `dal/init.c` / `startup_trace.c` 共 31 处 `#if`） | 入口文件零 `#if`；`app_minimal --db=<副本>` 冒烟进首页且功能不变 |
| R3 业务与 UI 解耦清零 | 清零第 5 节 #6～#16（共 27 处 `#if`），将 `context.h` 中 `link_*_pools` 迁回 `business/link`，移除 `spk.c` 对 `voice.h`、`air_condit_xlan.c` 对 `cloud.h` 的直接依赖 | `grep -rn "APP_FULL_BUILD" src/` **输出为空**；`readelf -d` 与 `app_minimal.map` 证实零 Link 传输/SIP/Voice/Cloud/Curl/FFmpeg 符号 |
| R4 回归与板端 A/B | 用 `样品模拟数据.db` 工作副本验证 29 设备/6 房间/16 收藏、调光与卷帘联动、收藏持久化；同板交替跑 `app` 与 `app_minimal` 采集启动耗时、P50/P95 帧间隔、触摸延迟、RSS、`/proc/<pid>/maps`、`task`、`fd` | 完整版业务回归零退化；最小版无生产库写入；输出对比报告 |

### 8.3 板端隔离部署与回退（不变）

- **同板 A/B**：`app` 与 `app_minimal` 放独立目录、独立测试 DB 工作副本交替运行，固定电源/亮度/资源哈希/480×480 ARGB8888 双全屏缓冲与 5 ms 主循环；冷启动对比中单独列示 `app` 的 `sleep(2)`。
- **隔离运行**：禁止覆盖 `/customer/hdlSourceMini/LV_4_INCH_SCREEN_DB_V1.001.1.db` 或生产二进制；测试前停原服务，禁止两进程同时占用 `/dev/fb0` 与 `/dev/input/event0`。
- **一键回退**：板端停 `app_minimal`、拉起原 `app` 服务即完成回退；不改动生产库结构。

---

## 9. 待确认决策

| 编号 | 决策项 | 建议 |
| --- | --- | --- |
| UI-R01 目标命名 | 双目标是否命名为 `app` + `app_minimal`（替换单目标 `APP_FULL_BUILD`） | 建议采用；同时支持 `BUILD_FULL_APP=OFF` 在无重型 SDK 环境下单独编 `app_minimal` |
| UI-R02 组合根接口 | 采用 `app_profile_t` 集中装配生命周期（第 4 节） | 建议采用，避免入口文件再次被拆散 |
| UI-R03 零宏验收红线 | 以 `grep -rn "APP_FULL_BUILD" src/` 输出为空作为 R3 完成标准 | 建议采用，从根源防止宏回潮 |
| UI-R04 HAL 多目标共存 | 是否在 R1 顺手校验/调整 `src/hal/CMakeLists.txt`，使 `LinuxHAL::display` / `LinuxHAL::input` 可与 `LinuxHAL::all` 同目录共存 | 建议在 R1 核查，若改动面小则同步完成，否则先按 preset 分目录构建 |
