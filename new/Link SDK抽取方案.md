# Link SDK 抽取方案：从业务耦合传输到独立客户端

**状态：设计提案，尚未实现。** 决策：抽取能独立建链、收发和停止的 LAN 客户端（`Link::sdk`），不抽取中控的设备数据库或业务命令库。先交付已知网关的设备读写与主动上报，再迁移发现、组控及其他协议族。

阅读顺序：先看第 1 节的调用前后对比，再看第 3 节公共接口和第 4～8 节内部实现与代码级改法，最后按第 10 节逐步迁移。以下 `link_sdk_*`、`LINK_SDK_*` 均为拟议设计，不是仓库已有 API。

**代码约定**：`link_sdk_*` 为建议新增的公共接口；`link_req_*` / `link_session_*` 为建议的私有实现；`bridge_*` 为宿主 `src/business/link/sdk_bridge.c` 中的适配函数。标为“接口草案”的片段遵循 C11；其余代码展示控制流与重构边界，省略部分错误分支。

## 1. 先看使用方：重构后少写什么代码

今天，一次设备属性读取横跨 `lib/link_client_cmd_sdk`、`src/business/link/device.c`、`transport.c`、`request.c` 和 `src/business/device/attr_process.c`。外部 C 程序想连一个已知网关读设备状态，必须连带初始化 `datapool`、`cloud`、`alisls`、`notify` 和 5 个 `pthread_detach` 线程。

### 1.1 现在：宿主同时管理连接、队列、加密和业务状态

下面是根据 `src/business/startup.c`、`src/business/link/init.c`、`device.c`、`transport.c` 简化的职责示意：

```c
/* 今天无法单独初始化 Link，也不能可靠 stop */
void business_services_start(void) {
    cloud_init();
    mqtt_init();
    link_init();  /* -> link_transport_init()，内部创建 5 个 detach 线程 */
}

/* 读属性同时承担异步刷新与同步等待，且底层直接查 cloud 单例和全局队列 */
bool link_cmd_device_attr_get(char* sid, char* buffer, int buffer_size) {
    cloud_link_snapshot_t cloud = {0};
    cloud_link_snapshot_get(&cloud);
    /* 组 JSON -> link_tcp_send() -> g_request_heads -> snprintf 复制响应 */
    return link_tcp_send(msg_id, topic, msg_body, strlen(msg_body), buffer, buffer_size);
}
```

### 1.2 目标：SDK 封装链路与协议，宿主只管凭据与状态落地

```c
#include "link_sdk.h"
#include <stdio.h>
#include <stdlib.h>

static void received(void *context, const link_sdk_event_t *e) {
    (void)context;
    printf("事件=%d 请求=%llu 结果=%d 字节=%zu\n", (int)e->kind,
           (unsigned long long)e->token, (int)e->result, e->json_size);
}

int main(int argc, char **argv) {
    if (argc != 4) return 2; /* 网关地址、网关 ID、设备 SID */
    link_sdk_config_t c = {
        .struct_size = sizeof(c),
        .host = argv[1],
        .gateway_id = argv[2],
        .gateway_secret = getenv("LINK_GATEWAY_SECRET"),
        .security = LINK_SDK_SECURITY_AES128_CBC,
        .on_event = received,
    };
    link_sdk_t *sdk = NULL;
    if (link_sdk_create(&c, &sdk) != LINK_SDK_OK) return 1;
    link_sdk_result_t r = link_sdk_start(sdk);
    if (r == LINK_SDK_OK) {
        uint64_t token = 0;
        (void)getchar();
        r = link_sdk_read(sdk, argv[3], 3000, &token);
        if (r == LINK_SDK_OK) (void)getchar();
        if (link_sdk_stop(sdk) != LINK_SDK_OK) return 1;
    }
    link_sdk_destroy(sdk);
    return r == LINK_SDK_OK ? 0 : 1;
}
```

### 1.3 目标架构

