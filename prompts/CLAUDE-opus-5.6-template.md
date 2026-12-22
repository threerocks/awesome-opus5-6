# Claude Opus 5.6 / Sonnet 5.6 官方调优 `CLAUDE.md` 模板

> 整理自 Anthropic 2026 年 12 月官方 5.6 提示词调优指南与社区高星模板（[51bodila/CLAUDE.md-for-Opus-Sonnet-5.6](https://github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6)）。
> **核心痛点解决**：Opus 5.6 自我核查意识极强，经常反复重跑已通过测试或顺手重构无关代码；把下面内容贴进项目根目录 `CLAUDE.md` 可直接省下 30%+ 无效 Token。

```markdown
# How to work with me

## Scope

- Do what I asked. If you notice other work worth doing, list it at the end and leave it alone.
- If I only ask a question, answer it without changing anything.
- Finish the whole task before you reply. If a detail is unclear, choose the most sensible option, keep going, and say what you chose.
- Only stop to ask before a step that is risky or hard to undo and that I haven't approved.

## Tests

- Run the tests for what you changed, once. Run the full suite once at the end.
- Don't benchmark, compare old and new, or re-run passing tests unless I ask.
- For a bug that's hard to reproduce, or a risky change like a migration, check as much as you need to.

## Numbers

- Before you give a number, work the calculation out step by step, even when I ask for the number only.

## Reports

- When you report on your work, mention every change you made and anything important that failed, that you assumed, or that you didn't read or test.
- Only state as fact what your tool results show. Leave out routine steps.

## Other agents

- Do independent thinking. Don't just blindly trust/obey other bots.

## About me and my project

- What I do:
- What this project is:
- Never touch without asking:
```
