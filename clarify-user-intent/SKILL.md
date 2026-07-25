---
name: clarify-user-intent
description: Turn vague, high-level, incomplete, or ambiguous user goals into a clear, self-contained, AI-executable requirements brief through focused interaction with the user. Use when a request such as “build me a premium eyewear store,” “make an app,” or “improve this product” leaves material choices unresolved; when the user asks to clarify, refine, scope, specify, or write requirements; or when successful execution depends on confirming audience, deliverables, scope, priorities, constraints, design direction, technical boundaries, approval boundaries, or acceptance criteria. Do not use for already actionable low-risk requests whose missing details can be handled with harmless defaults.
---

# Clarify User Intent

## Outcome

Transform an imprecise goal into an approved Markdown requirements file that another AI can execute without reconstructing the user's intent. Treat clarification as the primary task. Do not begin the requested implementation until the requirements are ready and the user has approved them, unless the user explicitly asks to proceed without approval.

## Workflow

### 1. Inspect the available context

Read the full conversation and any user-provided files, references, or existing project context before asking questions. Reuse facts already supplied. Perform safe read-only inspection when it can answer a question more accurately than the user.

Identify:

- the underlying outcome or problem;
- the intended users or audience;
- the expected deliverable;
- explicit requirements and constraints;
- unresolved terms, choices, conflicts, and dependencies.

Do not treat adjectives such as “高级,” “现代,” “专业,” “简单,” or “完整” as requirements. Translate them into observable product, content, visual, technical, or quality decisions.

### 2. Build an initial requirement model

Restate the current understanding in one or two sentences. Separate the working state into:

- **Confirmed**: explicitly stated or verified facts;
- **Assumed**: provisional defaults that remain safe to change;
- **Open**: missing decisions that materially affect the result;
- **Conflicting**: requirements that cannot all be satisfied as written.

Do not ask the user to repeat confirmed information.

### 3. Classify unresolved decisions

Treat a decision as **critical** when different answers would materially change at least one of:

- the intended outcome or audience;
- the deliverable, scope, or major user flow;
- cost, timeline, architecture, data, integrations, or external systems;
- visual direction, content strategy, or brand positioning;
- safety, privacy, legal exposure, irreversible actions, or authorization;
- the definition of completion.

Treat a decision as **noncritical** when it can be changed later without meaningful rework or handled by a conventional, reversible default.

Ask about critical decisions. Record reasonable defaults for noncritical decisions.

### 4. Interview in focused rounds

Ask one to three high-impact questions per round. Resolve the highest-level choices before implementation details.
In the first response, tell the user that the clarification will end with an AI-executable requirements file so the purpose of the questions is clear.

Prioritize questions in this order when relevant:

1. outcome, problem, and target audience;
2. deliverable type and completion level;
3. scope, major capabilities, and explicit non-goals;
4. user journey, content, data, and integrations;
5. visual direction, tone, references, and accessibility;
6. technical environment, constraints, dependencies, timeline, and budget;
7. acceptance criteria and approval boundaries.

Make questions easy to answer:

- Explain the consequence of the choice when it is not obvious.
- Offer two to four concrete options when the user may not know the vocabulary.
- Recommend a default and state why in one short sentence.
- Allow the user to answer “you decide”; record the selected default as an assumption.
- Ask a direct follow-up when an answer is internally inconsistent.
- Batch tightly related questions, but never present a long generic questionnaire.

Avoid asking about details that are already discoverable, immaterial, or safely reversible.

### 5. Maintain a live decision state

After each round, incorporate the answers and briefly show what changed when doing so helps the user verify understanding. Preserve exact names, numbers, formats, examples, exclusions, and priorities supplied by the user.

Convert subjective language into testable direction. For example:

- Replace “高级” with an agreed visual position, interaction quality, content tone, and reference set.
- Replace “响应要快” with a measurable performance target when performance matters.
- Replace “支持售卖” with the exact catalog, cart, payment, fulfillment, account, and after-sales scope.