```text
+-------------------------------------------------------------------+
| 宿主（中控 app / 外部 CLI）：配置凭据、device_cmd_t、设备模型、UI |
+-------------------------------+-----------------------------------+
                  控制 / 启停   |              ^ REPLY / REPORT / 连接事件
                                v              |
+-------------------------------------------------------------------+
| 宿主适配器：src/business/link/sdk_bridge.c（不随 SDK 发布）        |
| cloud_link_snapshot_get() -> config；JSON 正文 -> device_update_t |
+-------------------------------+-----------------------------------+
                                | 仅包含 link_sdk.h
                                v
+-------------------------------------------------------------------+
| Link::sdk（拟新增独立目标 sdk/link/）                              |
| frame / topic / request(queue+match+wait) / device 编码 / session |
| 2 个可 join 线程（I/O 线程 + 分发线程）+ POSIX / AES-128-CBC 后端 |
+-------------------------------------------------------------------+
```

依赖方向：`宿主 -> sdk_bridge -> Link::sdk`。SDK 不链接 cloud、SQLite、SIP、HAL、`pkg_datapool`、`pkg_watchdog` 或 LVGL；`lib/link_client_cmd_sdk` 仍供 UI/语控构造命令，不删除也不混入 `link_sdk.h`。

## 2. 按现有文件拆分，而不是整体搬运

以下源文件相对 `src/business/link/`。独立库只链接 `pthread`、`m`、AES-128-CBC 后端（当前 `transport.c` 使用 `mbedtls/aes.h` 与 `mbedtls/cmac.h`）以及私有 `cJSON`。

| 现有文件 | 归属 | 需剥离的业务依赖 / 具体改法 |
| --- | --- | --- |
| `frame.c/.h`、`json_reader.c/.h`、`message_builder.c/.h` | 整文件迁入 `sdk/link/src/` | 仅依赖标准库与 `cJSON`，可直接复用 |
| `topic.c/.h` | 剥离后迁入 `sdk/link/src/` | 移除 `pkg_logger/log.h`、`cloud.h`、`system/version.h`，仅保留纯解析、校验与应答匹配 |
| `request.c/.h` | 拆分迁入 `request_state.c`、`request_queue.c`、`request_match.c`、`request_wait.c` | 移除 `pkg_datapool`、`pkg_errno`、`pkg_logger`、`context.h`；全局链表改实例成员 |
| `device.c/.h` | 拆分：`link_device_request_json_encode()`（`device.c:145`）迁入 SDK | `device_attrs_process()`、`cloud_link_snapshot_get()`、`link_cmd_device_attr_get()` 留在 `sdk_bridge.c` |
| `transport.c`（1647 行） | 重写为实例级 I/O 线程 + POSIX/mbedtls 后端 | 剥离 `cloud.h`、`alisls.h`、`notify.h`、`pkg_watchdog`、`hal/network.h`、`link_force_enabled()`；5 个 detach 线程收敛为 2 个可 join 线程 |
| `scheduler.c/.h` | 仅搬纯周期决策 | `link_scheduler_device_sync_run()`（调 `business_device_*` 和 `link_cmd_gateway_get_location()`）留宿主 |
| `init.c`、`intercom_identity.c`、`intercom_door_ctl.c` | 留在 `src/business/link/` | 装配、身份快照与开门业务均属宿主职责 |
| `scene.c`、`music.c`、`gateway.c`、`intercom_message.c` | 后续阶段按族迁入编码器 | 仅搬确定性 JSON 编码，业务分发与状态落地留宿主 |

## 3. 新增独立目标与最小公共契约

### 3.1 目录建议

```text
sdk/link/
├── CMakeLists.txt
├── include/
│   └── link_sdk.h            # 唯一导出公共头
├── src/
│   ├── api.c                 # create/start/read/read_wait/write/stop/destroy
│   ├── session.c             # 连接状态机与 rx 拆帧
│   ├── io_tx.c / io_rx.c     # POSIX socket + AES-128-CBC 后端
│   ├── frame.c / topic.c     # 纯帧与 Topic 解析
│   ├── request_state.c       # 迁自 request.c:16–155
│   ├── request_queue.c       # 实例级请求队列
│   ├── request_match.c       # conn_gen + Topic + seqid 匹配
│   ├── request_wait.c        # 同步等待与锁外拷贝
│   └── device_codec.c        # 迁自 device.c:145
├── examples/                 # 最小 POSIX CLI 示例
└── tests/                    # 回环假网关与分帧/竞态单测
```

