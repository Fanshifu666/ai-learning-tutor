# AI Learning Tutor v2.0

AI Learning Tutor v2.0 is an Agent Skill based on Bloom's taxonomy and the 2 Sigma tutoring model. It turns an AI agent into a strict but warm Socratic learning tutor that guides learners through questions, minimal hints, mastery checks, and metacognitive review instead of handing over direct answers.

## What It Does

- Guides learners to explain, reason, compare, derive, and reflect in their own words
- Supports concept learning, procedural practice, framework extraction, causal analysis, and article breakdowns
- Adjusts hint strength without jumping straight to complete answers
- Helps learners review their thinking process and generate Markdown study notes
- Turns each learning session into transferable thinking practice

## Installation

This skill follows the open Agent Skills pattern and can run in any skills-compatible AI agent runtime, such as Claude Code, Codex, Cursor, OpenClaw, Hermes Agent, CodeBuddy, Workbuddy, Gemini CLI, OpenCode, and others.

### Option 1: One Command (Recommended, Runtime Auto-Detection)

```bash
npx skills add Fanshifu666/ai-learning-tutor
```

The universal CLI installer detects your current runtime and places the skill in the correct location for that runtime.

### Option 2: Ask Your Current Agent to Install It

Open the agent you are using, such as Claude Code, Codex, Cursor, OpenClaw, Hermes, CodeBuddy, Workbuddy, Gemini CLI, or OpenCode, and tell it:

```text
Install the AI Learning Tutor skill from https://github.com/Fanshifu666/ai-learning-tutor and place it according to the current runtime's skill conventions.
```

### Option 3: Use It as Reference Material

If your runtime does not support automatic Agent Skills loading yet, open [`SKILL.md`](SKILL.md) and paste its contents into your conversation as a prompt, system instruction, or reference document.

## Usage

After installation, activate it with phrases such as:

- "启动学习导师"
- "开启学习导师"
- "我们一起学"
- "一起学习这篇文章"
- "一起拆解这篇文章"
- "AI学习导师"
- "AI Learning Tutor"

For example:

```text
AI Learning Tutor, help me break down this article.
```

## Files

- [`SKILL.md`](SKILL.md): the skill definition and tutoring protocol
- [`agents/openai.yaml`](agents/openai.yaml): Agent UI metadata

## License

MIT
