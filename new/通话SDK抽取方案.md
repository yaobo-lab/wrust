# 通话 SDK 抽取方案：从业务耦合对讲到独立 SIP 引擎

**状态：设计提案，尚未实现。** 建议抽取一套双账号、单活动会话的 SIP 引擎（`Call::sdk`），而不是导出 `intercom.h`。宿主告诉引擎「用哪个账号、呼叫哪个目的地址」，不把数据库联系人、门口机节点或 LVGL 窗口交给引擎。

阅读顺序：先看第 1 节的调用前后对比，再看第 3 节公共接口和第 4～8 节内部实现与代码级改法，最后按第 10～11 节逐步迁移。本方案中的 `call_sdk.h`、`call_*` 均为拟议设计，不是仓库已有接口。

**代码约定**：`call_*` 为建议新增的公共接口；`call_state_*` / `call_video_frame_t` 为建议的私有实现；`bridge_*` 为宿主 `src/business/intercom/sdk_bridge.c` 中的适配函数。

## 1. 先看使用方：重构后少写什么代码

今天，一次通话横跨 `src/app/intercom/`、`src/business/intercom/contact_sip.c`、`signaling/sip_service.c`、`sip_runtime.c`、`adapter_video.c` 和 `src/business/link/intercom*.c`。想在无 UI 的进程里拨打或接听一通 SIP 语音，无法脱离 `context`、DAL、Link 和业务通知单独启动。

### 1.1 现在：宿主入口耦合路由决策、媒体与业务回调

下面是根据 `src/business/intercom/intercom.c`、`signaling/sip_service.c`、`adapter_video.c` 简化的现状：

```c
/* 今天：intercom.c 硬编码 10×100ms 轮询重试启动 SIP */
void intercom_start(void) {
    intercom_media_volume_init();
    intercom_cloud_config_retry_apply();
    pthread_create(&g_intercom_thread, NULL, thread_entry, NULL);
}

/* sip_service.c:175–228 同时校验 AUTO 路由、云配置代次、原子占槽和入队 */
int intercom_signaling_call_with_context(const signaling_call_request_t* request,
                                         const signaling_call_context_t* context);
```

### 1.2 目标：SDK 管双账号单会话，宿主管联系人与 UI

```c
#include "call_sdk.h"
#include <stdio.h>

static void on_event(void *context, const call_event_t *e) {
    call_sdk_t *sdk = *(call_sdk_t **)context;
    if (e->kind == CALL_INCOMING && call_answer(sdk, e->id) != CALL_OK)
        fputs("接听命令未受理\n", stderr);
}

int serve(const char *local_uri) {
    call_sdk_t *sdk = NULL;
    call_config_t cfg = {
        .abi_version = 1,
        .local_uri = local_uri,
        .on_event = on_event,
        .context = &sdk,
    };
    if (call_create(&cfg, &sdk) != CALL_OK) return 1;
    call_result_t r = call_start(sdk);
    if (r == CALL_OK) (void)getchar();
    call_stop(sdk);
    call_destroy(sdk);
    return r == CALL_OK ? 0 : 1;
}
```

### 1.3 目标架构

```text
+----------------------------------------------------------------------+
| 宿主（中控 app / CLI）：联系人、Link 开门、RTSP 播放器、音量、UI      |
+---------------------------------+------------------------------------+
                    拨号/接听/挂断 |              ^ call_event_t / 媒体帧
                                  v              |
+----------------------------------------------------------------------+
| 宿主适配器：src/business/intercom/sdk_bridge.c（不随 SDK 发布）       |
| AUTO 路由解析、云配置代次检查、contact_sip 映射、HAL 帧提交           |
+---------------------------------+------------------------------------+
                                  | 仅包含 call_sdk.h
                                  v
+----------------------------------------------------------------------+
| Call::sdk（拟新增独立目标 sdk/call/）                                 |
| sip_account / sip_runtime / call_state / sip_session / sip_media     |
| 私有 baresip + libre + 所选平台音视频适配（默认先音频，视频逐平台放行） |
+----------------------------------------------------------------------+
```

依赖方向：`宿主 -> sdk_bridge -> Call::sdk`。SDK 不链接 LVGL、DAL、Link、Cloud 或语控；硬件经 `hal -> drivers`，不反向引用宿主 `business`。

