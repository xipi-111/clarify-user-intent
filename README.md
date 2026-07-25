# Clarify User Intent

A Codex skill that turns vague, high-level goals into clear, self-contained requirements that another AI can execute and verify.

The skill uses focused rounds of clarification to identify the intended outcome, audience, deliverables, scope, constraints, priorities, and acceptance criteria. It then produces an approved Markdown requirements brief with an explicit AI execution contract.

## What it does

- Separates confirmed facts, assumptions, open questions, and conflicts.
- Asks only one to three high-impact questions per round.
- Turns subjective terms such as “premium,” “modern,” or “complete” into observable requirements.
- Distinguishes critical decisions from safe, reversible defaults.
- Generates an AI-executable requirements file before implementation begins.
- Preserves user approval boundaries and testable completion criteria.

## Install

```bash
git clone https://github.com/xipi-111/clarify-user-intent.git clarify-user-intent-repo
cp -R clarify-user-intent-repo/clarify-user-intent ~/.codex/skills/
```

The skill becomes available to Codex on the next turn.

## Use

Invoke it explicitly:

```text
Use $clarify-user-intent to turn this idea into an AI-executable requirements brief:
Build me a premium eyewear store.
```

It can also be invoked automatically when a request is too ambiguous to execute reliably.

## Repository structure

```text
clarify-user-intent/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## License

MIT
