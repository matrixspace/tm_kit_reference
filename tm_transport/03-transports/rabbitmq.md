---
title: RabbitMQ 传输
library: tm_transport
headers: [tm_kit/transport/rabbitmq/RabbitMQComponent.hpp, tm_kit/transport/rabbitmq/RabbitMQImporterExporter.hpp, tm_kit/transport/rabbitmq/RabbitMQOnOrderFacility.hpp]
keywords: [RabbitMQ, RabbitMQComponent, RabbitMQImporterExporter, RabbitMQOnOrderFacility, amq.topic, exchange, vhost, durable, auto_delete, passive, persistent, AMQP, librabbitmq, topic 通配, 消息队列, ttl_ms, ACK, 同步移除]
---

# RabbitMQ 传输

**本篇核对版本：** tm_transport `develop` 的代码合并提交 [`d1e92a6`](https://github.com/matrixspace/tm_transport/commit/d1e92a6)，2026-12-14。这是本篇的专项校验，不表示全套文档已按同一版本重新核对；全局旧基线及本篇专项记录见 `VERSIONS.json`。

## 用途与交付边界

AMQP 0-9-1 broker 传输，支持 topic 广播和 RPC/on-order facility，只适用于 `RealTimeApp`。回测应使用文件输入或本地 mock。

- 广播：每次订阅创建独立的 broker 命名临时队列、连接和消费线程，匹配的各队列分别收到一份消息。
- RPC：命名请求队列；同 locator 的逻辑客户端在组件内共用回复队列和消费连接。多个服务进程竞争消费同一个请求队列，断线重投仍可能重复处理，业务需自行考虑幂等。
- 发布只检查 `amqp_basic_publish` 的本地返回值，**不启用 publisher confirms，不处理 mandatory return，不自动重连或重发**。本地成功不等于 broker 接收、路由或业务完成。
- 广播临时队列在连接关闭后删除，没有离线补发保证；默认不设置发布端消息 TTL 也不改变这一点。

源码：`tm_transport/src/rabbitmq/RabbitMQComponent.cpp`；公开组件头文件：`tm_transport/tm_kit/transport/rabbitmq/RabbitMQComponent.hpp`。

## Locator 与配置

高层 channel 示例：

```text
rabbitmq://127.0.0.1::guest:guest:amq.topic
rabbitmq://127.0.0.1::guest:guest:amq.topic[durable=true]
rabbitmq://127.0.0.1::guest:guest:amq.topic[ttl_ms=60000]
rabbitmq://127.0.0.1::guest:guest:amq.topic[vhost=/,durable=true,ttl_ms=60000]
```

直接调用 `ConnectionLocator::parse` 时不带 `rabbitmq://` 前缀。多个属性放在同一对方括号内，以逗号分隔。

| 字段/属性 | 含义与生效位置 | 默认 |
|---|---|---|
| host / port / userName / password | AMQP 连接身份；port=0 使用普通连接5672，配置TLS时5671 | 由locator指定 |
| identifier | 广播为exchange名，RPC为请求队列名；两者是不同概念和命名空间 | 由locator指定 |
| `vhost` | AMQP virtual host，参与发布连接复用身份 | `/` |
| `passive` | 广播订阅端只检查exchange，不创建；不控制临时订阅队列 | `false` |
| `durable` | 广播订阅端声明exchange的持久性；不把订阅队列变成durable | `false` |
| `auto_delete` | 广播订阅端声明exchange的auto-delete属性 | `false` |
| `ttl_ms` | **广播发布端**逐消息TTL，0或省略不发送expiration属性 | `0`，不设置 |
| `persistent` | **RPC请求**delivery mode；广播仍固定非持久化 | `false` |

exchange 类型固定为 `topic`。订阅声明已存在的exchange时属性必须匹配，例如内置 `amq.topic` 应匹配其durable属性；不能借由重声明改变现有exchange配置。publisher不声明exchange，必须先由订阅方或运维创建。

广播订阅队列固定为非durable、exclusive、auto-delete。RPC服务端请求队列固定声明为非durable、非exclusive、非auto-delete；locator里的durable/auto_delete不改变这些参数，已有不同属性的请求队列会声明失败。RPC回复队列为临时exclusive/auto-delete队列。

TLS从环境的 `TLSClientConfigurationComponent` 按host/port选择。当前RabbitMQ实现关闭peer及hostname校验，不能将加密连接等同于已校验broker身份。

### 广播 TTL

- `ttl_ms` 只在获取发布函数时解析，范围为0至315360000000毫秒（匹配本机RabbitMQ 3.13的十年上限）。空值、负数、非整数、溢出及超范围在创建发布连接前报配置错误。
- 默认从历史固定1000ms改为不设置；需要旧行为时显式写 `ttl_ms=1000`。`ttl_ms=60000` 表示60秒。
- 0通过**省略expiration属性**实现，不发送AMQP expiration字符串 `"0"`；后者表示尽量立即投递，语义不同。
- 同一消息在各订阅队列中分别过期。此TTL限制broker队列内的等待，不是业务回调的执行时长；已投递、尚未ACK的客户端积压不能等同于待投递消息。
- broker队列TTL/策略仍然生效，较短者优先；临时队列删除、hook拒绝和业务失败也不由TTL解决。
- 每个发布函数捕获独立TTL，outbound hook路径同样生效。发布连接仅按host/port/user/password/vhost复用，不因TTL值变化新增socket；TLS仍由该环境组件按host/port选择。

RPC请求仍设置5000ms消息TTL，回复不设置TTL。请求队列过期不是客户端调用级deadline，不能据此期待future在5秒自动失败或清理所有未完成请求。

## 使用工厂与协议

```cpp
#include <tm_kit/transport/rabbitmq/RabbitMQComponent.hpp>
#include <tm_kit/transport/rabbitmq/RabbitMQImporterExporter.hpp>
#include <tm_kit/transport/rabbitmq/RabbitMQOnOrderFacility.hpp>

namespace rq = dev::cd606::tm::transport::rabbitmq;
```

Environment继承 `rq::RabbitMQComponent`，通过以下工厂构建：

| 工厂 | 主要入口 |
|---|---|
| `RabbitMQImporterExporter<Env>` | `createImporter` / `createTypedImporter<T>` / `createExporter` / `createTypedExporter<T>` |
| `RabbitMQOnOrderFacility<Env>` | `createTypedRPCOnOrderFacility<A,B>`，以及facility wrapper和one-shot调用辅助函数 |

工厂内部使用 `infra::RealTimeApp<Env>`。订阅topic原样交给broker：`.`分词，`*`匹配一个词，`#`匹配零个或多个词。不要套用其他传输的通配规则。

直接组件入口保持原签名：

- `rabbitmq_addExchangeSubscriptionClient` 返回订阅编号；`rabbitmq_removeExchangeSubscriptionClient` 移除。
- `rabbitmq_getExchangePublisher` 返回 `void(ByteDataWithTopic&&)` 发布函数，可指定outbound hook。
- `rabbitmq_setRPCQueueClient` 返回requester，并可输出客户端编号；移除时传locator和编号。
- `rabbitmq_setRPCQueueServer` 返回replier，其bool参数表示final。

RPC通过correlation id关联请求和回复，reply_to指定回复队列；框架将content_type `"final"`作为最终回复标记。服务端路由按每次请求的独立代次登记，final本地发送成功才清理同代次；发送失败保留路由。旧final不会清除后来的同id路由，但协议不支持任意并发同id独立业务请求的消歧。

## ACK、错误与停止

### 消息结算

1. hook和回调正常返回后ACK，表示消息已交入数据流，**不表示下游业务完成**。stop在回调执行中到达，正常返回的这条消息仍会ACK。
2. stop已生效而新投递尚未进入处理时，reject并requeue；但关闭exclusive队列仍会删除其消息，不构成离线保留。
3. hook返回空、hook或回调异常按已约定的坏消息策略reject、不重投，避免Ignore模式下毒消息循环。typed importer反序列化返回失败时，回调正常返回但不发布数据，组件会ACK；应用应监测此类丢弃。
4. ACK发送失败停止消费并关闭连接，不再对同一投递补发reject；投递结果不确定，由broker处理连接关闭后的未确认消息。

服务端hook成功后登记RPC路由；回调异常清理本次代次，不残留失败路由、不删除后来的请求。正常等待业务final的路由不增加任意自动超时；异步下游无回复仍需上层结束请求。

### ExceptionPolicy

| 策略 | 本地发布失败 | 读侧hook/回调的std异常 |
|---|---|---|
| `Throw`（默认） | 抛异常，含rabbitmq-c错误原因 | 记录并停止消费，避免异常逃出线程导致terminate |
| `IgnoreForWriteAndThrowForRead` | 记录，不向调用方抛出 | 记录并停止消费 |
| `IgnoreForWriteAndStopForRead` | 记录，不向调用方抛出 | 记录并停止消费 |
| `Ignore` | 忽略 | 坏消息拒绝后继续 |

连接/channel致命错误一律停止消费；正常的consume超时继续等待。ACK发送失败即使Ignore也停止。没有自动恢复，重启订阅会新建队列。创建连接/声明或非法TTL等设置错误仍会抛出，不受写侧Ignore豁免。

发布函数返回void，非Throw策略下调用方没有bool发送结果；组件不替应用补发。发送前的序列化/outbound hook异常也不自动重试。

### 生命周期与并发

- 共享发布连接的写操作受mutex保护；每个广播订阅独立连接与线程，RPC逻辑客户端按locator复用回复连接。
- 订阅回调不持组件全局锁；RPC客户端使用独立可递归回调gate。外部remove在释放组件锁后等待该客户端正在执行的回调；最后一个RPC客户端还等待消费线程清理。
- 回调内移除自身不能等待自己：只阻止后续投递，当前回调必须先返回，才能销毁其捕获对象。不要在组件自身回调内析构整个环境/组件，也要避免不同回调互相等待形成环。
- 普通/typed importer的 `control("stop")` 已同步执行，且等待时不持importer自身mutex；`restart`重新建立订阅，不补停机期间数据。
- 组件析构先停止消费者，再释放发布连接。外部线程必须先停止使用环境，不能与环境析构并发调用API。
- `rabbitmq_threadHandles()`返回消费线程诊断handle，不是连接计数。自身移除的退休线程完成前仍参与；同locator最多一项，活跃条目优先。

## 测试与范围

实现与记录见 [tm_transport开发任务](https://github.com/matrixspace/tm_transport/blob/d1e92a6/doc/20261214-rabbitmq-reliability/README.md)，以及 [F1–F7评审修复](https://github.com/matrixspace/tm_transport/blob/d1e92a6/doc/20261214-rabbitmq-reliability/code-review.md)。

- 本机RabbitMQ 3.13.7，AMQP guest；管理凭据通过环境变量传入。
- 功能、TTL、发送失败、确定性移除/ACK/路由/连接缓存回归通过；ASan/UBSan及leak检测的范围见任务记录。
- 当前最终代码在21:24:27–21:34:35完成10分8秒、22/22配置通过，总发送9,660,720条、投递18,075,690次，完整作用域unacked=0、队列清理通过。4分钟混合稳定性中FD/线程及末分钟RSS稳定。
- 22组包含预热、64B/1KiB/64KiB的单/多线程与接收者矩阵、阶梯及并行混合负载。旧20分钟报告属于当时版本，不能当作当前最终代码重新完成20分钟验证。
- 长压测只覆盖所列正常负载，不能替代故障注入或穷尽所有退出交错；broker CPU因宿主进程不可见未采集。

测试入口：`tm_transport/test/rabbitmq_test/run_tests.py` 和 `run_bench.py`；完整10分钟用 `--duration-minutes 10`，默认20分钟，`--quick`只是两组预检。

## 相关章节

- [广播](../01-broadcast.md)
- [远程设施](../02-facilities.md)
- [并发支持](../08-concurrency.md)
- [心跳与告警](../05-heartbeat-and-alert.md)
- [安全](../06-security.md)