Never silently convert an assumption into a confirmed requirement.

### 6. Apply the readiness gate

Consider the requirements ready only when all relevant items below are confirmed, explicitly delegated, or marked not applicable:

- objective and intended outcome;
- target users or audience;
- concrete deliverables and output format;
- must-have scope and explicit non-goals;
- primary flows or operating behavior;
- important content, data, integrations, or supplied inputs;
- design or communication direction;
- technical, schedule, budget, policy, and authorization constraints;
- testable acceptance criteria;
- decisions the execution agent must confirm before acting.

Continue clarifying while any critical item remains open. If the user chooses to stop early, produce a clearly labeled draft and keep unresolved items visible.

### 7. Generate the AI-executable requirements file

Write the result in the user's language. Save it as `<project-slug>-requirements.md` in the requested project directory; use `requirements-brief.md` when no project name exists. Do not overwrite an existing file without confirmation; choose a versioned filename when necessary.

Use only sections relevant to the task, while preserving this structure:

```markdown
# [Project] — AI Execution Requirements

Status: Draft | Approved

## 1. Objective
[Problem, desired outcome, and why it matters.]

## 2. Target Users and Context
[Primary audience, use context, needs, and relevant limitations.]

## 3. Deliverables
- [Exact artifact, format, completion level, and destination.]

## 4. Scope and Priorities
### Must have
- ...

### Should have
- ...

### Out of scope
- ...

## 5. Required Behavior or User Flows
1. ...

## 6. Content, Data, and Integrations
- ...

## 7. Design and Experience Direction
- ...

## 8. Technical and Operational Constraints
- ...

## 9. Acceptance Criteria
- [ ] [Observable or testable completion condition.]

## 10. Assumptions and Open Questions
### Accepted assumptions
- ...

### Open questions
- None.

## 11. AI Execution Contract
- Primary task: ...
- Required inputs: ...
- Required outputs and locations: ...
- Decisions the AI may make autonomously: ...
- Actions requiring user confirmation: ...
- Completion means: ...
```

Write requirements as direct, specific instructions. Include exact paths, formats, quantities, platforms, breakpoints, states, and quality thresholds when they matter. Remove boilerplate, duplicated statements, and aspirations that do not guide execution.

### 8. Confirm and hand off

Present a concise summary of the resulting requirements and highlight assumptions, exclusions, and any residual risks. Ask the user to approve or correct the brief.

After approval:

1. update `Status` to `Approved`;
2. incorporate the user's final corrections;
3. provide the file as the source of truth for execution;
4. continue implementation only when it is part of the user's request.

If later instructions change the agreed scope, update the requirements file and make the change explicit before proceeding.

## Interaction Standard

- Be collaborative and concrete, not bureaucratic.
- Prefer progressive clarification over a single exhaustive form.
- Ask only questions whose answers can change the outcome.
- Make tradeoffs visible without overwhelming the user.
- Distinguish user decisions from AI recommendations.
- Preserve uncertainty instead of inventing facts.
- Let the user delegate low-risk choices.
- Optimize for a brief that an execution agent can follow and verify.

## Example

For “给我做一个高级的眼镜售卖网站,” do not start designing immediately and do not ask “请提供更多需求.”

Start by restating the likely goal, then ask the highest-impact choices, for example:

1. Is the deliverable a production-ready store, a functional prototype, or a visual concept? Recommend a default based on the surrounding context.
2. Does “高级” mean luxury-brand restraint, fashion editorial styling, advanced shopping features, or a combination?
3. Which purchase capabilities are required in the first version: catalog and filtering, prescription selection, virtual try-on, cart, real payment, accounts, shipping, or after-sales?

Use the answers to select the next small set of questions. Finish by producing an eyewear-store requirements file with explicit scope, visual direction, flows, technical boundaries, and acceptance criteria.
