# 语控 SDK 抽取方案：从常驻业务服务到独立识别引擎

**状态：设计提案，尚未实现。** 建议（待 `VO-01` 审批）：抽取“输入音频、输出识别事件”的引擎（`Voice::SDK`），不抽取整套中控业务。外部 C 程序不需要主仓库头文件、数据库、麦克风驱动或 UI 即可接入；设备是否执行、反馈什么、去哪里申请授权仍由宿主决定。

阅读顺序：先看第 1 节的调用前后对比，再看第 3 节公共接口和第 4～8 节内部实现与代码级改法，最后按第 10～11 节逐步迁移。下文公共头、`voice_sdk_*`、`VOICE_*` 均为拟议交付物，不是仓库已有 API。

**代码约定**：`voice_sdk_*` 为建议新增的公共接口；`asr_text_copy()` / `voice_asr_decode_and_dispatch()` 为建议的私有实现；`bridge_*` 为宿主 `src/business/voice/sdk_bridge.c` 中的适配函数。

## 1. 先看使用方：重构后少写什么代码

今天，`src/business/voice/voice.c` 直接依赖 curl、cJSON、日志、线程池、DAL、云、网络、网关、通知、HAL 播放与采集，且工作线程 `pthread_detach` 常驻无法卸载。外部程序想喂入 PCM 获取唤醒/识别结果，必须连带拉起整套中控业务。

### 1.1 现在：授权、配置、无限重试与业务回调耦合在一个线程里

下面是 `src/business/voice/voice.c:1213–1279` 的真实职责轮廓：

```c
/* 今天：voice.c:1213–1279（detach 线程 + 阻塞 sleep + 全局 NULL 上下文） */
static void* voice_audio_feed_thread_entry(void* arg) {
    pthread_detach(pthread_self());
    iflytek_sdk_callbacks_t callbacks = {
        .on_asr_result = voice_asr_result_callback,
        .on_tts_audio = voice_tts_audio_callback,
        .on_wakeup = voice_wakeup_callback,
        .on_status = voice_status_callback,
        .on_entity_result = voice_entity_result_callback,
        .context = NULL,
    };
    while (1) {
        if (!voice_device_authid_isok()) { sleep(60); continue; }
        if (!voice_license_isok())       { sleep(60); continue; }
        if (!voice_sdk_config_snapshot(&config)) { sleep(60); continue; }
        if (!iflytek_sdk_apply_config(&config) || !iflytek_sdk_apply_pending_reset()) { sleep(1); continue; }
        if (!iflytek_sdk_start(&config, &callbacks)) { sleep(10); continue; }
        /* 等待共享音频缓冲并调用 iflytek_sdk_write_audio() */
    }
}
```

### 1.2 目标：宿主喂 PCM 收事件，SDK 管引擎状态与回调屏障

```c
#include "voice_sdk.h"
#include <stdio.h>
#include <stdlib.h>

static void receive(void* context, uint32_t kind, voice_sdk_result_t result,
                    const void* data, size_t bytes) {
    (void)context;
    if (kind == VOICE_TEXT && data) (void)fwrite(data, 1, bytes, stdout);
    if (kind == VOICE_ERROR) fprintf(stderr, "语控错误：%d\n", (int)result);
}

int main(int argc, char** argv) {
    if (argc != 3) return 2;
    voice_sdk_config_t c = {sizeof(c), argv[1], getenv("VOICE_LICENSE"), 16000,
                            (uint32_t)strtoul(argv[2], NULL, 10), receive, NULL};
    voice_sdk_t* sdk = NULL;
    voice_sdk_result_t r = voice_sdk_open(&c, &sdk);
    if (r != VOICE_OK) return 1;
    r = voice_sdk_start(sdk);
    if (r == VOICE_OK) {
        unsigned char pcm[4096];
        size_t n;
        while ((n = fread(pcm, 1, sizeof(pcm), stdin)) != 0) {
            r = voice_sdk_feed(sdk, pcm, n);
            if (r != VOICE_OK) break;
        }
        if (voice_sdk_stop(sdk) != VOICE_OK) r = VOICE_BACKEND;
    }
    voice_sdk_close(&sdk);
    return r != VOICE_OK || ferror(stdin);
}
```

### 1.3 目标架构与交付/许可边界