根 `CMakeLists.txt` 中 `link_client_cmd_sdk`（第 111、137、567 行）继续保留供 UI/语控构造命令，按 `linux_ubuntu22.4_amd64` 与 `linux_chip_ssd202` 双平台校验。主工程通过 `-DUSE_LINK_SDK=ON/OFF`（默认 `OFF`）互斥切换新旧实现。

### 3.2 接口草案：拟新增 `link_sdk.h`

```c
#ifndef LINK_SDK_H
#define LINK_SDK_H
#include <stddef.h>
#include <stdint.h>
#ifdef __cplusplus
extern "C" {
#endif

typedef struct link_sdk link_sdk_t;
typedef enum {
    LINK_SDK_OK, LINK_SDK_INVALID, LINK_SDK_STATE, LINK_SDK_OFFLINE,
    LINK_SDK_BUSY, LINK_SDK_NOMEM, LINK_SDK_IO, LINK_SDK_TIMEOUT,
    LINK_SDK_PROTOCOL, LINK_SDK_REMOTE, LINK_SDK_CANCELED,
    LINK_SDK_BUFFER_SMALL
} link_sdk_result_t;
typedef enum {
    LINK_SDK_SECURITY_AES128_CBC = 0, /**< 默认加密；gateway_secret 必填，失败不降级明文 */
    LINK_SDK_SECURITY_PLAINTEXT = 1   /**< 显式明文；仅用于回环测试或宿主明确选择的无加密链路 */
} link_sdk_security_t;
typedef enum { LINK_SDK_REPLY, LINK_SDK_REPORT, LINK_SDK_CONNECTED,
               LINK_SDK_DISCONNECTED } link_sdk_event_kind_t;
typedef struct {
    link_sdk_event_kind_t kind;
    link_sdk_result_t result;
    uint64_t token;          /* 非请求事件为零 */
    const char *topic;       /* 连接事件为 NULL */
    const uint8_t *json;     /* 解密后的载荷，不保证有结束符 */
    size_t json_size;
} link_sdk_event_t;
typedef void (*link_sdk_event_fn)(void *context, const link_sdk_event_t *event);
typedef struct {
    size_t struct_size;
    const char *host, *gateway_id, *gateway_secret;
    uint16_t tcp_port;       /* 零使用协议默认端口 8586 */
    link_sdk_security_t security;
    link_sdk_event_fn on_event;
    void *context;
} link_sdk_config_t;

link_sdk_result_t link_sdk_create(const link_sdk_config_t *config, link_sdk_t **out);
link_sdk_result_t link_sdk_start(link_sdk_t *sdk);
link_sdk_result_t link_sdk_read(link_sdk_t *sdk, const char *sid,
                                uint32_t timeout_ms, uint64_t *token);
link_sdk_result_t link_sdk_read_wait(link_sdk_t *sdk, const char *sid,
                                     uint32_t timeout_ms, char *reply,
                                     size_t capacity, size_t *written);
link_sdk_result_t link_sdk_write(link_sdk_t *sdk, const char *sid, const char *key,
                                 const char *scalar_json, uint32_t timeout_ms, uint64_t *token);
link_sdk_result_t link_sdk_stop(link_sdk_t *sdk);
void link_sdk_destroy(link_sdk_t *sdk);
#ifdef __cplusplus
}
#endif
#endif
```

语义要点：`write` 只接受恰好一个字符串、有限 JSON 数字或布尔字面量；`timeout_ms` 须非零（单调时钟）；`read/write` 返回 OK 仅表示已入队，异步完成恰有一次 `REPLY`；`read_wait` 复用同一请求表但不发异步 `REPLY`；`written` 不含终止零，容量不足返回 `LINK_SDK_BUFFER_SMALL` 且不截断；`security` 零值默认加密。

## 4. Topic 解析：剥离业务单例，改为显式值对象校验

现状（`src/business/link/topic.c:246–258`）在解析函数内直接读取 `system_get_device_sn()` 和 `cloud_link_snapshot_get()`，还耦合命令分发回调表 `g_link_commands`：

```c
// 旧：topic.c:246–258
const char* sn = system_get_device_sn();
cloud_link_snapshot_t cloud = {0};
cloud_link_snapshot_get(&cloud);
if (view.target.length != 0 &&
    !link_topic_segment_equals(&view.target, "all") &&
    !link_topic_segment_equals(&view.target, sn) &&
    !link_topic_segment_equals(&view.target, cloud.gateway_id)) {
    return false;
}
```

