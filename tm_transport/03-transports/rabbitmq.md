---
title: RabbitMQ 传输
library: tm_transport
headers: [tm_kit/transport/rabbitmq/RabbitMQComponent.hpp, tm_kit/transport/rabbitmq/RabbitMQImporterExporter.hpp, tm_kit/transport/rabbitmq/RabbitMQOnOrderFacility.hpp]
keywords: [RabbitMQ, RabbitMQComponent, RabbitMQImporterExporter, RabbitMQOnOrderFacility, amq.topic, exchange, vhost, durable, auto_delete, passive, persistent, AMQP, librabbitmq, topic 通配, 消息队列, ttl_ms, ACK, 同步移除, ExceptionPolicy, 重新投递, 竞争消费]
---

# RabbitMQ 传输

**本篇核对版本：** tm_transport `develop` @ `ae112f0`（RabbitMQ 实现自 `d1e92a6` 起未再改动），2026-12-17。行为与实测见 tm_transport `doc/20261214-rabbitmq-reliability/README.md`。

## 用途

基于 AMQP 0-9-1 的消息中间件传输。**同时支持广播与 on-order facility**，只适用于 `RealTimeApp`（底层节点基于 `RealTimeApp`），回测应使用文件输入或本地 mock。

选它的理由：需要 broker 做 topic 通配路由/扇出、多个服务进程竞争消费同一请求队列，或者已有 RabbitMQ 基础设施。选它的问题：多一跳 broker，延迟高于直连的 ZeroMQ。

**交付边界（先看这里）**：

- 广播：每次订阅在 broker 上创建一个**临时队列**（exclusive、auto-delete、非 durable），独立连接和消费线程。连接关闭后队列删除，**没有离线补发保证**。
- RPC：命名请求队列，多个服务进程竞争消费，**竞争消费 + 故障重投可能重复处理**，业务需自行保证幂等。
- 发布：只检查 `amqp_basic_publish` 的**本地返回值**（`src/rabbitmq/RabbitMQComponent.cpp:316`–`:340`）。**不启用 publisher confirm，不处理 mandatory return，不自动重连或重发**。本地成功不等于 broker 接收、路由或业务完成。
- ACK：处理成功返回后 ACK，表示消息已交入数据流，**不表示下游业务完成**。

## 头文件与命名空间

```cpp
#include <tm_kit/transport/rabbitmq/RabbitMQComponent.hpp>
#include <tm_kit/transport/rabbitmq/RabbitMQImporterExporter.hpp>
#include <tm_kit/transport/rabbitmq/RabbitMQOnOrderFacility.hpp>

namespace dev::cd606::tm::transport::rabbitmq
```

## 核心类型与签名

### 1. `RabbitMQComponent`（`RabbitMQComponent.hpp:25`）

Environment 组件。加入 `infra::Environment<...>` 后，`tm_transport` 才知道可以在本进程建立 RabbitMQ 连接。异常类型 `RabbitMQComponentException`（`:20`）。

```cpp
// tm_kit/transport/rabbitmq/RabbitMQComponent.hpp:34
enum ExceptionPolicy {
    Throw
    , IgnoreForWriteAndThrowForRead
    , IgnoreForWriteAndStopForRead
    , Ignore
};
RabbitMQComponent(ExceptionPolicy exceptionPolicy=ExceptionPolicy::Throw);

// :50 / :57 — 广播订阅（topic 为 AMQP 通配格式）
uint32_t rabbitmq_addExchangeSubscriptionClient(ConnectionLocator const &locator,
                std::string const &topic,
                std::function<void(basic::ByteDataWithTopic &&)> client,
                std::optional<WireToUserHook> wireToUserHook = std::nullopt);
void rabbitmq_removeExchangeSubscriptionClient(uint32_t);

// :61 — 发布函数；locator 的 ttl_ms 指定逐消息 TTL
std::function<void(basic::ByteDataWithTopic &&)> rabbitmq_getExchangePublisher(
                ConnectionLocator const &locator,
                std::optional<UserToWireHook> userToWireHook = std::nullopt);

// :63 / :69 — RPC 客户端（返回值是 requester）
std::function<void(basic::ByteDataWithID &&)> rabbitmq_setRPCQueueClient(
                ConnectionLocator const &locator,
                std::function<void(bool, basic::ByteDataWithID &&)> client,
                std::optional<ByteDataHookPair> hookPair = std::nullopt,
                uint32_t *clientNumberOutput = nullptr);
void rabbitmq_removeRPCQueueClient(ConnectionLocator const &locator, uint32_t clientNumber);

// :70 — RPC 服务端（返回值是 replier，bool 表示 final）
std::function<void(bool, basic::ByteDataWithID &&)> rabbitmq_setRPCQueueServer(
                ConnectionLocator const &locator,
                std::function<void(basic::ByteDataWithID &&)> server,
                std::optional<ByteDataHookPair> hookPair = std::nullopt);

// :73 — 诊断用：每 locator 一个消费线程 native handle
std::unordered_map<ConnectionLocator, std::thread::native_handle_type> rabbitmq_threadHandles();
```