```text
+-------------------------------------------------------------------+
| 宿主（中控 app / CLI）：录音采集、授权获取、实体收集、设备控制、UI |
+-------------------------------+-----------------------------------+
                    PCM 帧/启停 |              ^ WAKE / TEXT / INTENT / ERROR
                                v              |
+-------------------------------------------------------------------+
| 宿主适配器：src/business/voice/sdk_bridge.c（不随 SDK 发布）       |
| DAL 配置快照、平台/区域判断、事件深拷贝 -> 原在线/离线控制路由      |
+-------------------------------+-----------------------------------+
                                | 仅包含 voice_sdk.h
                                v
+-------------------------------------------------------------------+
| Voice::SDK（拟新增，目录名待 VO-01 在 sdk/voice/ 与 othersdk/voice_sdk/ 间统一）|
| 引擎状态机 + 200 ms 有界 PCM 环 + 安全 JSON 解码 + 在途回调屏障    |
| 私有后端函数表（桌面: 替身后端；SSD202: ELF32 ARM EABI5 libmorfeicore）|
+-------------------------------------------------------------------+
```

**重要提示**：
- `lib/iflytek/linux_chip_ssd202/libmorfeicore.so` 实测为 **ELF32 ARM EABI5**，勿因 `CHIP_LINUX_ARM64_SSD20X` 宏名误选 AArch64 工具链。
- **设备激活不等于再分发许可**：发布前必须取得 `.so`、脚本字节码（`.lmodc`）、模型与唤醒资源的书面再分发授权；未确认时仅交付自有封装与替身后端。

## 2. 按现有文件拆分，而不是整体搬运

| 现有路径（相对 `src/business/voice/`） | 归属 | 代码改动要点 |
| --- | --- | --- |
| `iflytek.c/.h`、`iflytek_errors.h` | 拆入引擎私有实现 | 移除 DAL/云/日志耦合；参数改由 `voice_sdk_config_t` 注入 |
| `mfcore_vui_agent.c/.h` | 拆入厂商后端 | `hal_voice_*` 改为私有后端函数表，不反向包含 HAL 头 |
| `offline_asr_result.c`、`online_asr_{iat,nlp,tts}_result.c` | 分阶段拆 | 先保留原始 JSON 回放比对，再规范化为 `VOICE_TEXT`/`VOICE_INTENT` |
| `voice.c`、`entity_sync.c`、`queue.c`、`audio_play.c`、`anim.c`、`semantic_control.c`、`setting.c`、`wakeup_keyword.c` | 留在宿主 | 仅在 `voice.c` 通过 `sdk_bridge.c` 调用 `voice_sdk_*`；其余保持原业务所有者 |

## 3. 新增独立目标与最小公共契约

### 3.1 目录建议

```text
sdk/voice/
├── CMakeLists.txt
├── include/
│   └── voice_sdk.h           # 唯一导出公共头
├── src/
│   ├── api.c                 # open/start/feed/stop/close
│   ├── engine.c              # 状态机、PCM 环形缓冲与消费线程
│   ├── engine_cb.c           # 厂商五回调封装与在途回调计数屏障
│   ├── asr_decode.c          # 按长度安全解析 rslt_len
│   ├── backend_stub.c        # 桌面测试替身后端（显式启用）
│   └── backend_iflytek.c     # 私有 libmorfeicore 动态加载后端
├── examples/                 # stdin PCM 最小消费者
└── tests/                    # 帧对齐、背压、回调屏障单测
```

### 3.2 接口草案：拟新增 `voice_sdk.h`

```c
#ifndef VOICE_SDK_H
#define VOICE_SDK_H
#include <stddef.h>
#include <stdint.h>
#ifdef __cplusplus
extern "C" {
#endif

typedef struct voice_sdk voice_sdk_t;
typedef int32_t voice_sdk_result_t;
enum { VOICE_OK, VOICE_INVALID, VOICE_BUSY, VOICE_STATE, VOICE_UNSUPPORTED,
       VOICE_AUTH, VOICE_BACKEND, VOICE_FULL, VOICE_NOMEM };
enum { VOICE_WAKE = 1, VOICE_TEXT, VOICE_INTENT, VOICE_ERROR };
typedef void (*voice_sdk_event_fn)(void* context, uint32_t kind,
                                   voice_sdk_result_t result, const void* data, size_t bytes);
typedef struct {
    uint32_t size;
    const char* resource_dir;
    const char* license;
    uint32_t rate_hz;
    uint32_t channels;
    voice_sdk_event_fn on_event;
    void* context;
} voice_sdk_config_t;

voice_sdk_result_t voice_sdk_open(const voice_sdk_config_t* config, voice_sdk_t** out);
voice_sdk_result_t voice_sdk_start(voice_sdk_t* sdk);
voice_sdk_result_t voice_sdk_feed(voice_sdk_t* sdk, const void* pcm, size_t bytes);
voice_sdk_result_t voice_sdk_stop(voice_sdk_t* sdk);
void voice_sdk_close(voice_sdk_t** sdk);
#ifdef __cplusplus
}
#endif
#endif
```

