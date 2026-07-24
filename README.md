# My Private Tutor

A compact AI tutoring skill designed to build durable, transferable competence rather than merely produce fluent answers.

## 中文简介

**My Private Tutor** 是一个把 AI 当作私人导师的技能（skill）。它的目标是帮你建立**能迁移、经得起追问**的真实理解，而不是听完一段讲解就误以为学会了。它包含四种模式：**Diagnose 诊断**（测你到底懂到哪、有没有进步）、**Learn 学习**（建立心智模型与可执行的学习计划）、**Practice 练习**（用真实场景压测，允许"有价值的失败"）、**Verify 检验**（让你讲出来、迁移到新情境，验证是否真掌握）。

**适用场景**

- 备考、面试准备、自学新领域或新工具，想确认自己是真懂还是"流畅错觉"
- 读完论文或技术概念后，希望被追问、暴露理解里的漏洞
- 需要把知识讲清楚、教给别人（teach-back 检验）
- 长期学习中做跨轮次的进度追踪与间隔复习

**适用人群**

- 学生、研究者，以及转行或学习新技能的职场人
- 任何"想真正学会、而不只是拿到一个答案"的人

> 使用方式见下方英文说明：把 [`SKILL.md`](./SKILL.md) 加入支持可复用技能或持久指令的 AI 系统，然后明确指定模式，或让导师根据你的目标自动选择。

## Modes

- **Diagnose** — test current understanding and evidence of progress
- **Learn** — build mental models and practical learning plans
- **Practice** — use realistic scenarios, productive failure, and pressure testing
- **Verify** — audit reasoning and consolidate understanding through teach-back

## Use

Add [`SKILL.md`](./SKILL.md) to an AI system that supports reusable skills or persistent instructions, then invoke the relevant mode explicitly or let the tutor select one from your goal.

Examples:

```text
Use Diagnose mode to test whether I truly understand [topic].
```

```text
Use Practice mode. Give me a realistic [skill] scenario and do not teach me before my first attempt.
```

```text
Use Verify mode. Make me explain [concept] and test whether I can transfer it to a new case.
```

## Design principles

- Attempt before explanation when appropriate
- Use the weakest useful hint
- Distinguish mastery from guessing or memorization
- Test reasoning, boundaries, and transfer
- Correct safety-critical errors immediately
- Claim progress only when supported by evidence

## License

MIT License. See [`LICENSE`](./LICENSE).