`rabbitmq_threadHandles()` 返回的是**消费线程诊断 handle**，不是连接计数。自身移除的退休线程在清理完成前仍参与；同一 locator 最多一项，活跃条目优先。

**`ExceptionPolicy` 行为**（`RabbitMQComponent.hpp:29`–`:39`、`RabbitMQComponent.cpp:156`–`:166`）：

| 策略 | 本地发布失败 | 读侧 hook/回调的 std 异常 |
|---|---|---|
| `Throw`（默认） | 抛 `RabbitMQComponentException`，含 rabbitmq-c 错误原因 | 记录错误并停止消费（**不会**让异常逃出读线程触发 `std::terminate`） |
| `IgnoreForWriteAndThrowForRead` | 记录错误，不向调用方抛出 | 记录错误并停止消费 |
| `IgnoreForWriteAndStopForRead` | 记录错误，不向调用方抛出 | 记录错误并停止消费 |
| `Ignore` | 静默忽略 | 坏消息 `reject(requeue=false)` 后继续消费 |

- 连接/channel 致命错误一律停止消费；正常的 consume 1 秒超时继续等待。
- **ACK 失败即使 `Ignore` 也强制停止消费并关闭连接**。
- **没有自动恢复**；重启订阅会新建队列。创建连接/声明失败、非法 `ttl_ms` 等设置错误仍然抛异常，不受写侧 `Ignore` 豁免。
- 发布函数返回 `void`，非 `Throw` 策略下调用方拿不到 bool 发送结果；组件不替应用补发。发送前的序列化/outbound hook 异常也不自动重试。

### 2. Locator 语法

```
rabbitmq://host:port:userName:password:identifier[vhost=/][durable=true][auto_delete=false][passive=false][persistent=false][ttl_ms=60000]
```

| 字段/属性 | 含义与生效位置 | 默认 |
|---|---|---|
| `host` / `port` | broker 地址；`port=0` 时普通连接用 5672，配置 TLS 时用 5671（`RabbitMQComponent.cpp:70`–`:100`） | 由 locator 指定 |
| `userName` / `password` | AMQP 凭据 | 由 locator 指定 |
| `identifier` | **广播为 exchange 名**，**RPC 为请求队列名**；两者是不同概念和命名空间（`:458`、`:656`） | 由 locator 指定 |
| `vhost` | AMQP virtual host（`:107`），参与发布连接复用身份 | `/` |
| `passive` | 广播订阅端只检查 exchange 是否存在，不创建（`:234`）；不控制临时订阅队列 | `false` |
| `durable` | 广播订阅端声明 exchange 的持久性（`:235`）；**不会**把订阅队列变成 durable | `false` |
| `auto_delete` | 广播订阅端声明 exchange 的 auto-delete 属性（`:236`） | `false` |
| `ttl_ms` | **广播发布端**逐消息 TTL，单位毫秒；`0` 或省略表示不发送 expiration 属性 | `0`，不设置 |
| `persistent` | **RPC 请求**的 delivery mode（`:468`、`:544`）；广播仍固定非持久化（`:356`） | `false` |

示例：`rabbitmq://127.0.0.1::guest:guest:amq.topic[durable=true]`、`rabbitmq://127.0.0.1::guest:guest:amq.topic[ttl_ms=60000]`。

**声明行为**：