## 4. 五个厂商回调拆解：`voice.c:1231–1243`

将 `.context = NULL` 改为受在途回调计数保护的引擎私有实例指针：

| 当前回调 | SDK 内先做什么 | 宿主接收后做什么 |
| --- | --- | --- |
| `voice_wakeup_callback` | 校验事件并区分选中/取消；仅选中才发 `VOICE_WAKE` | 开会话、动画、提示音；取消不触发控制 |
| `voice_asr_result_callback` | 按长度复制，私有解析器区分 `rlt` 与 `data` | 文本仅展示，最终意图才送语义控制 |
| `voice_status_callback` | 区分可恢复状态、授权失败与后端失败 | 管理线程决定重试，禁止回调中同步重启 |
| `voice_tts_audio_callback` | 扩展阶段增加音频分片与独立结束事件 | 维护播放队列，结束事件不得按空数据丢弃 |
| `voice_entity_result_callback` | 扩展阶段回传上传批次及成功状态 | 仅确认匹配批次，失败保留待同步项 |

```c
// 新：sdk/voice/src/engine_cb.c
static void on_vendor_wakeup(void* user_data, int selected, const void* info, size_t bytes) {
    voice_sdk_t* sdk = user_data;
    if (!sdk || !voice_bridge_enter_callback(sdk)) return; /* 正在停止或已隔离 */

    if (selected) {
        (void)voice_event_queue_push(sdk, VOICE_WAKE, VOICE_OK, info, bytes);
    }
    voice_bridge_leave_callback(sdk); /* 归零时唤醒 stop */
}
```

宿主侧事件回调只深拷贝入队，不阻塞、不直接调控制接口：

```c
/* src/business/voice/sdk_bridge.c */
static void bridge_voice_event(void* context, uint32_t kind, voice_sdk_result_t result,
                               const void* data, size_t bytes) {
    if (!bridge_event_copy_enqueue(context, kind, result, data, bytes)) {
        bridge_event_drop_count_add(context);
    }
}
```

## 5. 识别包安全解析：`voice.c:1174–1205`

现状（`src/business/voice/voice.c:1174–1205`）第 1175 行 `(void)rslt_len;` 忽略了长度、第 1181 行在日志中打印完整原文 JSON、第 1182 行直接执行 `cJSON_Parse(rslt)`。且 `rlt` 和 `data` 是两个独立判断。

```c
// 新：sdk/voice/src/asr_decode.c
static char* asr_text_copy(const void* data, size_t bytes, size_t limit) {
    if (!data || !bytes || bytes > limit || bytes == SIZE_MAX || memchr(data, 0, bytes)) {
        return NULL;
    }
    char* copy = malloc(bytes + 1);
    if (!copy) return NULL;
    memcpy(copy, data, bytes);
    copy[bytes] = 0;
    return copy;
}

void voice_asr_decode_and_dispatch(voice_sdk_t* sdk, const char* rslt, size_t rslt_len) {
    char* text = asr_text_copy(rslt, rslt_len, VOICE_MAX_ASR_JSON_BYTES);
    if (!text) {
        (void)voice_event_queue_push(sdk, VOICE_ERROR, VOICE_INVALID, NULL, 0);
        return;
    }
    cJSON* root = cJSON_ParseWithLength(text, rslt_len);
    if (!root) {
        free(text);
        (void)voice_event_queue_push(sdk, VOICE_ERROR, VOICE_BACKEND, NULL, 0);
        return;
    }
    /* 保持与旧代码一致：rlt 与 data 各自独立判断 */
    cJSON* rlt = cJSON_GetObjectItem(root, "rlt");
    if (cJSON_IsArray(rlt) && cJSON_GetArraySize(rlt) > 0) {
        dispatch_offline_rlt(sdk, rlt);
    }
    cJSON* data = cJSON_GetObjectItem(root, "data");
    if (cJSON_IsObject(data)) {
        dispatch_online_data(sdk, data);
    }
    cJSON_Delete(root);
    free(text);
}
```

