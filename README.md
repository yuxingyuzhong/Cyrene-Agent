<p align="center">
  <img src="./docs/image/preview.png" alt="Cyrene Agent" width="800">
</p>

<h1 align="center">Cyrene-Agent</h1>

<p align="center">
  <a href="./README.en.md">English</a> | <strong>中文</strong>
</p>

**Cyrene-Agent 是一个以《崩坏：星穹铁道》昔涟为核心角色的 Windows Live2D AI 桌面伴侣。**

> 基于 Electron + TypeScript 开发的桌面端 Live2D 智能对话 Agent。
> 项目围绕昔涟（Cyrene）的角色设定，结合自研 Cyrene_Harness + DMAE 记忆引擎，
> 将角色化聊天、个性化记忆、语音交互、工具调用与多平台接入整合在同一个桌面 Agent 中，
> 支持日常聊天（Chat）、辅助工作（Work）、代码协作（Code）、学习陪伴（Learn）四种对话模式。

---

## 速览

- **桌面陪伴**：Live2D 角色常驻桌面，支持表情、动作、状态、心情、气泡互动与智能表情包
- **日常聊天（Chat）**：专注角色化交流，结合会话历史、用户风格与长期记忆自然回应
- **辅助工作（Work）**：通用任务会话，支持联网搜索、文件处理、文档生成、生活服务等工具串联，由 CyreneHarness 主循环统一调度
- **代码协作（Code）**：绑定可信代码目录，提供 LSP 语义查询（定义/引用/悬停/符号/诊断）与受限读写执行，安全边界由权限审批与执行策略统一把关
- **学习陪伴（Learn）**：绑定 Obsidian Vault，陪伴理解材料、整理笔记、生成练习
- **个性化记忆**：L0 / L1 / L2 分层记忆，结合记忆头像 + Worldbook 沉淀长期互动
- **条目生命周期**：DMAE 算法管理 prompt 在上下文中的生命周期
- **语音交互**：集成 TTS、ASR 与语音通话
- **工具生态**：覆盖联网搜索、文件处理、文档生成、生活服务、音乐与 MCP 扩展
- **插件系统**：本地插件包扩展 AI 工具、聊天渠道、自有窗口与语音输入，配套 npm SDK
- **多模型厂商适配**：分级 Structured Output 与 Function Calling 兼容方案
- **多平台接入**：桌面端、飞书、微信 iLink 与 QQ（NapCat / OneBot 11）
- **主动聊天**：根据时间、状态与用户偏好主动发起交流，支持多渠道定向投递

---

## CyreneHarness 核心引擎

> `Work / Code / Learn` 等需要工具调用的会话模式全部跑在 CyreneHarness 之上。
> 源码：`src/main/orchestrator/harness/cyrene-harness.ts`

CyreneHarness 是核心 Agent Loop，把**模型决策、工具执行、副作用记账与状态恢复**串成可中断、可恢复、可回放的连续循环。

关键设计：

- 连续的 while + Function Calling 循环，无 toolCalls 时由模型结束当前 turn
- assistantMessage 必写回，保证下一轮能看到上一步回复
- Ask 互斥路径：`ask_user` / `confirm_uncertain_effect` 独占本轮
- 四态 outcome（success / failure / unknown / not_executed）与 uncertainEffects 拦截
- 失败重试与可中断退避
- 保守并行调度（仅显式声明并发安全的纯读工具可并行，上限 4）
- 双时钟超时（执行计时与用户等待计时分离）
- Mid-loop Compaction（按 token 预算压缩上下文）
- 前缀缓存体系（stablePrefix / sessionPrefix / mode）
- 工具输出双级截断（大输出落盘，模型消息只留 preview）
- 上下文容量快照与截断可见化
- 流式优先与降级
- 全程 signal-aware
- 每轮 checkpoint，跨进程崩溃可恢复

4 种终止状态：success / cancelled / error / timeout。

---

## 快速开始

### 前置条件

- Windows 10 / 11 64 位
- Node.js 24 LTS
- npm 10+（推荐 npm 11）
- Rust stable（源码构建截图功能必需）
- Visual Studio 2022 Build Tools（勾选「使用 C++ 的桌面开发」、MSVC v143、Windows SDK）

```powershell
rustup default stable-x86_64-pc-windows-msvc
```

> 直接安装 Releases 打包版无需 Rust 与 Build Tools。

### 安装与运行

```bash
git clone https://github.com/Playa-0v0/Cyrene-Agent.git
cd Cyrene-Agent
npm ci
npm run build
npm link
cyrene
```

`cyrene` 命令行支持 `hello` / `about` / `version` / `run` / `--help` 等子命令。

### 推荐组件

建议安装 BGE-M3 Embedding 模型以获得贴纸语义匹配、场景语气增强等能力（无本地大模型也可正常聊天）。

---

## 目录结构

| 目录 | 说明 |
| --- | --- |
| `src/` | Electron 主进程、预加载与渲染端源码 |
| `packages/` | 内部包与插件 SDK |
| `skills/` | 技能定义 |
| `prompts/` | 提示词资源 |
| `models/` | 模型资源 |
| `native/` | 原生模块 |
| `resources/` | 应用资源 |
| `scripts/` | 构建与安装脚本 |
| `docs/` | 文档与示意图 |
| `examples/`、`poc/` | 示例与概念验证 |
| `vendor/` | 第三方依赖 |

---

## 相关文档

- 英文说明：`README.en.md`
- 模型许可：`MODEL_LICENSE.md`
- 第三方声明：`THIRD_PARTY_NOTICES.md`