改法：SDK 侧只保留纯 `link_topic_parse()` 和 `link_topic_target_allowed()`，由实例配置提供 `gateway_id` / `local_id` 值；业务命令路由表留在宿主 `sdk_bridge.c`：

```c
// 新：sdk/link/src/topic.c（无 cloud.h / version.h / pkg_logger 依赖）
typedef struct {
    const char* gateway_id; /* 来自 link_sdk_config_t 深拷贝 */
    const char* local_id;   /* 可为 NULL；若配置则允许目标匹配本机 ID */
} link_topic_identity_t;

bool link_topic_target_allowed(const link_topic_view_t* view,
                               const link_topic_identity_t* id) {
    if (!view || !id || !id->gateway_id) return false;
    if (view->target.length == 0) return true;
    if (link_topic_segment_equals(&view->target, "all")) return true;
    if (link_topic_segment_equals(&view->target, id->gateway_id)) return true;
    return id->local_id && id->local_id[0] != '\0' &&
           link_topic_segment_equals(&view->target, id->local_id);
}
```

## 5. 请求队列：全局链表改实例结构 + 连接代次匹配

先按函数迁移，不重写 `request.c:16–155` 已验证的 `link_request_lifecycle_*` 状态机：

| 当前代码（`src/business/link/request.c`） | 迁入位置 | 具体改动 |
| --- | --- | --- |
| `request.c:16–155` `link_request_lifecycle_*` | `request_state.c` | 保留发送持有、应答完成、取消与释放判定 |
| `request.c:173, 178, 183` 全局链表/锁/条件变量 | `request_queue.c` | 迁入 `link_req_queue_t` 实例成员；禁止共用全局 `link_send_pools` |
| `link_request_enqueue()` | `request_queue.c` | 复制请求，预留完成容量，锁内登记后才唤醒发送者 |
| `link_request_take_for_send()` | `io_tx.c` 调队列接口 | 取出时获取发送引用；锁外做网络 I/O |
| `link_request_complete_send()` | `request_queue.c` | 无论成功/失败/取消都归还发送引用 |
| `link_request_match_response()`（`424–445`） | `request_match.c` | 先判 `conn_gen` 及响应 Topic，再匹配 `seqid` |
| `link_request_wait_response()`（`316–356`） | `request_wait.c` | 锁内摘链、接管缓冲、释放等待者引用；锁外拷贝并归还 |

```c
// 新：sdk/link/src/request_internal.h
typedef struct {
    struct list_head node;
    link_request_lifecycle_t lifecycle;
    pthread_cond_t wait;          /* 仅同步等待者使用 */
    uint64_t token;               /* 实例内单调递增，永不复用 */
    uint64_t conn_gen;            /* 入队/发送时绑定的连接代次 */
    uint32_t seqid;               /* 线上协议十进制 id */
    bool is_sync;                 /* true: read_wait；false: 异步 read/write */
    bool wait_timed_out;
    link_sdk_result_t result;
    link_topic_view_t topic_view;
    char topic[LINK_TOPIC_CAPACITY];
    uint8_t* payload;
    size_t payload_size;
    uint8_t* reply;
    size_t reply_size;
} link_req_item_t;

typedef struct {
    pthread_mutex_t lock;
    pthread_cond_t not_empty;     /* CLOCK_MONOTONIC 属性初始化 */
    struct list_head heads;
    size_t count;
    size_t max_count;             /* 每实例背压上限 */
    uint64_t next_token;
    uint64_t conn_gen;            /* 每次重连成功后 +1 */
    bool stopping;
} link_req_queue_t;
```

```c
// 新：sdk/link/src/request_match.c
bool link_req_queue_match(link_req_queue_t* q, uint64_t rx_conn_gen,
                          uint32_t seqid, const link_topic_view_t* rx_topic,
                          uint8_t* reply_owned, size_t reply_size) {
    bool matched = false;
    pthread_mutex_lock(&q->lock);
    struct list_head* it = NULL;
    list_for_each(it, &q->heads) {
        link_req_item_t* req = list_entry(it, link_req_item_t, node);
        if (req->conn_gen != rx_conn_gen) continue;
        if (req->seqid != seqid) continue;
        if (!link_topic_matches_reply(&req->topic_view, rx_topic)) continue;
        if (!link_request_lifecycle_accept_response(&req->lifecycle)) continue;

        req->reply = reply_owned;      /* 转移所有权 */
        req->reply_size = reply_size;
        req->result = LINK_SDK_OK;
        if (req->is_sync) {
            pthread_cond_broadcast(&req->wait);
        }
        matched = true;
        break;
    }
    pthread_mutex_unlock(&q->lock);
    return matched;
}
```