- exchange 类型固定为 `topic`（`:233`）。**publisher 不声明 exchange**，必须先由订阅方或运维创建；订阅方以 `passive`/`durable`/`auto_delete` 声明 exchange，属性必须与已存在的 exchange 匹配，不能借重声明改变现有配置。
- 广播订阅队列固定为**非 durable、exclusive、auto-delete**（`:242`：`amqp_queue_declare(..., false, false, true, true, ...)`），使用 broker 生成的空名临时队列。
- RPC 服务端请求队列固定声明为**非 passive、非 durable、非 exclusive、非 auto-delete**（`:667`–`:679`），locator 里的 `durable`/`auto_delete` 不改变这些参数；已有不同属性的同名请求队列会声明失败。
- RPC 回复队列为临时 exclusive / auto-delete 队列（`:472`）。
- **TLS**：从环境的 `TLSClientConfigurationComponent` 按 `(host, port)` 选择（`:72`）。当前 RabbitMQ 实现关闭了 peer 与 hostname 校验（`:78`–`:79`），**不能把加密连接等同于已校验 broker 身份**。

### 3. 广播工厂：`RabbitMQImporterExporter<Env>`（`RabbitMQImporterExporter.hpp:16`）

```cpp
template <class Env, std::enable_if_t<std::is_base_of_v<RabbitMQComponent, Env>, int> = 0>
class RabbitMQImporterExporter {
public:
    // :19 — 原始字节 + topic
    static std::shared_ptr<typename M::template Importer<basic::ByteDataWithTopic>>
    createImporter(
        ConnectionLocator const &exchangeLocator
        , std::string const &topic = ""
        , std::optional<WireToUserHook> wireToUserHook = std::nullopt
    );

    // :65 — 反序列化到 T
    template <class T>
    static std::shared_ptr<typename M::template Importer<basic::TypedDataWithTopic<T>>>
    createTypedImporter(
        ConnectionLocator const &exchangeLocator
        , std::string const &topic = ""
        , std::optional<WireToUserHook> wireToUserHook = std::nullopt
    );

    // :117 / :153 — 对应导出器（第三个参数是心跳名，用于服务发现）
    static std::shared_ptr<typename M::template Exporter<basic::ByteDataWithTopic>>
    createExporter(
        ConnectionLocator const &exchangeLocator
        , std::optional<UserToWireHook> userToWireHook = std::nullopt
        , std::string const &heartbeatName = ""
    );

    template <class T>
    static std::shared_ptr<typename M::template Exporter<basic::TypedDataWithTopic<T>>>
    createTypedExporter(
        ConnectionLocator const &exchangeLocator
        , std::optional<UserToWireHook> userToWireHook = std::nullopt
        , std::string const &heartbeatName = ""
    );
};
```

`createImporter` / `createTypedImporter` 返回的节点实现 `IControllableNode`：`control("stop")` 现在**同步执行**（不再 detach 线程），等待期间不持有 importer 自身 mutex；`control("restart")` 重新建立订阅，不补停机期间数据（`RabbitMQImporterExporter.hpp:46`–`:60`、`:99`–`:113`）。

`createTypedImporter` 在反序列化返回失败时，回调正常返回但不发布数据，组件仍会 ACK 该消息；应用应监测这类静默丢弃。

### 4. Facility 工厂：`RabbitMQOnOrderFacility<Env>`（`RabbitMQOnOrderFacility.hpp:21`）

```cpp
template <class Env, std::enable_if_t<std::is_base_of_v<RabbitMQComponent, Env>, int> = 0>
class RabbitMQOnOrderFacility {
public:
    template <class A, class B>
    static std::shared_ptr<typename infra::RealTimeApp<Env>::template OnOrderFacility<A,B>>
    createTypedRPCOnOrderFacility(
        ConnectionLocator const &locator
        , std::optional<ByteDataHookPair> hooks = std::nullopt
    );
};
```

（定义见 `RabbitMQOnOrderFacility.hpp:186`、`:596`）另有 `facilityWrapper`（`:437`）、`typedOneShotRemoteCall`（`:502`）等辅助入口。

