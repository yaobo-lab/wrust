# 最小业务依赖 UI：板端性能版执行计划（待审核）

**要交付的不是另一套 UI，而是同一套产品页面的第二种装配方式。** 正式版 `app` 保持现状；拟新增 `ui_perf` 可执行目标，使用真实 SQLite（支持传入 [样品模拟数据.db](../db/样品模拟数据.db) 工作副本）、演示模式（`business_is_demo_mode()`）、模型、图片字体、LVGL 和板端显示触摸，实现“**UI 与业务分离 + 最小数据库依赖 + 模拟数据 + 演示模式闭环**”，不需要语控、通话、Link、云服务或其 SDK 才能配置、链接、启动。本文只安排改造，不表示目标已存在。实施不以五份 HAL/SDK 重构先完成为前置条件。

### 闭环核查：`样品模拟数据.db` + 演示模式是否已具备

已直接核查 [样品模拟数据.db](../db/样品模拟数据.db) 与 [control.c](../../src/business/device/control.c#L90-L157)、[debug.c](../../src/business/system/debug.c#L17-L54)，结论是**架构方向和数据均已具备闭环条件**，具体现状如下：

| 核查项 | 当前现状（实测） | 闭环判定与改造要求 |
| --- | --- | --- |
| 演示模式控制闭环 | `debug.c:18` 默认 `g_demo_mode = true`；`control.c:110–139` 的 `demo_command_apply_locked()` 已实现属性校验、卷帘 `on_off ↔ percent` 派生联动、缺失属性补建、内存更新和通知发布 | **已具备核心逻辑**，但不能用简化版 `business_device_apply_link_update()` 替代（否则会丢派生联动和自动补建）；需在 3.3 直接拆出 `demo_command_*` |
| `样品模拟数据.db` 表数据 | `hdl_device`=29、`hdl_favorite`=16、`hdl_space`=6、`hdl_space_map`=29、`hdl_config`=37、`LOG`=359；`hdl_alarm` / `hdl_schedule` / `hdl_sip_contact` / `hdl_sip_contact_sync` 均为 **0 行** | **最小数据库范围吻合**，`dal_init_minimal()` 只建 7 张必需表即可完整加载 |
| 场景页数据 | `hdl_scenes` = 0 行（当前可接受） | 可直接运行；直跑时场景页呈现空状态，后续如需测场景卡片再补充夹具 |
| `hdl_config` 引导标记 | `welcome = 'false'`（`guide.c` 按 `value[0] != '\0'` 判为已完成引导，可直达首页） | 已满足直达首页要求，当前测试副本不做额外字段清洗 |

## 一、最低保留清单：以页面行为决定，不按目录整包搬运

| 能力 | 性能版保留 | 裁掉什么 / 用户操作怎么处理 |
|---|---|---|
| 页面和交互 | 正式版根容器、主题、字体图片、滑动容器、常用/设备/场景页及首批设备详情、事件循环与最小 UI 通知队列（仅 `space`、`device`、`scene`、`device_attr`） | 首页 `ui_home_init()` 当前还会初始化 `ui_dropdown_init()`（下拉面板含亮度/音量/温湿度/网络图标）和 `ui___lst_talkie_init()`（通话页）。建议通话页保留等尺寸静态页签并标明未提供服务，不注册来电、动画或后台轮询；下拉面板保留静态/纯显示骨架或按白名单仅保留本地显示项。语音、绑定、网络、升级设置入口由页面注册表禁用，不假装联网成功 |
| 本地基础数据 | `business/dal` 的 SQLite 打开/建表/关闭、引导配置、设备与属性、场景、空间与绑定、收藏；保留现有模型生命周期、排序、选择和查询 | 不让 `app` 写 SQL，不把云同步、账号、SIP 联系人或网络配置读取作为建首页前置。首版可保留兼容表结构，无需先删表；但需注意 `dal_init()` 当前会无条件调用 `dal_tables_init()`（含 `dal_schedule_migrate_legacy()`、`dal_sip_contact_tables_init()`）与 `dal_restore_factory_settings()`（引用 `dal_intercom_sip_cloud_config_save()`），须剥离或提供本地最小初始化路径避免反向拖入对讲/定时业务 |
| 简单业务 | 离线房间切换、打开详情、收藏增删和重启回读；页面经业务接口读取设备状态 | 设备操作走性能版的本地适配器，只修改内存属性并发原业务通知，不落到真实协议发送；设备离线模拟明确标识。场景可浏览，真实执行禁用。不在各页面散落条件编译，不以总返回成功的空函数掩盖缺失能力 |
| 板端必需设施 | `app → business` 薄显示/输入接口 `→ LinuxHAL::display / LinuxHAL::input`（`src/hal/CMakeLists.txt` 已模块化），只选 framebuffer、触摸、时基和经验证必需的亮屏路径；保留必要锁、分配器和本地错误日志 | 不整包保留 `business/hal.c`（其中混入温湿度轮询线程、功放、传感器和诊断接口）。排除录音、功放、解码、传感器监控、网络发现、重启、诊断服务；背光如由部署环境保证，须在冷启动证明，不让计时靠后台服务碰巧点亮 |
| 产品运行服务 | 无 | 不配置、不链接、不加载语控、SIP/媒体、Link、云、MQTT、远程日志和升级后端；不要用断网、关闭 UI 开关或 x86 驱动提前返回代替实际裁剪 |

## 二、代码切点与启动顺序

1. **拆启动装配与退出路径**：`src/main.c → src/app/app.c:ui_app_startup()` 先走 `business_init()`，其中硬编码 `sync(); sleep(2);`、默认 `DATABASE_PATH`，且混有 SDK、HTTP、硬件准备和数据库。`business_startup()` 另有崩溃日志、看门狗、功放、音频、传感器和线程池，`ui_app_logic_init()` 在引导完成或欢迎页确认后还会注册语音动画、建其他页面、调 `business_services_start()`。从 `src/business/startup.c` 分离本地初始化、模型恢复、产品服务三个职责；同时为 `ui_perf` 提供独立退出路径，避免复用 `src/business/signal.c:safe_exit()` 中无条件调用的 `business_services_stop()`（停 SIP）和 `hardware_shutdown()`（关功放/强制关背光）。两个入口组合公共步骤，不在老入口上加一个跳过首页的布尔开关。新入口放在现有递归收集范围外或改为显式源清单，避免第二个 `main()` 混进正式版。
2. **保留显示输入真实成本**：`src/app/basic/lvgl_port_ssd20x.c` 当前直接引用 `voice_pause()`、调试触摸 `ui_debug_touch_is_enable()`、屏保 `ui_is_screensavers()` / `ui_force_wakeup()` 及字体样式；剥离产品交互钩子，默认不注册，不让公共端口反向拉语控或屏保。`src/business/system/display.c` 把帧提交与亮度/传感器职责分开（当前文件同时包含 `hal_sensor_set_event_callback`、`alisls_log_add`），`src/business/hal.c` 只抽出触摸入口。直接复用 `src/hal/CMakeLists.txt` 既有的 `LinuxHAL::display`（`comm_display.c`、`${HAL_SOURCE_PREFIX}_{fbdev,backlight,display_power,check}.c`、`comm_{brightness,display_power,display_check}.c`）与 `LinuxHAL::input`（`${HAL_SOURCE_PREFIX}_touch.c`），通过关闭其余 `HAL_ENABLE_*` 开关避免编入无关 HAL。注意 `src/hal/display/CMakeLists.txt` 当前仍依赖 `pthread`、`pkg_logger`、`pkg_utils`、`pkg_list`、`pkg_timer`、`pkg_watchdog`，并在 SSD20X 下链接 `mi_sys`、`mi_disp`、`mi_panel`；这些需列入性能版基础依赖白名单，并保持首帧亮屏时序，不在 app 直接打开设备节点。
3. **先恢复模型再建页面**：打开性能版专用 DB → 初始化 LVGL/端口和最小通知 → 准备字体主题 → 依次恢复设备、场景、空间、空间绑定、收藏 → 建页、同步当前房间 → 同一主循环运行。完整引导分支见 `src/app/help/welcome.c`；性能版用已完成引导的夹具直达首页，不启动绑定。`src/business/system/guide.c` 判的是 `welcome` 值非空（`value[0] != '\0'`），别写按布尔真值判断的新实现。必要步骤失败要报告并逆序释放，不沿用忽略返回值的做法。退出时先停事件来源和定时器，清空队列、销毁页面，再释放模型、输入/显示、数据库（背光是否保持由部署验证决定）。
4. **划出编译边界**：根 `CMakeLists.txt` 对 `app` 广泛 `GLOB_RECURSE` 收集 `src/*.c` 与 `resource/*.c`，且在构建目标前就无条件执行 `import_prebuilt_sdk(...)` 校验全部 14 个预编译 SDK 以及 FFmpeg/Pulse/Curl 查找。拟新增独立配置入口或最小配置模式（如 `-DUI_PERF_ONLY=ON`），显式列出 `ui_perf` 的页面、DAL、模型、端口和直接库依赖；完整产品专用查找、导入、媒体子目标均放到正式版分支。图片资源可复用既有 `png_assets_external` / `app_png_assets` 独立 Ninja 缓存。可参考仓库已有独立目标 `lvgl_home_test`、`lvgl_ssd202_port_test`、`lvgl_resource_test` 的组织方式。共享源码不复制。只隐藏菜单但还编译 `src/app/voice/ai.c`，仍会引用 `voice_settings_*`；同样需把 `src/app/notify/notify.c` 中注册的 13 类通知收敛为最小集合，避免编译 `src/app/notify/intercom.c` 和 `music.c` 把对讲/媒体符号拖进来，不用全业务库解未定义符号。

## 三、代码级改造做法（建议实现方式）

以下示例给出各切点的落地形状，函数名可在实施时微调，但分层和依赖方向保持不变。

### 3.1 拆分启动与退出入口

现有 `src/business/startup.c` 把配置、日志、数据库、`curl`、`hardware_prepare()`、功放、传感器、线程池和云/语控/对讲服务串在一条链路里；`src/business/signal.c:safe_exit()` 又无条件调用 `business_services_stop()` 和 `hardware_shutdown()`。

建议做法：**不改现有 `app` 入口语义**，在 `src/business/startup.c` 中把可复用的本地步骤抽成独立函数，再新增 `src/ui_perf_main.c`（放到递归收集目录外，或改为显式源清单）：

```c
/* src/business/startup.h — 新增最小本地入口声明（原接口保持不变） */
bool business_local_init(const char* db_path, system_shutdown_handler_t ui_shutdown);
void business_local_model_init(void);   // 等价于当前 business_logic_init() 的五步顺序
void business_local_shutdown(void);     // 只停本地显示/输入、关 DB，不调 intercom_stop() / 功放

/* src/business/startup.c — 拆出公共模型恢复与本地初始化 */
void business_local_model_init(void) {
    business_device_init();
    business_scene_init();
    business_space_init();
    business_space_binding_init();
    business_favorite_init();
}

/* src/ui_perf_main.c — 性能版独立入口（避免与 src/main.c 冲突） */
int main(int argc, char** argv) {
    const char* db_path = parse_db_path_arg(argc, argv);  // 强制要求显式传入测试夹具路径
    if (!db_path || !business_local_init(db_path, ui_perf_app_shutdown)) {
        return EXIT_FAILURE;
    }
    lv_init();
    if (!ui_lvgl_port_init()) { goto fail_lvgl; }
    if (!ui_perf_notify_init()) { goto fail_port; }
    if (!resource_fonts_init()) { goto fail_notify; }

    ui_selected_device_init();
    ui_selected_scene_init();
    ui_theme_init();
    ui_perf_root_create();        // 复用 480×480 根容器设置
    business_local_model_init();  // 先恢复模型，再建页
    ui_perf_home_init();          // 常用/设备/场景 + 通话占位页签
    ui_sync_one_room_space();

    while (!system_shutdown_requested()) {
        pthread_mutex_lock(&g_lvgl_lock);
        lv_timer_handler();
        pthread_mutex_unlock(&g_lvgl_lock);
        usleep(5000);
    }

    ui_perf_app_shutdown();       // 先注销通知/定时器、销毁页面，再释放端口
    business_local_shutdown();    // 最后关闭 SQLite 和必要硬件句柄
    return EXIT_SUCCESS;
fail_notify:
    ui_perf_notify_deinit();
fail_port:
    ui_lvgl_port_deinit();
fail_lvgl:
    lv_deinit();
    business_local_shutdown();
    return EXIT_FAILURE;
}
```

关键点：
- `business_local_init()` **不要**复制 `business_init()` 里的 `sync(); sleep(2);` 和 `network_curl_init()`。
- 失败路径按逆序释放，避免只 `return false` 泄漏显示/触摸设备句柄。
- 信号处理只置 `volatile sig_atomic_t` 退出标志，主循环退出后由 UI 线程统一清理。

### 3.2 剥离 `lvgl_port_ssd20x.c` 的产品钩子

当前 [lvgl_port_ssd20x.c](file:///data/code/sourcemini/src/app/basic/lvgl_port_ssd20x.c#L1-L13) 直接 `#include` 了 `voice.h`、`screensaver.h`、`debug.h` 和 `fonts.h`，导致公共显示端口反向依赖产品模块。

建议做法：引入可选钩子表，**默认全为 `NULL`**，正式版在 `ui_app_startup()` 中注册，性能版不注册：

```c
/* src/app/basic/lvgl_port.h */
typedef struct {
    void (*on_scroll_changed)(bool scrolling);   // 正式版接 voice_pause
    void (*on_touch_pressed)(void);              // 正式版接屏保唤醒
    void (*on_touch_sample)(const lv_indev_data_t* data); // 正式版接调试十字线
} ui_lvgl_port_hooks_t;

void ui_lvgl_port_set_hooks(const ui_lvgl_port_hooks_t* hooks);
```

改造 `lvgl_port_ssd20x.c` 中的对应位置：
- `sync_scroll_pause(bool scrolling)`：仅在 `g_hooks.on_scroll_changed != NULL` 时调用。
- `evt_handler_touch_pressed()`：仅在 `g_hooks.on_touch_pressed != NULL` 时调用。
- `update_touch_marker()`：整块移到正式版调试模块，由 `g_hooks.on_touch_sample` 触发；端口本身不再 `#include "resource/fonts.h"` 和 `debug.h`。

同时拆开 [src/business/system/display.c](file:///data/code/sourcemini/src/business/system/display.c#L1-L60)：
- 将 `business_display_init / submit / set_ui_visible / deinit / set_presented_callback` 单独放到仅依赖 `src/hal/include/display.h` 的薄文件中（如 `display_core.c`），移除对 `alisls.h`、`sensor.h`、`context.h` 和 `dal/config.h` 的 `#include`。
- 将 `brightness_changed()`、`sensor_event()`（引用 `hal_sensor_*` 和 `alisls_log_add`）留在正式版文件 `display_product.c`，性能版只编 `display_core.c`。
- 从 [src/business/hal.c](file:///data/code/sourcemini/src/business/hal.c#L176-L203) 抽出 `hardware_touch_init / read / deinit` 为独立 `touch_core.c`，避免拖入温湿度轮询线程 `sensor_status_thread_entry()` 和 `hal_audio_amplifier_init()`。

```c
/* src/app/basic/lvgl_port_ssd20x.c — 改造后剥离产品头文件 */
static ui_lvgl_port_hooks_t g_hooks = {0};

void ui_lvgl_port_set_hooks(const ui_lvgl_port_hooks_t* hooks) {
    g_hooks = hooks ? *hooks : (ui_lvgl_port_hooks_t){0};
}

static void sync_scroll_pause(bool scrolling) {
    if (g_scroll_paused != scrolling) {
        g_scroll_paused = scrolling;
        if (g_hooks.on_scroll_changed != NULL) {
            g_hooks.on_scroll_changed(scrolling); /* 正式版接 voice_pause */
        }
    }
}

static void evt_handler_touch_pressed(lv_event_t* event) {
    (void)event;
    if (g_hooks.on_touch_pressed != NULL) {
        g_hooks.on_touch_pressed(); /* 正式版接 ui_force_wakeup */
    }
}
```

### 3.3 复用演示模式实现本地内存控制闭环（不改设备详情页）

设备详情页通过 [src/business/device/control.h](file:///data/code/sourcemini/src/business/device/control.h) 的 `business_device_command_send(device, command)` 下发控制；仓库 [control.c](file:///data/code/sourcemini/src/business/device/control.c#L90-L157) **已经内置完整演示模式**（`debug.c:18` 默认 `g_demo_mode = true`）：
- `demo_command_update_init()`：转换字符串/整数/浮点/布尔属性并校验 `isfinite`；
- `demo_command_derived_init()`：卷帘幕布（`DEVICE_SPK_AV_SCREEN_ROLLER`）`on_off ↔ percent` 联动；
- `demo_command_apply_locked()`：先预检整批属性 → `business_device_ensure_attr_locked()` 自动补建缺失属性 → `business_device_standard_update_locked()` 写内存 → `notify_device_attr_event()` 发单次通知。

真正拖入 Link 的只有 `control.c:15–16` 的 `#include` 和 `155–195` 行的 `link_gateway_is_online()` / `link_device_command_async_send()` / `link_cmd_device_attr_get()`。因此建议**不要重写一套简化的内存更新**，而是把演示逻辑抽成公共 `control_demo.c`（或保留 `control.c` 中 `demo_command_*` 并在 `ui_perf` 改链 `control_local.c`）：

1. **链接期替换实现**：在 `ui_perf` 目标中编入 `control_demo.c` + `control_local.c`，不编 `link/*`：
   ```c
   /* src/business/device/control_local.c — 仅用于 ui_perf 目标 */
   device_control_result_t business_device_command_send(DEVICE_T* device, const device_cmd_t* command) {
       if (!device || device->device_id[0] == '\0' || device_cmd_validate(command) != DEVICE_CMD_RESULT_OK) {
           return DEVICE_CONTROL_RESULT_INVALID_ARGUMENT;
       }
       /* 复用 control.c:110–139 的完整演示逻辑（含卷帘联动、缺失属性补建与通知） */
       if (command->operation == DEVICE_CMD_OPERATION_PROPERTY_WRITE) {
           return demo_command_apply_locked(device, command);
       }
       return DEVICE_CONTROL_RESULT_UNSUPPORTED;
   }

   bool business_device_command_read_attrs(DEVICE_T* device) {
       (void)device;
       return false;  // 明确返回不支持主动读取，不发网络请求、不假装成功
   }

   bool business_device_command_refresh_by_id(DEVICE_T* device) {
       (void)device;
       return false;
   }
   ```
2. **头文件解耦（后续或同步做）**：`control.h` 第 12 行 `#include "link_client_cmd_sdk/command.h"` 引入了 `device_cmd_t`。若希望连 `link_client_cmd_sdk/include` 都不出现在性能版编译环境，将纯数据结构 `device_cmd_t` 迁入公共头文件（如 `src/business/device/cmd_types.h`），`link_client_cmd_sdk` 与 `control_local.c` 共用该定义。

### 3.4 通知队列与首页子页收敛

1. **最小通知注册**：对照 [src/app/notify/notify.c](file:///data/code/sourcemini/src/app/notify/notify.c#L170-L182)，正式版注册了 13 类回调。性能版 `ui_perf_notify_init()` 沿用同一套 `ui_app_notify_task_queue_add()` 和 5 ms LVGL 消费定时器，只注册：
   ```c
   notify_register_space_event(ui_event_space, NULL);
   notify_register_device_event(ui_event_device_event, NULL);
   notify_register_scene_event(ui_event_scene, NULL);
   notify_register_device_attr_event(ui_event_device_attr, NULL);
   ```
   对应只编 `notify.c`、`space.c`、`device.c`、`scene.c`，不编 `intercom.c`、`music.c`、`system.c`。
2. **首页与通话占位页**：在 `ui_home_init()` 中，前 3 个页签继续调用 `ui___com_init(obj)`、`ui___lst_device_init(obj)`、`ui___lst_scenes_init(obj)`；第 4 个页签改为可注入/可替换的占位实现：
   ```c
   /* ui_perf 下替换 ui___lst_talkie_init(obj)，保持 480×480 等尺寸 */
   void ui_perf_talkie_placeholder_init(lv_obj_t* parent) {
       lv_obj_t* label = lv_label_create(parent);
       lv_label_set_text(label, "通话服务未启用（性能测试版）");
       lv_obj_center(label);
   }
   ```
   `ui_dropdown_init()` 中对亮度、音量、温湿度、网络图标的调用通过能力表跳过或展示静态值，避免反向引用 `hal_audio_*`、`hardware_sensor_*`、`network_*`。
3. **场景防误执行**：场景卡片点击回调统一调用 `business_scene_execute()`，在 `ui_perf` 目标里由本地桩实现直接提示/记录“性能版禁用场景执行”并返回不支持状态，不在卡片 UI 文件里写 `#ifdef UI_PERF`。

### 3.5 DAL 启动路径解耦

[src/business/dal/init.c](file:///data/code/sourcemini/src/business/dal/init.c#L12-L19) 的 `dal_database_init(const char* path)` 已经接收外部路径，真正挡路的是 [src/business/dal/dal.c](file:///data/code/sourcemini/src/business/dal/dal.c#L30-L59) 中的两处：
- `dal_tables_init()` 无条件初始化 `dal_schedule_migrate_legacy()`、`dal_sip_contact_tables_init()`；
- `dal_restore_factory_settings()` 直接调用 `dal_intercom_sip_cloud_config_save()`。

建议在 `dal.c` 中新增一个只初始化 UI 必需表的轻量入口，供 `business_local_init()` 调用：
```c
bool dal_init_minimal(const char* path) {
    if (!path || path[0] == '\0') return false;
    DB_CONF_T cfg = db_conf_default();
    if (strlen(path) >= sizeof(cfg.path)) return false;
    memcpy(cfg.path, path, strlen(path) + 1);
    if (!db_init(&cfg)) return false;
    if (dal_log_table_init() != DAL_OK ||
        dal_config_table_init() != DAL_OK ||
        dal_space_table_init() != DAL_OK ||
        dal_device_table_init() != DAL_OK ||
        dal_scenes_table_init() != DAL_OK ||
        dal_space_map_table_init() != DAL_OK ||
        dal_favorite_table_init() != DAL_OK) {
        db_uninit();
        return false;
    }
    return true;
}
```
这样既保持 `dal_init()` 对正式版 100% 不变，又避免性能版链接 `sip_account_config.c`、`sip_contact*.c`、`schedule.c`、`alarm.c`。

### 3.6 单一总开关方案：`APP_FULL_BUILD`（推荐，替代双份入口维护）

完全可以用**一个总开关**实现“开启 = 完整 APP，关闭 = 最小闭环”，建议用 **CMake `option` 联动同名 C 宏 `APP_FULL_BUILD`**：
- **为什么不能只用纯 C `#define`**：若仅在 `.c` 里加 `#ifdef`，但 CMake 仍 `GLOB_RECURSE` 全量源码并导入全部 14 个预编译 SDK / 媒体库，仍会拖入重型依赖，无法达成“最小依赖”。
- **联动后的效果**：
  - `-DAPP_FULL_BUILD=ON`（默认）→ 完整产品 `app`，行为与现有版本 100% 一致；
  - `-DAPP_FULL_BUILD=OFF` → 同一个目标直接编出最小闭环（真实 UI + `样品模拟数据.db` + 演示模式 + `LinuxHAL::display/input`），零 Link/SIP/语控/Cloud/媒体依赖。

```cmake
# 根 CMakeLists.txt
option(APP_FULL_BUILD "Build full product app (OFF = minimal UI + local DB + demo mode)" ON)

if(APP_FULL_BUILD)
    # 完整版：保持现有全部 SDK 导入、HAL 开关与递归收集逻辑不变
    target_compile_definitions(app PRIVATE APP_FULL_BUILD=1)
else()
    # 最小闭环：只启用显示/输入 HAL 和基础静态库
    set(HAL_ENABLE_AUDIO   OFF CACHE BOOL "" FORCE)
    set(HAL_ENABLE_NETWORK OFF CACHE BOOL "" FORCE)
    set(HAL_ENABLE_SENSOR  OFF CACHE BOOL "" FORCE)
    set(HAL_ENABLE_SYSTEM  OFF CACHE BOOL "" FORCE)
    set(HAL_ENABLE_VIDEO   OFF CACHE BOOL "" FORCE)
    set(HAL_ENABLE_VOICE   OFF CACHE BOOL "" FORCE)
    set(HAL_ENABLE_DISPLAY ON  CACHE BOOL "" FORCE)
    set(HAL_ENABLE_INPUT   ON  CACHE BOOL "" FORCE)
    add_subdirectory("${ROOT_DIR}/src/hal")

    foreach(_sdk IN ITEMS pkg_logger pkg_utils pkg_timer pkg_errno pkg_cjson pkg_db pkg_list pkg_watchdog)
        import_prebuilt_sdk(${_sdk})
    endforeach()

    add_executable(app
        src/main.c
        src/app/basic/lvgl_port_ssd20x.c   # x86 分支换 lvgl_port_x86.c
        src/app/notify/notify.c
        src/app/notify/device.c
        src/app/notify/scene.c
        src/app/notify/space.c
        src/app/home/home.c
        src/business/device/control_demo.c
        src/business/device/control_local.c
        # ... 显式追加首批设备卡片/详情及 DAL/模型源码，不用 GLOB_RECURSE
    )
    target_compile_definitions(app PRIVATE APP_FULL_BUILD=0)
    target_link_libraries(app PRIVATE
        LinuxHAL::display LinuxHAL::input
        lvgl_core app_png_assets
        pkg_logger pkg_utils pkg_timer pkg_errno pkg_cjson pkg_db pkg_list pkg_watchdog
        zdb sqlite3 Freetype::Freetype pthread m dl
    )
    target_link_options(app PRIVATE "-Wl,-Map=${CMAKE_BINARY_DIR}/app_minimal.map")
    return()
endif()
```

**代码侧只需在 5 个收敛点判断 `#if APP_FULL_BUILD`**（不在各设备卡片/详情页散落条件编译）：

| 收敛点文件 | `#if APP_FULL_BUILD`（完整 APP） | `#else`（最小闭环） |
| --- | --- | --- |
| `src/business/startup.c` / `signal.c` | 原 `business_init()` + `business_services_start/stop()` + 功放/传感器 | `business_local_init(db_path)` + `business_local_model_init()` + `business_local_shutdown()` |
| `src/business/dal/dal.c` | `dal_init()`（含定时迁移与 SIP 联系人表） | `dal_init_minimal(path)`（仅 7 张 UI 必需表） |
| `src/app/notify/notify.c` | 注册全部 13 类通知 | 仅注册 `space`、`device`、`scene`、`device_attr` 4 类 |
| `src/app/home/home.c` | 完整 `ui___lst_talkie_init()` 与下拉面板 | 通话占位页签 `ui_perf_talkie_placeholder_init()` + 静态下拉 |
| `src/app/basic/lvgl_port_ssd20x.c` | 注册 `voice_pause` / 屏保唤醒 / 触摸调试钩子 | `g_hooks` 默认全 `NULL`，不引产品头 |

```c
// src/app/app.c 或 src/business/startup.c 顶层示意
#if APP_FULL_BUILD
    business_services_start();
#else
    business_set_demo_mode(true);
    business_local_model_init();
#endif
```

这样既保留了你想要的“**改一个开关即可在完整 APP 和最小闭环之间切换**”的体验，又保证最小闭环**在编译和链接层面**真正零重型 SDK 依赖。

### 3.7 板端单调时钟埋点位置

为保证 A/B 可比，正式版与 `ui_perf` 使用同一组轻量 `CLOCK_MONOTONIC` 埋点宏（写内存数组，启动完成再批量打印，避免实时日志 I/O 干扰）：

| 时间戳字段 | 打点位置 | 说明 |
|---|---|---|
| `t_entry` | `main()` 第一行 | 进程入口（基线同时记录 `t_after_sleep2` 剥离 `sleep(2)`） |
| `t_db_ready` | `dal_database_init()` / `dal_init_minimal()` 返回后 | DB 打开及建表耗时 |
| `t_model_ready` | `business_logic_init()` / `business_local_model_init()` 返回后 | 设备/场景/空间/收藏恢复耗时 |
| `t_first_flush` | `evt_handler_lvgl_display_flush()` 首次进入 | LVGL 首帧渲染完成时间 |
| `t_first_present` | `evt_handler_lvgl_frame_presented()` 首次触发 | 驱动首次成功提交/翻页时间（非光学上屏） |
| `t_interactive` | 首次 `LV_EVENT_PRESSED` 或首页建完后下一次 `lv_timer_handler()` 返回 | 可交互里程碑 |

## 四、实施工单与放行条件

| 工单 / 顺序 | 修改范围与交付物 | 验收证据（待产出） |
|---|---|---|
| P0 基线，可先做 | 记录正式版提交、工具链、构建参数、页面/后台清单和同板采样脚本。把首页和详情的业务调用列为“真实本地 / 本地模拟 / 禁用”，追到实现而非只数 include | 评审逐项对照表；原版能复跑同一脚本。没有原版基线不报提升百分比 |
| P1 双目标，依 UI-M01/M02 | 按上述切点拆启动与平台端口，新增最小构建预设、独立目标和退出路径。先用纯色触摸页验证端口，交付后改用产品页 | 在仅提供 LVGL、SQLite、必要平台库而不提供重型 SDK 的干净构建环境配置成功；x86 冒烟；板端真实可见首帧、按压/释放、退出再开。纯色页数据不能代替产品页成绩 |
| P2 数据恢复，依 UI-M03 | `src/business/dal/init.c:dal_database_init(const char* path)` 已支持指定路径，改造点是将性能版启动入口与 `business_init()` 硬编码的 `DATABASE_PATH` 解耦，并隔离 `dal_init()` 中对 SIP 账号/定时迁移的强耦合。使用 `docs/db/` 下的 `gui-sample.db`（可扩展至 `gui-sample-50.db`、`gui-sample-100.db`、`gui-sample-150.db` 做规模梯度基准）的独立工作副本作性能夹具，校验设备、空间映射、场景、收藏；另设空库和打不开库用例 | 样例恢复后页面数量和归属与数据库一致；改收藏后重启可回读、重置夹具可复现；不同设备规模（如基准/50/100/150）加载耗时与列表滑动帧率分开记录；空库有空状态、坏路径明确失败；生产库前后校验和不变 |
| P3 产品页面切片，依 UI-M01 | 接入 `src/app/home/home.c:ui_home_init()` 的实际子页，首批调光灯、卷帘详情；把点击下发、语音触摸钩子和无能力页面改为边界适配。按 P0 清单逐个消掉间接引用 | 常用与设备页双向切换、房间过滤、详情滑条和返回、收藏刷新正常。场景不可误执行；反复点禁用入口和刷新不会产生网络、音频或后台重试 |
| P4 裁剪审计，依 P1–P3 | 保存构建命令、链接 map、产物清单；按能力列允许线程、设备节点和库。与正式版分别构建 | `readelf -d` 看动态依赖，map 查静态对象；板上用 `/proc/<pid>/maps`、`task`、`fd` 比对启动及操作前后，检查延迟加载、连接和采集设备。显示线程是允许项，不要求零线程。正式版仍能启动原业务 |
| P5 板测与交付，依 UI-M04 | 独立测试包（程序、真实资源、夹具、运行说明、日志及恢复步骤）；按下节脚本做 A/B | 报告附硬件、镜像、样本、原始时间戳与分位数、异常记录、审核决定。任一隔离/数据安全项失败，不推广、不发布性能结论 |

**构建落点**：现有板端 Release 基线可在配齐 README 要求的 LVGL 源码、Ninja、ccache 及项目工具链后，用 `cmake --preset ssd202-release`、`cmake --build --preset ssd202-release --target app --verbose` 取得。注意仓库中 `BUILD_PLATFORM` 宏名历史遗留为 `CHIP_LINUX_ARM64_SSD20X`，但实际 SSD202 工具链是 32 位 `arm-linux-gnueabihf`，勿使用 AArch64 产物。P1 需在 `cmake/ssd202.json`（及 `CMakePresets.json`）新增同优化级别的最小配置与 build preset（建议 `ssd202-ui-perf-release`，当前不是可运行的预设），配置 `-DUI_PERF_ONLY=ON` 并关闭无关 `HAL_ENABLE_*`，目标 `ui_perf` 生成独立 link map（`-Wl,-Map=...`）。没有板卡或交叉工具链时只能签收主机步骤，不能据此放行板测。

## 五、性能测法、部署与回退

- **同板 A/B**：A 正式版、B 最小版，顺序交替，固定电源、CPU 策略、亮度、资源哈希、数据库初态、网络环境和日志级别。使用相同页面布局、480×480 ARGB8888、双全屏缓冲、刷新模式和主循环 5 ms 休眠。静态占位页不参加等价页面比较。分别记录 DB 首次建库和已有库启动，不混算。
- **工作负载**：建议每版启动 10 次，每轮以同样节奏滑页、切房间、进入灯具详情、拖滑条、返回；静止 12 分钟覆盖驱动空闲行为。另测连续滑动。建议每类交互至少 100 次，报告样本数、丢帧和异常，不只报平均 FPS。静态页面不持续翻页不等于低性能。
- **测量点**：单调时钟记录入口、模型就绪、首次提交、驱动首次成功翻页和首页可交互；首帧提交或 `lv_disp_flush_ready()` 不等于上屏。**注意基线 `src/business/startup.c:business_init()` 入口存在硬编码 `sync(); sleep(2);`**，冷启动 A/B 报告必须把这 2 秒固定等待单独剥离列示，不能误算为 UI 或业务初始化的真实性能收益。记录成功翻页帧间隔 P50/P95、触摸读样至对应画面翻页 P95、CPU、稳定/峰值 RSS、线程数、产物及部署体积。两版加相同的低开销采样；人眼可见时间另用录像，不能把软件时间当光学测量。
- **隔离部署**：使用独立目录、二进制名和测试 DB；不得覆盖 `/customer/hdlSourceMini/LV_4_INCH_SCREEN_DB_V1.001.1.db`、生产程序或升级脚本。板测前记下原服务状态，由维护方停原 UI 并确认不自动拉起；禁止两进程同时占 `/dev/fb0`、`/dev/input/event0`。若帧提交但未亮屏、输入丢失、意外联网或数据不符，停止 B，保存证据，恢复原服务和亮屏状态，抽验首页与触摸。回退不需迁移产品库。

## 六、请审核（均待定）

| 编号 | 建议决定 | 未批准时阻塞什么 |
|---|---|---|
| UI-M01 页面与交互 | 首批真实常用、设备、场景、灯与卷帘详情；通话占位，场景不执行；设备操作只在内存模拟 | 不冻结页面清单及模拟范围 |
| UI-M02 板端硬件 | 允许且只保留实际需要的显示、触摸、时基和亮屏链；其余 HAL/驱动从性能目标排除 | 不冻结平台白名单，不以桌面结果替代板验 |
| UI-M03 数据 | 测试专用 SQLite 工作副本；允许收藏写入，模拟设备状态不持久化；不接触产品库 | 不部署夹具、不批准写入路径 |
| UI-M04 性能与放行 | 先建立基线而不虚设“必须提升多少”；请确认板型/镜像、负载、样本数及目标阈值（首屏、P95 帧间隔/触摸延迟、RSS）再作达标判断 | 可准备采样，不宣称达标或允许替换生产版 |

审核记录统一写入待新建的 `docs/重构sdk/抽象层与SDK实施审核台账.md`（当前目录尚无此文件）。本次为基于当前仓库源码的静态核查与计划完善，尚未构建、部署或采集性能数据。
