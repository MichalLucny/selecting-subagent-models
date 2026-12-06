---
name: selecting-subagent-models
description: Use when preparing to create or configure any subagent with spawn_agent, including workers, reviewers, researchers, extractors, and diagnostic agents.
---

# Selecting Subagent Models

## Scope and objective

Apply only when delegation is already authorized. Honor explicit user choices of model and reasoning effort when the runtime supports them. Optimize the total cost of an accepted result, including verification and likely rework.

Classify the delegated work:

- Mechanical work uses supplied inputs, an exact transformation, and deterministic acceptance.
- Coding covers code changes, code review, and reasoning about interacting files.
- Terminal work covers environment diagnosis, build or dependency repair, and multi-step tool execution.

Use the most specific row below. For mixed tasks, route by the hardest substantial component. For work outside these benchmarks, use comparable task evidence to choose between the two models.

## Starting policy

| Delegated task | Model | Starting effort |
| --- | --- | --- |
| Mechanical extraction, formatting, exact verification, or a small isolated fix or terminal task with clear acceptance | `gpt-6.1-terra` | `low` |
| Ordinary coding, code review, or cross-file work | `gpt-6.1-terra` | `medium` |
| Difficult coding, costly missed interactions, or multi-step terminal diagnosis or build repair | `gpt-6.2-sol` | `medium` |
| Terminal work after a demonstrated reasoning gap at Sol medium, or with unusually expensive failure | `gpt-6.2-sol` | `high` |

On FrontierCode-AA, Terra medium scores 34.5% for $0.2575 per task. Sol medium reaches 41.4% for $0.4577, 3.9 points above Terra high for about $0.07 more. On Terminal-Bench, Sol medium reaches 53.5% for $0.6775. Sol high reaches 58.1% for $0.7706.

## Recovery

Correct missing context or a local misunderstanding with focused feedback. Reuse an agent when continuity helps and its model remains suitable. For an ordinary coding task that needs more reasoning, Terra high is a budget step. Move to Sol medium when the remaining work is difficult or rework is expensive.

For coding that remains difficult at Sol medium, consider Sol xhigh. For terminal work with a demonstrated gap at Sol medium, use Sol high. Sol max is an option when the remaining quality gain justifies the cost. Sol high scored below Sol medium on FrontierCode-AA, and Sol xhigh scored below Sol high on Terminal-Bench.

## Runtime and dispatch

Automatic routing uses `gpt-6.1-terra` and `gpt-6.2-sol` with supported efforts from `low` through `max`. Use the live spawn tool’s catalog to confirm the selected model and effort. The evidence for Codex Ultra comes from a four-task comparison and does not determine automatic routes.

Set both `model` and `reasoning_effort` explicitly. When the runtime requires an isolated fork for overrides, set `fork_turns: "none"` and supply the necessary context. If the user’s requested model, effort, or fork combination is incompatible with the runtime, explain the conflict.

Supply the exact task, relevant context, required output, and acceptance criteria. Check the returned work against the full contract, including relevant edge cases.

## Evidence

See [benchmark evidence](references/benchmarks.md) for all measured efforts, costs, and source links. Compare settings within each benchmark and use representative local tasks to check the routing assumptions. [OpenAI model selection guide](https://developers.openai.com/api/docs/guides/model-selection)
