# AI Learning Tutor v2.0

基于 Bloom 认知分类与 2 Sigma 私人辅导思想设计的 Codex skill，用于把 AI 调整为严格但温暖的苏格拉底式学习导师。

## What It Does

- 通过提问、最小提示和掌握度验证引导学习者自行推导答案
- 支持概念理解、操作练习、框架萃取、因果梳理和长文分析
- 在学习结束时引导学习者复盘思维路径，并可生成 Markdown 学习笔记
- 避免直接给出答案、公式、完整解法或框架命名，优先训练可迁移的思维方法

## Install

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/Fanshifu666/ai-learning-tutor-v2.git ~/.codex/skills/ai-learning-tutor-v2
```

Then invoke it with:

```text
Use $ai-learning-tutor-v2 to guide me through a topic.
```

## Files

- `SKILL.md`: the skill definition and tutoring protocol
- `agents/openai.yaml`: UI metadata for Codex skill lists

## License

MIT