## 6. 入站拆帧解密与出站加密：修复 3 个真实边界缺陷

对照 `src/business/link/transport.c:835–886`，迁移时必须一并修正：

1. **空载荷越界读（`transport.c:838`）**：`'{' != buffer[0] || '}' != buffer[buffer_len - 1]` 在 `buffer_len == 0` 时读 `buffer[-1]`。
2. **解密失败静默放行（`transport.c:841–844`）**：`__message_try_decrypt` 返回 false 后仍把密文当明文往后传；且用 `strlen(dec_buffer)` 计算长度。
3. **写越界与内存泄漏（`transport.c:867–873, 880`）**：判定 `buffer_len > sizeof(node->buffer)` 后执行 `node->buffer[node->len] = '\0'`（等于容量时越界 1 字节）；且超限分支直接 `return true` 未归还 `node`。

```c
// 新：sdk/link/src/io_rx.c（显式策略分支 + 显式解密长度）
static link_sdk_result_t decode_payload(const link_sdk_config_t* cfg,
                                        const uint8_t* raw, size_t raw_len,
                                        uint8_t* plain, size_t plain_cap,
                                        size_t* plain_len) {
    if (!raw || raw_len == 0) return LINK_SDK_PROTOCOL;
    if (cfg->security == LINK_SDK_SECURITY_PLAINTEXT) {
        if (raw_len > plain_cap) return LINK_SDK_PROTOCOL;
        memcpy(plain, raw, raw_len);
        *plain_len = raw_len;
        return LINK_SDK_OK;
    }
    /* AES-128-CBC 模式：不按首尾字节猜明文，解密失败直接丢弃 */
    return link_crypto_aes128_cbc_decrypt(cfg->gateway_secret,
                                          raw, raw_len,
                                          plain, plain_cap, plain_len);
}
```

出站加密（现状 `transport.c:1282–1289` 用全局 `link_force_enabled()` 隐式切换，且失败日志直接打印 `buffer->req_buffer` 控制载荷）：

```c
// 新：sdk/link/src/io_tx.c（只认实例字段，日志脱敏）
const uint8_t* body = req->payload;
size_t body_len = req->payload_size;
uint8_t cipher[LINK_COMMAND_BUFFER_SIZE];

if (sdk->security == LINK_SDK_SECURITY_AES128_CBC) {
    size_t cipher_len = 0;
    link_sdk_result_t cr = link_crypto_aes128_cbc_encrypt(
        sdk->secret, req->payload, req->payload_size,
        cipher, sizeof(cipher), &cipher_len);
    if (cr != LINK_SDK_OK) {
        return LINK_SDK_PROTOCOL; /* 不输出 req->payload 或 sdk->secret */
    }
    body = cipher;
    body_len = cipher_len;
}

size_t frame_len = 0;
if (!link_frame_encode(req->topic, body, body_len,
                       tx_buf, sizeof(tx_buf), &frame_len)) {
    return LINK_SDK_PROTOCOL;
}
```

## 7. 同步读取与兼容层：`link_sdk_read_wait()` 与双分支包装

`request.c:351`（位于 `link_request_wait_response()`，`request.c:316` 起）当前用 `snprintf` 复制响应，容量不足时仍可能返回成功。新实现使用显式截断检查：

```c
static link_sdk_result_t reply_copy(const uint8_t* json, size_t bytes,
                                    char* out, size_t capacity, size_t* written) {
    if (!out || !capacity || !written) return LINK_SDK_INVALID;
    *written = 0;
    out[0] = 0;
    if (!json || !bytes || memchr(json, 0, bytes)) return LINK_SDK_PROTOCOL;
    *written = bytes;
    if (bytes >= capacity) return LINK_SDK_BUFFER_SMALL;
    memcpy(out, json, bytes);
    out[bytes] = 0;
    return LINK_SDK_OK;
}
```