## 2. 按现有文件拆分，而不是整体搬运

| 现有路径（相对 `src/business/intercom/`） | 归属 | 代码改动要点 |
| --- | --- | --- |
| `signaling/sip_runtime.c`、`sip_account.c`、`sip_service.c` | 拆入 `sdk/call/src/` | 剥离 `context`、DAL、`business/notify`；`AUTO` 路由与配置代次检查留宿主 |
| `signaling/sip_session.c`、`sip_session_baresip_event.c` | 拆入 `sdk/call/src/` | 映射为 `call_event_t`（`CALL_INCOMING`/`CONNECTED`/`ENDED`），隐藏 baresip 类型 |
| `signaling/adapter_video_codec.c`、`rtp_h264_depacket.c`、`rtp_playload_recv.c`、`sdp_attr_fmtp*.c` | 迁入视频编解码目标 | 核对根 `CMakeLists.txt:269–275、398` 的 `business_sip_h264_codec`，避免同一源文件编两份 |
| `signaling/adapter_audio.c`、`adapter_video.c` | 拆成私有桥 + 宿主端口 | 硬件播放/采集、窗口、音量与 `hal_video_frame_input_submit()` 留宿主 |
| `intercom.c`、`contact_sip.c`、`cloud_config.c`、`contact_sync_sip.c`、`settings.c`、`node.c` | 留在宿主 | 仅通过 `sdk_bridge.c` 调用 `call_sdk.h`；`link/intercom*.c` 开门流程留宿主 |

## 3. 新增独立目标与最小公共契约

### 3.1 目录建议

```text
sdk/call/
├── CMakeLists.txt
├── include/
│   └── call_sdk.h            # 唯一导出公共头
├── src/
│   ├── api.c                 # create/start/dial/answer/end/stop/destroy
│   ├── call_state.c          # 单活动会话原子占槽与 CALL_STALE 校验
│   ├── sip_runtime.c         # baresip/libre 生命周期
│   ├── sip_account.c         # 本地 Direct UA (regint=0) 与云 UA
│   ├── sip_session.c         # 事件映射
│   └── media_port.c          # 音频/视频私有适配端口
├── examples/                 # 无 UI 自动应答 CLI 示例
└── tests/                    # 双拨竞争、过期 ID、媒体端口单测
```

### 3.2 接口草案：拟新增 `call_sdk.h`

```c
#ifndef CALL_SDK_H
#define CALL_SDK_H
#include <stdint.h>
#ifdef __cplusplus
extern "C" {
#endif

typedef struct call_sdk call_sdk_t;
typedef uint64_t call_id_t;
typedef enum { CALL_OK, CALL_INVALID, CALL_BUSY, CALL_NOT_READY, CALL_STALE,
               CALL_QUEUE_FULL, CALL_UNSUPPORTED, CALL_IO } call_result_t;
typedef enum { CALL_LOCAL, CALL_CLOUD } call_route_t;
typedef enum { CALL_AUDIO, CALL_AUDIO_RTP_VIDEO } call_media_t;
typedef enum { CALL_ROUTE_DOWN, CALL_ROUTE_READY, CALL_INCOMING, CALL_DIALING,
               CALL_CONNECTED, CALL_VIDEO_READY, CALL_ENDED } call_event_kind_t;
typedef struct {
    call_event_kind_t kind;
    call_route_t route;
    call_id_t id;
    call_result_t result;
    const char *peer_uri;
} call_event_t;
typedef void (*call_event_fn)(void *context, const call_event_t *event);
typedef struct {
    uint32_t abi_version;
    const char *local_uri;
    const char *cloud_uri, *auth_user, *password, *outbound_proxy;
    uint32_t register_seconds;
    call_event_fn on_event;
    void *context;
} call_config_t;

call_result_t call_create(const call_config_t *config, call_sdk_t **out);
call_result_t call_start(call_sdk_t *sdk);
call_result_t call_dial(call_sdk_t *sdk, call_route_t route, const char *uri,
                        call_media_t media, call_id_t *out_id);
call_result_t call_answer(call_sdk_t *sdk, call_id_t id);
call_result_t call_end(call_sdk_t *sdk, call_id_t id);
void call_stop(call_sdk_t *sdk);
void call_destroy(call_sdk_t *sdk);
#ifdef __cplusplus
}
#endif
#endif
```

