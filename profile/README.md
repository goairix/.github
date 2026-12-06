<div align="center">

# GoAIRix

### Go × AI — Think in AI, ship in Go.

**用 Go 构建可靠、工程化、可落地的 AI 基础设施与应用平台。**

*Building reliable, production-ready AI infrastructure and platforms with Go.*

[探索项目](https://github.com/orgs/goairix/repositories) · [参与贡献](#-参与贡献--contributing)

</div>

---

## Go 微服务

从一个 HTTP 单体起步。需要拆分时，每个服务沿用 [app](https://github.com/goairix/app) 的 DDD 布局，独立部署，通过 gRPC 调用和消息事件协作。

![Hello 调用链。gateway 转发 HTTP 到 order，order 发现并通过 gRPC 直连 user，随后向 RabbitMQ 发布事件，由 user 异步消费。](./assets/hello-flow.svg)

在 [example-order](https://github.com/goairix/example-order) 和 [example-user](https://github.com/goairix/example-user) 的 Hello 示例中，实线是业务流量，虚线是实例发现。用 HTTP 响应里的 `trace_id` 可以查到对应的 RPC 和消费日志，关闭 OTLP 上报后也一样。

### 组件导航

| 用途 | 仓库 |
| --- | --- |
| 开发 | [app](https://github.com/goairix/app) DDD 服务骨架　·　 [cli](https://github.com/goairix/cli) 项目、组件与模块生成 |
| 入口 | [gateway](https://github.com/goairix/gateway) HTTP / WebSocket / SSE 入口　·　 [registry](https://github.com/goairix/registry) etcd 注册与发现 |
| 通信 | [rpc](https://github.com/goairix/rpc) gRPC 通信与负载均衡　·　 [mq](https://github.com/goairix/mq) 消息发布与消费 |
| 运行 | [config](https://github.com/goairix/config) 本地 YAML 与 etcd 配置　·　 [observability](https://github.com/goairix/observability) 日志、指标与追踪 |

### 创建一个 HTTP 服务

准备 Go 1.26.11 和 Git，运行下面的命令即可在本机启动 Hello 服务。

```sh
go install github.com/goairix/cli/cmd/goairix@latest
goairix new greeter \
  --go-module example.com/team/greeter \
  --components http
cd greeter && go run .
```

在另一个终端运行 `curl 'http://localhost:8080/v1/hello?name=Goairix'`，即可收到 `Hello, Goairix!`。

## AI 项目

- [**airix-agent**](https://github.com/goairix/airix-agent) · 用 Go 和 Eino 构建 Agent，连接知识库、工具与 MCP 服务。
- [**llm-proxy**](https://github.com/goairix/llm-proxy) · 代理 OpenAI、Anthropic 模型 API，支持限流与 SSE 流式响应。
- [**sandbox**](https://github.com/goairix/sandbox) · 在 Docker 或 Kubernetes 隔离环境中运行 AI 生成的代码。

## 🤝 参与贡献 · Contributing

欢迎在对应仓库提交 Issue 或 Pull Request。报告问题时，请附上组件版本和最小复现步骤。

---

<div align="center">

**Think in AI, ship in Go.**

</div>