**RPC 协议与路由**：通过 `correlation_id` 关联请求和回复，`reply_to` 指定回复队列，框架用 `content_type="final"` 标记最终回复（`:726`–`:736`）。RPC 请求固定设置 **5000 ms 消息 TTL**（`:545`），回复不设置 TTL；请求队列过期**不是**客户端调用级 deadline，不能据此期待 future 在 5 秒自动失败或清理所有未完成请求。服务端路由按**每次请求的独立代次**登记（`replyQueueMap_[corrID] = route`，`:626`–`:631`），final 回复**本地发送成功**才清除同代次路由（`:737`–`:738`）；发送失败保留路由；hook 成功后才登记路由，回调异常会清理本次代次；旧 final 不会清除同 id 的新路由。协议不支持任意并发同 id 独立业务请求的消歧；正常等待业务 final 的路由没有自动超时，异步下游无回复仍需上层结束请求。

## 最小可用示例

### 广播订阅（含 topic 通配）

来源：`tm_examples/simple_demo/plain_executables/MainLogic.cpp:79–88`

```cpp
auto heartbeatSource = transport::MultiTransportBroadcastListenerManagingUtils<R>
    ::oneBroadcastListener<transport::HeartbeatMessage>(
        r
        , "heartbeatListener"
        , "rabbitmq://127.0.0.1::guest:guest:amq.topic[durable=true]"
        , "simple_demo.plain_executables.#.heartbeat"
    );
```

topic 里的 `#` 是 AMQP 的**多级**通配符（匹配零个或多个词），`*` 是**单级**通配符。框架对 RabbitMQ 的 topic **不做任何转换**（`tm_kit/transport/MultiTransportBroadcastListener.hpp:302` 的 `parseTopic`，RabbitMQ 分支在 `:285` 直接 `return s;`）。

### 发布

来源：`tm_examples/transport_utils/sender.cpp:104–110`（已简化；`address` 由命令行传入，可为 `rabbitmq://...`）

```cpp
auto publisher = transport::MultiTransportBroadcastPublisherManagingUtils<R>
    ::oneByteDataBroadcastPublisher(
        r
        , "pub"
        , address   // 例如 "rabbitmq://127.0.0.1::guest:guest:amq.topic[ttl_ms=60000]"
    );
```

### 服务端 facility（RPC 队列）

来源：`tm_examples/simple_demo/plain_executables/MainLogic.cpp:121–141`（已简化）

```cpp
transport::MultiTransportFacilityWrapper<R>::facilityWrapperWithProtocol
    <basic::proto_interop::Proto, ConfigureCommandPOCO, ConfigureResultPOCO>(
    "rabbitmq://127.0.0.1::guest:guest:test_config_queue"   // test_config_queue 是 RPC 队列名
    , "cfg_wrapper_"
)
```

## 实时 / 回测行为差异

RabbitMQ 传输**只在实时模式可用**（底层节点基于 `RealTimeApp`）。回测中：

| 维度 | 实时 | 回测 |
|---|---|---|
| 可用性 | ✓ | ✗（编译期即失败） |
| 数据来源 | broker 推送 | 文件 importer 或 chain 回放 |
| topic 通配 | broker 端完成过滤，客户端只收匹配的消息 | 无对应机制 |
| 持久化 | exchange 可按 `durable` 声明；广播订阅队列始终是临时队列，无离线保留；`persistent` 只影响 RPC 请求消息的 delivery mode | 不适用 |
| 服务发现 | 心跳走同一 exchange | 配置写死 |

## 易错点

**1. 广播的 `identifier` 是 exchange 名，facility 的 `identifier` 是队列名**

同一个 locator 字符串在两种角色下含义不同：广播时 `identifier` 传给 `amqp_exchange_declare`（`RabbitMQComponent.cpp:229`–`:238`），facility 时作为 `rpcQueue_`（`:458`、`:656`）。用同一个 locator 同时做广播与 facility 会导致队列/exchange 命名冲突。

**2. publisher 不声明 exchange；订阅方 `passive=false` 会创建不存在的 exchange**

默认 `passive=false`，客户端订阅一个不存在的 exchange 会**创建**它，然后永远收不到消息——不报错。排查"订阅了但没数据"时，先确认 exchange 名拼写、以及发布端是否真的在往该 exchange 发。反过来，publisher 也不会创建 exchange，必须先由订阅方或运维声明。