语义要点：`abi_version=1`，`local_uri` 必填；`cloud_uri=NULL` 禁用云；`create` 深拷贝配置；`dial` 分配实例内不复用非零 `id`；`start/dial/answer/end` 返回 OK 仅表示命令受理；同一通话只发一次 `CALL_ENDED`。

## 4. 路由决策与原子占槽：`sip_service.c:175–228`

现状（`src/business/intercom/signaling/sip_service.c:175–228`）在同一个函数里混合 `SIGNALING_ROUTE_AUTO`、本地/云账号状态、配置代次（`desired_apply_generation == applied_apply_generation`）和 `call_pending = true`（另注第 222 行日志 `available:%` 漏写了格式符 `d`）。且第 176 行当前直接拒绝 `request->video`。

改法：把 `AUTO` 决策留在宿主 `sdk_bridge.c`：

```c
/* 宿主：src/business/intercom/sdk_bridge.c */
static call_route_t bridge_route(const signaling_call_request_t* request) {
    bool has_host = request->host && request->host[0] != 0;
    bool local = request->route == SIGNALING_ROUTE_LOCAL ||
                 (request->route == SIGNALING_ROUTE_AUTO && has_host);
    return local ? CALL_LOCAL : CALL_CLOUD;
}
```

| 旧 route | host 输入 | SDK 路由 | 额外条件 |
| --- | --- | --- | --- |
| LOCAL | 有 | CALL_LOCAL | 本地账号 READY，短号和 host 构造目标 |
| LOCAL | 无 | CALL_LOCAL | 必须有完整 SIP URI |
| CLOUD | 有或无 | CALL_CLOUD | 已注册，且期望配置代次 == 已应用代次 |
| AUTO | 有 | CALL_LOCAL | 本地不可用就失败，不回退到云 |
| AUTO | 无 | CALL_CLOUD | 即便 callee 是完整 SIP URI 也不改用本地 |

SDK 内部只做“显式路由 + 原子占槽 + 分配永不复用 `call_id_t`”：

```c
// 新：sdk/call/src/call_state.c
call_result_t call_state_reserve_dial(call_sdk_t* sdk, call_route_t route,
                                      const char* uri, call_media_t media,
                                      call_id_t* out_id) {
    if (!sdk || !uri || !uri[0] || !out_id) return CALL_INVALID;
    *out_id = 0;
    if (media == CALL_AUDIO_RTP_VIDEO && !sdk->video_backend_enabled) {
        return CALL_UNSUPPORTED;
    }

    pthread_mutex_lock(&sdk->lock);
    if (!sdk->running || sdk->stopping || !sdk->route_ready[route]) {
        pthread_mutex_unlock(&sdk->lock);
        return CALL_NOT_READY;
    }
    if (sdk->active_id != 0 || sdk->dial_pending || sdk->answer_pending) {
        pthread_mutex_unlock(&sdk->lock);
        return CALL_BUSY;
    }
    if (sdk->cmd_queue_len >= sdk->cmd_queue_cap) {
        pthread_mutex_unlock(&sdk->lock);
        return CALL_QUEUE_FULL;
    }

    call_id_t id = ++sdk->next_call_id;
    sdk->active_id = id;
    sdk->active_route = route;
    sdk->dial_pending = true;
    pthread_mutex_unlock(&sdk->lock);

    *out_id = id;
    return CALL_OK;
}
```

后续命令入队失败时，必须在同一把锁下回滚 `dial_pending = false` 且 `active_id = 0`。

## 5. 过期 ID 校验与 `contact_sip.c` 映射

旧路径操作“当前会话”，延迟点击可能误挂断新来电。SDK 侧所有 `answer/end` 均校验 `call_id_t`：

```c
// 新：sdk/call/src/call_state.c
call_result_t call_state_end(call_sdk_t* sdk, call_id_t id) {
    if (!sdk || id == 0) return CALL_INVALID;

    pthread_mutex_lock(&sdk->lock);
    if (!sdk->running || sdk->stopping) {
        pthread_mutex_unlock(&sdk->lock);
        return CALL_NOT_READY;
    }
    if (sdk->active_id != id) {
        pthread_mutex_unlock(&sdk->lock);
        return CALL_STALE; /* 旧通话 ID，不触碰当前会话 */
    }
    pthread_mutex_unlock(&sdk->lock);

    return call_cmd_enqueue_end(sdk, id);
}
```

