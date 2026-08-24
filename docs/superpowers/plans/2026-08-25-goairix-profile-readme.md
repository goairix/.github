# GoAIRix Profile README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 GitHub 默认组织 Profile 改写为中文为主、英文为辅的 GoAIRix 技术品牌介绍，并重点展示三个 AI 核心项目。

**Architecture:** 仅修改 `profile/README.md`，按品牌区、组织简介、技术方向、核心项目和参与贡献五部分组织信息。采用原生 Markdown 与少量内联 HTML，不依赖外部图片或动态卡片。

**Tech Stack:** GitHub Flavored Markdown、HTML `div` 对齐标签、Shell 链接验证

---

### Task 1: 重写组织 Profile README

**Files:**
- Modify: `profile/README.md`

- [ ] **Step 1: 写入确认后的组织介绍**

将 `profile/README.md` 完整替换为：

```markdown
<div align="center">

# GoAIRix

### Go × AI — Think in AI, ship in Go.

**用 Go 构建可靠、工程化、可落地的 AI 基础设施与应用平台。**

*Building reliable, production-ready AI infrastructure and platforms with Go.*

[探索项目](https://github.com/orgs/goairix/repositories) · [参与贡献](#-参与贡献--contributing)

</div>

---

## 👋 关于 GoAIRix · About

GoAIRix 聚焦 **Go 与 AI 的工程化交汇**，致力于打造清晰、可靠且便于集成的 AI 基础设施与应用平台。我们关注从 Agent 编排、模型接入到安全代码执行的完整工程链路，让 AI 能力更自然地融入实际业务系统。

我们的项目坚持实用、可维护和面向生产环境的设计取向，充分发挥 Go 在并发处理、服务部署与云原生生态中的优势。

## 🧭 技术方向 · Focus Areas

- **Agent 平台 · Agent Platforms** — Agent 生命周期管理、知识库、工具调用、MCP、Skill 与多 Agent 协作。
- **LLM 基础设施 · LLM Infrastructure** — 统一模型接入、流式传输、访问控制、可观测性与运维管理。
- **安全执行环境 · Secure Execution** — 面向 AI 应用的多语言代码沙箱，以及 Docker、Kubernetes 运行时支持。

## 🚀 核心项目 · Featured Projects

| 项目 | 定位 | 核心能力 |
| --- | --- | --- |
| [**airix-agent**](https://github.com/goairix/airix-agent) | 基于 Go 与 Eino 的 AI 应用开发中台 | Agent 生命周期、知识库、工具调用、MCP、Skill 与第三方服务集成 |
| [**llm-proxy**](https://github.com/goairix/llm-proxy) | 面向 LLM API 的 Go 反向代理 | OpenAI / Anthropic 接入、限流、请求日志、SSE 流式传输与 Web 管理界面 |
| [**sandbox**](https://github.com/goairix/sandbox) | 多语言安全代码执行服务 | Docker 与 Kubernetes 双运行时后端，适用于 AI 生成代码的隔离执行 |

## 🤝 参与贡献 · Contributing

欢迎关注、试用并参与 GoAIRix。你可以从感兴趣的项目开始：

1. 阅读项目 README，了解能力边界与使用方式；
2. 通过 Issue 反馈问题或提出建议；
3. Fork 仓库并提交 Pull Request，与我们一起改进项目。

所有公开项目：[github.com/goairix](https://github.com/goairix)

---

<div align="center">

**Think in AI, ship in Go.**

</div>
```

- [ ] **Step 2: 检查内容范围与格式**

运行：

```bash
rg -n 'Hi there|TODO|TBD|airix-agent|llm-proxy|sandbox|Think in AI' profile/README.md
git diff --check
```

预期结果：不出现 `Hi there`、`TODO` 或 `TBD`；三个核心项目和品牌口号均出现；`git diff --check` 退出码为 0。

- [ ] **Step 3: 验证外部链接**

运行：

```bash
for url in \
  https://github.com/goairix \
  https://github.com/orgs/goairix/repositories \
  https://github.com/goairix/airix-agent \
  https://github.com/goairix/llm-proxy \
  https://github.com/goairix/sandbox; do
  http_code="$(curl -L -sS -o /dev/null -w '%{http_code}' "$url")"
  printf '%s %s\n' "$http_code" "$url"
  test "$http_code" = "200"
done
```

预期结果：五个 URL 均返回 HTTP `200`，命令退出码为 0。

- [ ] **Step 4: 查看最终差异**

运行：

```bash
git diff -- profile/README.md
```

预期结果：只删除 GitHub 默认模板，并加入设计说明中确认的品牌区、组织简介、技术方向、三个核心项目和参与贡献内容。

- [ ] **Step 5: 提交 README 改动**

运行：

```bash
git add profile/README.md docs/superpowers/plans/2026-08-25-goairix-profile-readme.md
git commit -m "docs: rewrite organization profile"
```

预期结果：Git 创建一个只包含 README 和实现计划的提交。