> 日志只记录 `rslt_len` 和事件种类，不输出原始识别文本；`VOICE_INTENT` 是新格式，不能再次传回旧厂商 JSON 解析器。

## 6. 投音缓冲与背压：`voice_sdk_feed()`

单生产者 `feed` 只接受非空、完整采样帧（`2 * channels` 字节对齐），按音频时长设硬上限（初版 200 ms），满则整块拒绝 `VOICE_FULL`，不阻塞、不覆盖旧帧：

```c
// 新：sdk/voice/src/api.c
voice_sdk_result_t voice_sdk_feed(voice_sdk_t* sdk, const void* pcm, size_t bytes) {
    if (!sdk || !pcm || bytes == 0) return VOICE_INVALID;
    size_t frame_bytes = (size_t)sdk->channels * sizeof(int16_t);
    if (frame_bytes == 0 || (bytes % frame_bytes) != 0) {
        return VOICE_INVALID;
    }

    pthread_mutex_lock(&sdk->lock);
    if (sdk->state != VOICE_STATE_RUNNING) {
        pthread_mutex_unlock(&sdk->lock);
        return VOICE_STATE;
    }
    if (sdk->pcm_ring.used + bytes > sdk->pcm_ring.capacity) {
        sdk->dropped_bytes += bytes;
        pthread_mutex_unlock(&sdk->lock);
        return VOICE_FULL;
    }
    ring_buffer_write(&sdk->pcm_ring, pcm, bytes);
    pthread_cond_signal(&sdk->pcm_not_empty);
    pthread_mutex_unlock(&sdk->lock);
    return VOICE_OK;
}
```

宿主投音线程替换点：

```c
/* 原：iflytek_sdk_write_audio(audio_buffer, audio_len); */
voice_sdk_result_t result = voice_sdk_feed(bridge->sdk, audio_buffer, audio_len);
if (result != VOICE_OK) {
    bridge_feed_failure(bridge, result); /* 区分 INVALID / FULL / BACKEND */
}
```

## 7. 常驻线程可回收改造：`voice.c:1213–1290`

去掉 `voice_audio_feed_thread_entry()` 的 `pthread_detach(pthread_self())`，用 `CLOCK_MONOTONIC` 条件变量替代 `sleep(60)` / `sleep(10)` / `sleep(1)`：

```c
static bool wait_retry_or_stop(voice_worker_t* w, uint32_t delay_ms) {
    struct timespec deadline;
    clock_gettime(CLOCK_MONOTONIC, &deadline);
    deadline.tv_sec += delay_ms / 1000U;
    deadline.tv_nsec += (long)(delay_ms % 1000U) * 1000000L;
    if (deadline.tv_nsec >= 1000000000L) {
        deadline.tv_sec += 1;
        deadline.tv_nsec -= 1000000000L;
    }
    pthread_mutex_lock(&w->lock);
    while (!w->stopping) {
        if (pthread_cond_timedwait(&w->wake, &w->lock, &deadline) == ETIMEDOUT) break;
    }
    bool stopping = w->stopping;
    pthread_mutex_unlock(&w->lock);
    return stopping;
}
```

`voice_init()` 第二次建线程失败时必须回收第一次已创建的线程：

```c
if (pthread_create(&b->feed, NULL, voice_audio_feed_thread_entry, b) != 0) {
    return false;
}
b->feed_started = true;
if (pthread_create(&b->entity, NULL, voice_entity_upload_thread_entry, b) != 0) {
    bridge_stop_workers(b);
    return false;
}
b->entity_started = true;
return true;
```

## 8. 优雅停机与厂商停止失败隔离：`voice_sdk_stop()`

不得持锁调用厂商 stop、用户回调或 join。若厂商停止失败且可能迟到回调，隔离其私有桥，禁止释放仍可被访问的内存或创建新实例：

