# My Private Tutor

A compact AI tutoring skill designed to build durable, transferable competence rather than merely produce fluent answers.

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