`link_sdk_read_wait()` 先登记等待项、再唤醒发送线程；锁内只做状态判定与摘链，拷贝和释放都在锁外完成：

```c
// 新：sdk/link/src/api.c（核心骨架）
link_sdk_result_t link_sdk_read_wait(link_sdk_t* sdk, const char* sid,
                                     uint32_t timeout_ms, char* reply,
                                     size_t capacity, size_t* written) {
    if (!sdk || !sid || !sid[0] || !timeout_ms || !reply || !capacity || !written) {
        return LINK_SDK_INVALID;
    }
    *written = 0;
    reply[0] = '\0';
    if (is_sdk_callback_thread(sdk)) return LINK_SDK_STATE;

    struct timespec deadline = monotonic_after_ms(timeout_ms);
    link_req_item_t* req = NULL;
    link_sdk_result_t rc = link_req_queue_enqueue_read_sync(sdk, sid, &req);
    if (rc != LINK_SDK_OK) return rc;

    pthread_mutex_lock(&sdk->reqs.lock);
    while (!req_is_terminal(req) && !sdk->reqs.stopping) {
        if (pthread_cond_timedwait(&req->wait, &sdk->reqs.lock, &deadline) == ETIMEDOUT) {
            req->wait_timed_out = true;
            req->result = LINK_SDK_TIMEOUT;
            (void)link_request_lifecycle_cancel(&req->lifecycle);
            break;
        }
    }
    if (!req_is_terminal(req) && sdk->reqs.stopping) {
        req->result = LINK_SDK_CANCELED;
        (void)link_request_lifecycle_cancel(&req->lifecycle);
    }

    list_del_init(&req->node);
    sdk->reqs.count--;
    uint8_t* body = req->reply;
    size_t body_len = req->reply_size;
    req->reply = NULL;
    req->reply_size = 0;
    rc = req->result;
    bool need_free = link_request_lifecycle_release(&req->lifecycle);
    pthread_mutex_unlock(&sdk->reqs.lock);

    if (rc == LINK_SDK_OK) rc = reply_copy(body, body_len, reply, capacity, written);
    free(body);
    if (need_free) req_item_destroy(req);
    return rc;
}
```

宿主 `link_cmd_device_attr_get(sid, buffer, buffer_size)` 的 4 处真实调用方存在**异步与同步两种语义**，兼容包装必须同时支持：

| 调用点 | 传入参数 | 实际语义与返回值依赖 |
| --- | --- | --- |
| `src/business/device/control.c:166` | `(device->device_id, NULL, 0)` | 异步刷新，返回入队结果 |
| `src/business/device/control.c:176` | `(device->device_id, NULL, 0)` | 异步刷新，返回入队结果 |
| `src/business/link/scheduler.c:113` | `(device_id, NULL, 0)` | 周期异步同步，忽略返回值 |
| `src/business/voice/queue.c:466` | `(buffer->device_id, rsp_buffer, COMM_LARGE_BUFFER_SIZE)` | 同步读取，检查 `rsp_buffer[0] == '\0'` |

```c
/* src/business/link/sdk_bridge.c */
bool link_cmd_device_attr_get(char* sid, char* buffer, int buffer_size) {
    if (!sid || !sid[0]) return false;
    if (buffer == NULL && buffer_size == 0) return bridge_read_async(sid) == LINK_SDK_OK;
    if (buffer == NULL || buffer_size <= 0) return false;
    size_t written = 0;
    return bridge_read_wait(sid, buffer, (size_t)buffer_size, &written) == LINK_SDK_OK;
}
```

## 8. 宿主装配与可控启停（`startup.c` / `signal.c`）

现状：`src/app/app.c:201` 调 `business_services_start()`（`src/business/startup.c:133–139` 调 `void link_init()` → `transport.c:1612–1640` 创建 5 个 `pthread_detach` 线程），`src/business/signal.c:41` 调 `business_services_stop()`（当前仅停 `intercom_stop()`）。

```c
// src/business/startup.c
#ifdef USE_LINK_SDK
if (link_bridge_start() != 0) {
    link_bridge_stop();
    return;
}
#else
link_init();
#endif

void business_services_stop(void) {
    intercom_stop();
#ifdef USE_LINK_SDK
    link_bridge_stop(); /* 内部调 link_sdk_stop + link_sdk_destroy */
#endif
}
```

