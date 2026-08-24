# GoAIRix 组织 Profile README 设计说明

## 目标

将 GitHub 默认占位内容改写为简洁、专业的组织介绍，让访问者快速理解 GoAIRix 的定位、技术方向与核心项目，并能找到参与贡献的入口。

## 受众与语言

- 主要受众：关注 Go 与 AI 工程化的开发者、使用者和潜在贡献者。
- 中文为主要信息载体，英文用于品牌口号、标题补充及必要的国际化表达。
- 英文不逐段机械翻译，避免内容重复。

## 核心定位

GoAIRix 专注于用 Go 构建可靠、工程化、可落地的 AI 基础设施与应用平台。

英文辅助表达：

> Building reliable, production-ready AI infrastructure and platforms with Go.

品牌口号：

> Think in AI, ship in Go.

## 内容范围

README 只突出以下三个 AI 核心项目：

1. `airix-agent`：基于 Go 与 Eino 的 AI 应用开发中台，覆盖 Agent 生命周期、知识库、工具调用、MCP、Skill 与第三方服务集成。
2. `llm-proxy`：面向 OpenAI、Anthropic 等 LLM API 的 Go 反向代理，提供限流、请求日志、SSE 流式传输和 Web 管理界面。
3. `sandbox`：支持 Docker 与 Kubernetes 运行时的多语言安全代码执行服务。

通用 Go 组件不在组织首页重点展示范围内。

## 信息结构

1. 顶部品牌区：组织名、英文口号和一句中文定位。
2. 关于我们：说明组织关注的问题与工程理念。
3. 技术方向：Agent 平台、LLM 基础设施、安全执行环境。
4. 核心项目：使用紧凑的 Markdown 表格展示项目定位、主要能力和仓库链接。
5. 参与贡献：引导访问者通过 Issue、Discussion 或 Pull Request 参与；仅链接到确实存在的入口。
6. 页尾：重复品牌口号，形成明确记忆点。

## 文案与视觉风格

- 语气专业、克制、偏工程实践，不使用缺乏依据的宣传性措辞。
- 使用少量 Emoji 区分章节，避免复杂 HTML、大量徽章、动态统计卡片与外部装饰图片。
- 内容保持紧凑，兼顾桌面端和移动端阅读。
- 项目能力以当前 GitHub 公开资料为依据，不添加未经确认的路线图或社区渠道。

## 验收标准

- `profile/README.md` 不再包含 GitHub 默认模板或注释。
- 首屏能够识别组织名、Go × AI 定位和品牌口号。
- 中文为主、英文为辅，且不存在大段重复翻译。
- 仅重点展示 `airix-agent`、`llm-proxy` 和 `sandbox`。
- 三个项目链接及组织链接可访问，项目描述与公开资料一致。
- Markdown 标题层级、列表和表格结构有效，无占位符或未完成内容。