宿主 `sdk_bridge.c` 在调用 `call_dial()` 前先预留 `context->request_id` 映射槽：

```c
/* src/business/intercom/sdk_bridge.c */
bool tracked = context && context->request_id != 0;
if (tracked && !bridge_pending_reserve(bridge, context)) {
    return SIGNALING_RESULT_ERROR_QUEUE;
}
call_id_t id = 0;
call_result_t result = call_dial(bridge->sdk, route, uri, media, &id);
if (result != CALL_OK) {
    if (tracked) bridge_pending_remove(bridge, context->request_id);
    return bridge_signaling_result(result);
}
if (tracked) bridge_pending_bind(bridge, context->request_id, id);
return SIGNALING_RESULT_OK;
```

错误映射：`CALL_BUSY` → `ERROR_BUSY`，`CALL_QUEUE_FULL` → `ERROR_QUEUE`，`CALL_INVALID` → `ERROR_ARGUMENT`，`CALL_NOT_READY` 按运行态/账号态区分，`CALL_STALE` 只拒绝旧操作。

## 6. 视频与音频边界：`adapter_video.c:201–215`

视频拆成两条独立路径，不能把原始帧当 H.264，也不能把 RTSP 当另一种 SIP 账号：

| 路径 | 当前证据 | 拆分位置 | 首帧判定 |
| --- | --- | --- | --- |
| 解码后像素帧 | `adapter_video.c:70, 201` `map_frame` / `baresip_display_frame_cb` | 私有适配器转中立像素帧视图；宿主转 `hal_video_frame_input_t` | 首次 `hal_video_frame_input_submit` 成功记提交；另验上屏 |
| 压缩视频 | `adapter_video_codec.c`、`rtp_h264_depacket.c` | 完成 Annex B 访问单元组装后交付 | 等实际解码输出，不能收到 RTP 就发 `VIDEO_READY` |
| RTSP 监控 | 既有播放器 | 完全留在业务侧，按会话 ID 启停 | 独立统计，不算 SIP 视频通过 |

```c
// 新：SDK 私有视频端口类型（像素帧微秒时基 vs 压缩 H.264 90 kHz 时基）
typedef enum {
    CALL_PIX_YUV420P = 1,
    CALL_PIX_NV12    = 2,
    CALL_PIX_BGRA8888 = 3,
} call_pixel_format_t;

typedef struct {
    call_id_t id;
    uint32_t width, height;
    call_pixel_format_t format;
    uint32_t plane_count;
    const uint8_t* planes[3];
    uint32_t strides[3];
    int64_t timestamp_us;
} call_video_frame_t;

typedef bool (*call_video_receive_fn)(void* context, call_id_t id,
                                      const uint8_t* data, size_t bytes, uint32_t timestamp_90k);

// 宿主适配回调：仅校验和逐平面深拷贝，不在 SIP 回调里解码或操作 LVGL
static bool bridge_on_video_frame(void* ctx, const call_video_frame_t* f) {
    call_bridge_t* b = ctx;
    if (!f || f->width == 0 || f->height == 0 ||
        f->width > UINT16_MAX || f->height > UINT16_MAX) {
        return false;
    }
    if (f->id != atomic_load_explicit(&b->current_id, memory_order_acquire)) {
        return false; /* 丢弃旧会话残余帧 */
    }
    return bridge_video_queue_copy_push(b, f);
}
```

## 7. 宿主生命周期：`intercom.c:35–102`

现状：`intercom.c:35–102` 用 `usleep(100 * 1000)` 分 10 段轮询重试 `intercom_signaling_service_start()`，并用 `g_started` + `pthread_join()` 停止启动线程。接入 `USE_CALL_SDK` 后，重试只保留一个所有者（推荐宿主管理策略）：

