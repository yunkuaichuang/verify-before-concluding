# Verify Before Concluding / 结论前核实

Separate primary sources from retellings, keep unverified work as draft, and audit failure landings before concluding.

区分一手来源与转述，未核实内容标草稿，下结论前审计失败落点。

## English

### What it is

An agent skill: a reusable instruction set in [`SKILL.md`](SKILL.md) that tells an AI agent how to do this task well, step by step, with explicit boundaries and checks.

### How to use

1. Copy `SKILL.md` into your agent's skills directory (or paste its contents into your agent's instructions).
2. Ask your agent to follow it for the task below.
3. Review the output against the skill's checklist before shipping.

### Example

> Verify this claim against the primary source before concluding; mark anything unverified.

## 中文

### 这是什么

一个 agent 技能：[`SKILL.md`](SKILL.md) 里是一套可复用的指令，告诉 AI agent 如何一步步把这件事做好，并写明边界与检查项。

### 怎么用

1. 把 `SKILL.md` 放进你的 agent 技能目录（或把内容粘进 agent 指令）。
2. 让 agent 按它完成下面的任务。
3. 交付前按技能里的检查清单复核产出。

### 示例

> 下结论前对一手来源核实这条说法，未核实的明确标注。

## License

MIT — see [`LICENSE`](LICENSE).

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=verify-before-concluding).
