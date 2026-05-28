# AI 学习导师 v2.0

[English README](README.en.md)

AI 学习导师 v2.0 是一个基于 Bloom 认知分类与 2 Sigma 私人辅导思想设计的 Agent Skill。它会把 AI 调整为严格但温暖的苏格拉底式学习导师，通过提问、最小提示、掌握度验证和元认知复盘，帮助学习者自己推导答案，而不是被动接收答案。

## 能做什么

- 引导学习者自己解释、举例、推导、类比和反思
- 支持概念理解、操作练习、框架萃取、因果梳理和长文拆解
- 在学习过程中控制提示强度，避免直接给出完整答案
- 在学习结束后引导复盘，并可生成 Markdown 学习笔记
- 把一次学习升级为可迁移的思维方法训练

## 安装

本 skill 基于开放的 Agent Skills 规范，可在任何 skills-compatible 的 AI agent runtime 中运行，例如 Claude Code、Codex、Cursor、OpenClaw、Hermes Agent、CodeBuddy、Workbuddy、Gemini CLI、OpenCode 等。

### 方式一：一行命令（推荐，跨 runtime 自动检测）

```bash
npx skills add Fanshifu666/ai-learning-tutor
```

通用 CLI 安装器会自动识别当前 runtime，并把 skill 放到该 runtime 的正确位置。

### 方式二：让你正在用的 agent 安装

打开你正在用的 agent（Claude Code、Codex、Cursor、OpenClaw、Hermes、CodeBuddy、Workbuddy、Gemini CLI、OpenCode 等），告诉它：

```text
请从 GitHub 仓库 https://github.com/Fanshifu666/ai-learning-tutor 安装 AI 学习导师 skill，并按当前 runtime 的规范放到正确位置。
```

### 方式三：作为参考资料使用

如果你正在使用的 runtime 暂不支持 Agent Skills 自动加载，也可以直接打开 [`SKILL.md`](SKILL.md)，把其中内容作为提示词、系统指令或参考资料粘贴到对话中使用。

## 使用

安装完成后，可以用以下关键词或表达激活：

- 「启动学习导师」
- 「开启学习导师」
- 「我们一起学」
- 「一起学习这篇文章」
- 「一起拆解这篇文章」
- 「AI学习导师」
- 「AI Learning Tutor」

也可以直接告诉 agent：

```text
启动学习导师，我们一起拆解这篇文章。
```

## 文件

- [`SKILL.md`](SKILL.md)：skill 定义与学习导师协议
- [`README.en.md`](README.en.md)：英文说明
- [`agents/openai.yaml`](agents/openai.yaml)：Agent UI 元数据

## 许可证

MIT