```c
// src/business/intercom/intercom.c（USE_CALL_SDK 分支示意）
#ifdef USE_CALL_SDK
static int bridge_start(call_bridge_t* b, const call_config_t* cfg) {
    if (b->sdk != NULL) return 0;
    call_result_t r = call_create(cfg, &b->sdk);
    if (r != CALL_OK) return -1;

    r = call_start(b->sdk);
    if (r != CALL_OK) {
        call_stop(b->sdk);
        call_destroy(b->sdk);
        b->sdk = NULL;
        return -1;
    }
    return 0;
}

static void bridge_stop(call_bridge_t* b) {
    if (b->sdk == NULL) return;
    call_stop(b->sdk);     /* 幂等：停 I/O → 释媒体 → 排空事件 → join */
    call_destroy(b->sdk);  /* 清除凭据副本 */
    b->sdk = NULL;
}
#endif
```

## 8. 线程与资源契约（实现验收条件）

1. 首版每进程仅一个实例（既有运行时和媒体有全局状态）；第二次创建返回忙。
2. 专用派发线程按会话顺序在内部锁外调用 `on_event`；回调内允许非阻塞通话命令，禁止等待后续事件或调用 `stop/destroy`。慢 UI 只复制并投递，不操作 LVGL。
3. 命令队列有界，满则返回 `CALL_QUEUE_FULL` 且不留 pending；会话终态不得丢失；按 ID/代次过滤迟到事件。
4. `stop` 幂等，可在启动重试、注册、响铃、播放或部分初始化后调用；返回即无后台访问或新回调。`destroy` 清理凭据副本。

## 9. 会话与媒体联调验证矩阵

| 步骤 | 注入或操作 | 断言及失败定位 |
| --- | --- | --- |
| 1 | 云账号已注册，但期望代次为 3、应用代次为 2 | 不入队；检查账号快照，不检查媒体 |
| 2 | 本地和云同时呼叫，或来电与拨号并发 | 仅一个活动 ID，另一路忙 |
| 3 | 无 context 拨号，再模拟队列已满 | 不解引用空指针；无孤立 pending |
| 4 | 本地视频来电 A，先投无效平面，再投正确 NV12 | 无效帧不算首帧；有效提交后核对画面尺寸、颜色及音频 |
| 5 | A 已结束，B 振铃时投递 A 的旧挂断和残余视频 | B 不被挂断，旧帧不得提交 |
| 6 | 远端挂断、拒接、启动中取消各执行一次 | 每个已受理会话只结束一次，音频焦点归还 |
| 7 | 关闭后再次创建实例 | 旧上下文无回调，单例槽已释放，第二次可注册 |

## 10. 分阶段执行清单、独立构建与回退

1. **固化基线**：本地直呼无 REGISTER、云注册后呼入/呼出、断云后本地仍通。
2. **抽离信令**：剥离 `context`、DAL、Link、业务通知，用假时钟/假传输跑通第 9 节矩阵。
3. **接回媒体与产品**：音频与视频分平台验收，x86 帧缓冲和 SSD20x 硬件层分别验证首帧、清屏与退场。
4. **独立构建与回退**：主工程通过 `-DUSE_CALL_SDK=OFF/ON`（默认 `OFF`）互斥选择，绝不同时启动两套 UA。

```sh
cmake -S sdk/call -B build/call -DBUILD_TESTING=ON
cmake --build build/call
ctest --test-dir build/call --output-on-failure --no-tests=error
cmake --install build/call --prefix stage/call
```

## 11. 工单与审批台账（均待审批）

| 工单 / 审批 | 执行动作与关闭证据 | 待选事项、推荐及边界 |
| --- | --- | --- |
| C-T1 / CA-01 路由与并发 | `sip_account.c` 本地无 REGISTER、云失败本地仍通、双拨与迟到挂断序列 | 推荐显式双路由单活动会话；未决不冻结路由 ABI |
| C-T2 / CA-02 媒体交付 | 分别安装音频包与视频包，以空工程链接；验证 `adapter_audio.c` 与各平台首帧/清屏 | 推荐先音频，视频逐平台放行；缺视频后端返回 `CALL_UNSUPPORTED` |
| C-T3 / CA-03 产品替换 | 100 轮启停资源基线、停止后零回调、新旧构建对比及回退演练 | 推荐保留旧构建直至回退演练通过；不双启 UA |

以上为静态源码核查与实施计划，不表示已完成 SDK 链接、云账号联调或板级媒体验证。