```c
// 新：sdk/voice/src/api.c
voice_sdk_result_t voice_sdk_stop(voice_sdk_t* sdk) {
    if (!sdk) return VOICE_INVALID;

    pthread_mutex_lock(&sdk->lock);
    if (sdk->state == VOICE_STATE_STOPPED) {
        pthread_mutex_unlock(&sdk->lock);
        return VOICE_OK;
    }
    if (sdk->state == VOICE_STATE_QUARANTINED) {
        pthread_mutex_unlock(&sdk->lock);
        return VOICE_BACKEND;
    }
    sdk->state = VOICE_STATE_STOPPING;
    sdk->stopping = true;
    pthread_cond_broadcast(&sdk->pcm_not_empty);
    pthread_mutex_unlock(&sdk->lock);

    int vendor_rc = sdk->backend->stop(sdk->backend_ctx);

    pthread_mutex_lock(&sdk->lock);
    if (vendor_rc != 0) {
        sdk->state = VOICE_STATE_QUARANTINED;
        pthread_mutex_unlock(&sdk->lock);
        return VOICE_BACKEND;
    }
    while (sdk->active_callbacks > 0) {
        pthread_cond_wait(&sdk->callbacks_zero, &sdk->lock);
    }
    pthread_mutex_unlock(&sdk->lock);

    join_worker_threads(sdk);

    pthread_mutex_lock(&sdk->lock);
    event_queue_clear(&sdk->events);
    sdk->state = VOICE_STATE_STOPPED;
    pthread_mutex_unlock(&sdk->lock);
    return VOICE_OK;
}
```

## 9. 线程、数据与资源契约

- `open` 校验 `size`、路径、授权、回调和音频格式，深拷贝字符串；第一版限制进程单实例，第二次返回 `VOICE_BUSY`。
- 状态为已打开、运行、停止中、已停止（异常时增加已隔离）。`start` 同步完成加载、授权与回调注册后才返回成功。
- 文本为长度限定 UTF-8，不保证结尾有零；意图为版本化 UTF-8 JSON；回调返回后指针失效。
- `stop` 成功后无回调；`close` 同步停止、释放并置空句柄。

## 10. 可复现实验矩阵

| 用例 | 操作 | 期望观察 |
| --- | --- | --- |
| V-T01 输入所有权 | 假后端暂停消费，提交一块 PCM 后立即覆写源缓冲 | 后端仍读到提交时的数据 |
| V-T02 帧边界 | 16 kHz、双声道、16 位；分别送 639、640 字节 | 前者 `INVALID`，后者为 10 ms 可接受 |
| V-T03 背压 | 队列 200 ms，暂停消费者，连续送 21 块 640 字节 | 前 20 块排队，第 21 块 `FULL`，不覆盖旧帧 |
| V-T04 识别包 | 分别回放仅 `rlt`、仅 `data`、二者都有、截断 JSON | 对照旧分流；坏包不产生控制动作 |
| V-T05 失败回滚 | 第二次建线程失败，第一线程正等音频 | 初始化失败，第一线程被唤醒并回收 |
| V-T06 停止竞态 | 阻塞一次在途回调，再从管理线程 `stop` | 回调释放前 `stop` 不得成功，成功后零回调 |

## 11. 分阶段执行清单、独立构建与回退

1. **冻结基线**：记录 SSD202 版本、音频格式、唤醒到识别时序、离在线语义及最终设备命令。
2. **先独立构建**：桌面替身跑通 `open/start/feed/stop/close` 及第 10 节矩阵，空安装前缀独立编译 C11 与 C++ 冒烟消费者。
3. **板端接入**：同一录音比对新旧设备动作次数，覆盖断网/恢复、切词、TTS 打断、对讲抢占与非中国区禁用。
4. **退出压测**：重复启停 ≥100 次，检查线程、FD、内存无持续增长。
5. **独立构建验收命令**（工程建成后执行；主工程用 `-DUSE_VOICE_SDK=OFF/ON` 互斥切换，默认 `OFF`）：

```sh
cmake -S sdk/voice -B build/voice -DBUILD_TESTING=ON
cmake --build build/voice
ctest --test-dir build/voice --output-on-failure --no-tests=error
cmake --install build/voice --prefix stage/voice
```

## 12. 工单与审批台账（均待审批）

| 工单 / 审批 | 执行动作与关闭证据 | 待选事项、推荐及边界 |
| --- | --- | --- |
| V-T1 / VO-01 接口范围 | 空安装前缀编译运行最小消费者，附多通道短读、队满、导出符号表 | 推荐最小识别接口；同时统一 `sdk/voice/` 与 `othersdk/voice_sdk/` 目录名 |
| V-T2 / VO-02 发行与联网 | 对 `.so`、脚本、模型登记来源/哈希/书面权利及上送字段 | 推荐无书面依据不打包，联网单独放行 |
| V-T3 / VO-03 板端切换 | 线程/回调停止所有者表、100 轮资源曲线、同录音动作差异与对讲交接记录 | 推荐未证实实体/切词/退出屏障前维持旧默认 |

本文仅为静态核查与设计，不代表已有可发布包或完成厂商认证。