**3. 广播 locator 的 `durable`/`auto_delete`/`passive` 只作用于 exchange 声明**

它们传给 `amqp_exchange_declare`（`:234`–`:236`），**不会**让订阅队列变成 durable —— 广播订阅队列固定为临时 exclusive/auto-delete 队列（`:242`）。声明已存在的 exchange 时属性必须匹配（例如内置 `amq.topic` 应匹配其 durable 属性）；声明参数冲突会报 `PRECONDITION_FAILED`。

**4. RPC 请求队列参数固定，locator 属性改不了**

RPC 服务端请求队列固定声明为非 durable、非 exclusive、非 auto-delete（`:667`–`:679`），`durable`/`auto_delete` 写在 RPC locator 里不生效；若同名队列已存在且属性不同，声明会失败。RPC 回复队列是临时 exclusive/auto-delete 队列（`:472`）。

**5. `amq.topic` 是 broker 内置 exchange，不能自定义参数**

`amq.*` 前缀是 RabbitMQ 保留的内置 exchange；需要自定义 exchange 参数时用非 `amq.` 开头的名字。

**6. AMQP topic 的 `#` 与 `*` 语义与其他传输不同**

AMQP：`*` 匹配恰好一个词，`#` 匹配零个或多个词，用 `.` 分词。Redis/NATS 的分隔与通配规则不同（框架会把 `#` 转成 `*` 给它们，但 `*` 的语义并不等价）。写跨传输的 topic 时只依赖 `#` 作为多级通配。

**7. `persistent` 只作用于 RPC 请求**

`persistent=true` 在 RPC 客户端发送请求时设置 delivery mode（`:468`、`:544`）；广播发布固定 `AMQP_DELIVERY_NONPERSISTENT`（`:356`），写进广播 locator 不生效、不报错。

**8. `ttl_ms` 的语义：默认不设置、0 不是"立即过期"**

- `ttl_ms` 只在获取发布函数时解析（`getExchangePublisher`，`:862`；解析函数 `exchangeExpiration`，`:295`–`:309`），合法范围为 `0..315360000000`（约十年），空值、负数、非整数、溢出或超范围在创建发布连接前抛 `RabbitMQComponentException`。
- 默认 `0` 表示**不发送 AMQP expiration 属性**。AMQP 的 `expiration="0"` 表示尽量立即过期，语义完全不同，所以 0 走的是省略属性。
- 历史版本广播固定 1000 ms 过期；现在默认改为不设置，需要旧行为请显式写 `ttl_ms=1000`。
- 同一消息在各订阅队列中分别过期；这是 broker 队列内的等待上限，不是业务回调执行时长。broker 的队列 TTL/策略仍然生效，较短者优先；临时队列删除、hook 拒绝和业务失败也不由 TTL 解决。
- **不影响 RPC**：RPC 请求固定 5000 ms 过期（`:545`），回复不设置 TTL。
- 每个发布函数捕获自己的 TTL，outbound hook 路径同样生效。**发布连接只按 host/port/user/password/vhost 复用**（`:778`），TTL 值不参与连接身份，不同 TTL 不会分裂连接；TLS 仍按 host/port 由环境组件选择。

**9. ACK / 拒绝语义：ACK 只表示"交入数据流"**

消息结算规则（`EnvelopeGuard`，`:118`–`:144`）：

1. **hook 和回调正常返回后 ACK**（`:203`、`:441`、`:638`）。stop 在回调执行中到达时，已进入回调且正常返回的这条消息仍会 ACK。
2. **stop 已生效而新投递尚未进入处理时**，reject 并 `requeue=true`（guard 默认处置，`:122`、`:126`）；但关闭 exclusive 队列仍会删除其消息，不构成离线保留。
3. **hook 返回空、hook 或回调抛异常**按坏消息策略 `reject(requeue=false)`，不重投，避免 `Ignore` 模式下毒消息循环。
4. **ACK 发送失败**：停止消费并关闭连接，不再对同一投递补发 reject（`:134`–`:143`）；投递结果不确定，由 broker 处理连接关闭后的未确认消息。
5. `createTypedImporter` 反序列化失败时回调正常返回但不发布，消息被 ACK —— 数据静默丢弃，不会重投。

