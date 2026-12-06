<div align="center">

# GoAIRix

### Go × AI — Think in AI, ship in Go.

**用 Go 构建可靠、工程化、可落地的 AI 基础设施与应用平台。**

*Building reliable, production-ready AI infrastructure and platforms with Go.*

[探索项目](https://github.com/orgs/goairix/repositories) · [参与贡献](#-参与贡献--contributing)

</div>

---

## Go 微服务

GoAIRix 的 [app](https://github.com/goairix/app) 提供一套可直接运行的 Go 服务骨架。可以先把多个业务模块放在一个进程里，作为单体运行。需要独立部署时，各服务沿用同一套 DDD 布局，通过 gRPC 调用或消息事件协作。协议入口调用应用用例，领域层定义业务规则与仓储契约，基础设施层实现契约，由 Wire 完成依赖装配。

### 一次请求如何经过这些组件

`example-order` 和 `example-user` 用一次 Hello 请求演示了三种通信方式。

1. **外部请求走 HTTP 网关。** 客户端请求 `GET /api/order/hello?name=Goairix`。网关匹配 `/api/order` 路由，选择一个已就绪的 order 实例，将请求转发到它的 `/hello`。
2. **服务间通过 gRPC 直连。** 注册中心向 order 提供 user 的可用实例地址，order 的 gRPC 客户端从中选择一个，直接调用它的 `SayHello` 方法。
3. **事件通过 MQ 异步消费。** gRPC 调用成功后，order 向 RabbitMQ 发布 `hello.greeted.v1`，收到 broker 确认后返回 HTTP 响应。在线的 user 实例竞争消费该事件，处理消息的实例可以和处理 RPC 的实例不同。

排查这条链路时，可以用 HTTP 响应中的 `trace_id` 查找处理同一次请求的 order、user 和消息消费者日志。入口收到有效的上游链路上下文时沿用原 ID，否则生成新 ID。关闭 OTLP 上报后仍可用它查询本地日志。

### 按需选择组件

| 用途 | 仓库 | 何时使用 |
| --- | --- | --- |
| 创建与扩展服务 | [cli](https://github.com/goairix/cli) · [app](https://github.com/goairix/app) | 用 CLI 按 app 的布局生成项目，选择 HTTP、gRPC、WebSocket、数据库等组件。CLI 创建的项目可按锁定的模板追加组件或 DDD 业务模块。 |
| 对外提供入口 | [gateway](https://github.com/goairix/gateway) | 按路径将 HTTP、WebSocket 和 SSE 请求转发到上游服务，统一处理鉴权、限流和负载均衡。 |
| 发布与发现实例 | [registry](https://github.com/goairix/registry) | 服务就绪后注册，调用方订阅实例变化。当前使用 etcd 后端，gRPC 客户端通过 resolver 获取可用地址。 |
| 服务间同步调用 | [rpc](https://github.com/goairix/rpc) | 用 gRPC 调用其他服务，按需配置客户端负载均衡、重试和熔断。服务可在自己的 `api` Go 模块里独立发布 Protobuf 契约。 |
| 异步消息 | [mq](https://github.com/goairix/mq) | 通过统一接口发布和消费消息，按需引入 RabbitMQ、Redis Streams 或 Kafka 适配器。 |
| 配置加载与热更新 | [config](https://github.com/goairix/config) | 单个服务可以只读本地 YAML。需要集中管理时，引入 `source/etcd` 加载远程配置并监听变更。 |
| 日志、指标与追踪 | [observability](https://github.com/goairix/observability) | 用 OpenTelemetry 采集信号，按需通过 OTLP 导出。现有 Zap 日志可以同时写入本地和上报。 |

### 运行第一个服务

准备好 Go 1.26.11 和 Git，创建一个仅启用 HTTP 的服务。项目自带一个 `hello` 业务模块，启动只需本地配置，无需准备 etcd、网关或数据库。

```sh
go install github.com/goairix/cli/cmd/goairix@latest
goairix new greeter --go-module example.com/team/greeter --components http
cd greeter
go run .
```

服务启动后，在另一个终端调用 Hello 接口。

```sh
curl -i 'http://localhost:8080/v1/hello?name=Goairix'
```

响应中的 `data.greeting` 为 `Hello, Goairix!`，响应头 `X-Trace-Id` 与响应体的 `trace_id` 相同。

## AI 项目

| 仓库 | 用途 |
| --- | --- |
| [airix-agent](https://github.com/goairix/airix-agent) | 基于 Go 和 Eino 开发 Agent 应用，管理 Agent、知识库和工具调用，接入 MCP 服务。 |
| [llm-proxy](https://github.com/goairix/llm-proxy) | 为 OpenAI、Anthropic 等模型 API 提供统一代理入口，支持限流、请求日志和 SSE 流式响应。 |
| [sandbox](https://github.com/goairix/sandbox) | 在隔离环境中运行 AI 生成的多语言代码，支持 Docker 和 Kubernetes 运行时。 |

## 🤝 参与贡献 · Contributing

使用中遇到问题，欢迎到对应仓库提交 Issue，并附上组件版本、最小复现步骤和预期结果。代码和文档改进可直接向该仓库发起 Pull Request。

---

<div align="center">

**Think in AI, ship in Go.**

</div>