## 9. 线程、事件与资源契约（实现验收条件）

- `create` 校验 `struct_size`、必填字符串与回调，失败置 `*out=NULL`；深拷贝地址、ID、密钥，释放前清除密钥。
- 生命周期由同一宿主线程串行管理：创建 → 启动 → 停止 → 销毁。首版停止后不复启，重复 `stop` 幂等成功。
- 一个可 join 的 I/O 线程独占描述符、解析缓存及连接代次；一个可 join 的分发线程串行回调，总在解锁后调用。回调内可异步提交，不可阻塞等待同一分发线程，不可 `stop/destroy`。事件指针仅在本次回调内有效。
- 每实例限制帧长、未完成请求数、待发字节及事件积压；提交前预留终态事件容量，满载返回 `BUSY`。
- `stop` 先禁止入队、唤醒 `select` 与条件等待、结束重连并取消未完成请求，再排空终态回调、join 两线程后释放队列和锁。不在异步信号处理器中 join。

## 10. 端到端测试与回环验证矩阵

| 输入顺序 | 必须观察到的结果 |
| --- | --- |
| 半个帧头 → 剩余帧头与半个正文 → 余下正文 | 前两次不分发，最后一次恰好分发一次 |
| 一个读请求 → 同序号错误 Topic → 主动报告 → 正确应答 | 报告单独分发，前两种输入均不结束读取 |
| 请求 A、B → B 应答 → A 应答 → A 重复应答 | 各自 token 完成一次，内容不串用 |
| 发送线程持有引用 → 等待超时 → 发送线程归还引用 | 超时一次，最后一次归还后才销毁，无悬空引用 |
| 正文为 `{}`，容量分别为 2、3 | 前者 `BUFFER_SMALL` 且输出为空，后者成功，均报告 2 字节 |
| 等待中 `stop`，随后注入迟到应答 | 返回 `CANCELED`，待处理及借出缓冲归零，不再触发回调 |

## 11. 分阶段执行清单、独立构建与回退

1. **固定基线**：根 `CMakeLists.txt:773–834` 虽声明 `link_stage01_tests`，但检查的是不存在的 `tests/business/link/link_stage01_tests.c`。先补齐脱敏报文与测试目标，不能把跳过目标视为通过。
2. **先抽纯协议**：`frame.c`、`topic.c`、`request.c`、`device.c:145` 离线差分验证。
3. **再抽运行时**：假网关与假时钟跑通第 10 节矩阵，循环启停验证线程/描述符/内存回基线。
4. **切换产品适配**：按设备读 → 主动上报 → 写 → 组控启用；同一连接仅一个 socket 所有者，以 `-DUSE_LINK_SDK=OFF` 回退。
5. **独立构建验收命令**（工程建成后执行）：

```sh
cmake -S sdk/link -B build/link -DBUILD_TESTING=ON
cmake --build build/link
ctest --test-dir build/link --output-on-failure --no-tests=error
cmake --install build/link --prefix stage/link
```

## 12. 跨 SDK 放行单（均待审批）

| 编号 | 推荐决策 | 未批准时阻塞范围及签收证据 |
| --- | --- | --- |
| LK-01 入站交接 | Link 唯一负责拆帧、解密、Topic 校验、请求匹配和终态；按事件交付原正文指针与显式长度。属性正文的唯一解释者见 [上报计划 DR-01](../设备属性上报SDK抽取执行计划.md) | 阻塞接收接口冻结及两库联调。提交同一夹具的 Topic、长度、来源、token、终态次数及通知次数 |
| LK-02 会话切换 | 按能力验收，但只按整会话移交 socket；未迁移的旧协议族经同一所有者私有转发 | 阻塞产品切流。提交协议族路由表、停启前后线程/描述符计数与零重发记录 |
| LK-03 发布范围 | 已知网关首版与发现等能力分开签收；删旧 `transport.c` 须全部在用能力通过 | 阻塞发布。附独立安装消费者链接记录、amd64 互通与 SSD202 实板记录 |

本文交付的是设计和验收条件；未实现上述接口，未宣称独立 SDK、板测或迁移测试已经通过。