**10. ExceptionPolicy 与发布失败**

后台读侧异常不会逃出工作线程：按策略记录并停止消费（`Ignore` 继续）。连接/channel 致命错误一律停止消费，**没有自动重连**。发布只检查 `amqp_basic_publish` 本地返回值（`:321`–`:331`），`Throw` 抛出带 `amqp_error_string2` 的异常，其他策略记录或忽略；没有 confirm、mandatory return 或自动重发。非 `Throw` 策略下发布函数返回 `void`，调用方无法获知发送失败。

**11. 移除订阅 / 客户端与析构的生命周期**

- **外部 remove 是同步的**：释放组件锁后等待该客户端正在执行的回调和消费线程清理（`removeExchangeSubscriptionClient` `:842`–`:858`；`removeRPCQueueClient` `:916`–`:935`）。RPC 逻辑客户端按 locator 共享回复连接，移除单个客户端只等待该客户端回调；最后一个客户端才停止并等待消费线程。
- **回调内移除自身是不同的例外**：只阻止后续投递，**不能等待自己**；当前回调必须先返回，之后才能销毁其捕获对象（`RabbitMQComponent.hpp:54`–`:56`、`:67`–`:68`）。不要在组件自身回调内析构整个环境/组件，也要避免不同回调互相等待形成环。
- 普通/typed importer 的 `control("stop")` 同步执行且等待时不持 importer 自身 mutex；`restart` 重新建立订阅，不补停机期间数据。
- 组件析构先停止消费者，再释放发布连接（`:821`–`:829`）。外部线程必须先停止使用环境，不能与环境析构并发调用组件 API。

**12. RPC 路由按代次清理，但不支持并发同 id 独立请求**

服务端 final 回复本地发送成功才清理本次请求的代次（`:737`），旧 final 不会清掉后来同 id 的新路由；hook 成功后才登记路由，回调异常会清理本次代次（`:632`–`:637`）。但协议本身无法区分任意并发的同 id 独立请求，不要并发复用同一个 correlation id 发起独立业务请求。正常等待业务 final 的路由没有自动超时；异步下游无回复时仍需上层结束请求。客户端请求发送失败（本地 publish 失败或 client 已停止）会回滚本次 id 映射（`:560`–`:571`）。

**13. 离线消息、竞争消费与重复投递**

广播订阅队列是临时队列：没有离线补发保证，进程退出/连接关闭后未消费消息不会再投递。RPC 请求队列是共享命名队列，多服务进程竞争消费（非严格公平轮询），故障重投或重连时同一条请求可能被重复处理，**不能假设"每个请求只处理一次"**。

**14. vhost 不在基础地址里，只能写在属性块**

AMQP 的 vhost 不是 `host:port` 的一部分，必须写 `[vhost=/myvhost]`。默认 `/`（`RabbitMQComponent.cpp:107`）。多个 vhost 的环境里，忘记写 vhost 会连到 `/` 并报"exchange 不存在"。

## 第三方依赖

| 库 | 版本/包名 | 用途 | 官方文档 |
|---|---|---|---|
| rabbitmq-c | vcpkg 包 `librabbitmq`，pkg-config `librabbitmq` | AMQP 客户端 C 库 | https://github.com/alanxz/rabbitmq-c |
| OpenSSL | 由 rabbitmq-c 传递依赖 | TLS（`TLSClientConfigurationComponent`） | https://www.openssl.org/ |

`tm_transport/meson.build:17` 声明 `rabbitmq_dep = dependency('librabbitmq')`。

## 相关章节

- [各传输的并发支持](../08-concurrency.md) — 本传输的多进程 / 多线程读写结论
- [广播](../01-broadcast.md) — `oneBroadcastListener` / `oneBroadcastPublisher` 的通用用法
- [远程设施](../02-facilities.md) — `setupOneNonDistinguishedRemoteFacility` 等
- [各传输能力矩阵](../00-overview.md) — 与其他传输的对比
- [心跳与告警](../05-heartbeat-and-alert.md) — 心跳默认就跑在 RabbitMQ 上
- [tm_transport 概览](../00-overview.md) — locator 与 channel spec 语法
