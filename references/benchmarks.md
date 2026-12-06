# Benchmark evidence

Artificial Analysis results checked on 6 December 2026. Terminal-Bench 4.1 reports pass@1 using mini-swe-agent on 66 tasks with updated verifiers. FrontierCode-AA 2.0 reports the mean rubric score using Stirrup on 132 repository coding tasks. Both run three attempts per task. Cost/task is average API-equivalent USD per attempt. [Terminal-Bench 4.1](https://artificialanalysis.ai/evaluations/terminalbench-4-1?models=gpt-6-1-terra-low%2Cgpt-6-1-terra-medium%2Cgpt-6-1-terra-high%2Cgpt-6-1-terra-xhigh%2Cgpt-6-1-terra%2Cgpt-6-2-sol-low%2Cgpt-6-2-sol-medium%2Cgpt-6-2-sol-high%2Cgpt-6-2-sol-xhigh%2Cgpt-6-2-sol%2Cgpt-6-1-terra-non-reasoning#terminal-bench-41-score-vs-cost-per-task-chart) · [FrontierCode-AA 2.0](https://artificialanalysis.ai/evaluations/frontiercode-2-0?models=gpt-6-1-terra-low%2Cgpt-6-1-terra-medium%2Cgpt-6-1-terra-high%2Cgpt-6-1-terra-xhigh%2Cgpt-6-1-terra%2Cgpt-6-2-sol-low%2Cgpt-6-2-sol-medium%2Cgpt-6-2-sol-high%2Cgpt-6-2-sol-xhigh%2Cgpt-6-2-sol%2Cgpt-6-1-terra-non-reasoning#frontiercode-aa-20-score-vs-cost-per-task-chart)

| Model | Effort | Terminal-Bench 4.1 | USD/task | FrontierCode-AA 2.0 | USD/task |
| --- | --- | ---: | ---: | ---: | ---: |
| GPT-6.1 Terra | `none` | 26.3% | $0.3788 | 33.4% | $0.4254 |
| GPT-6.1 Terra | `low` | 15.2% | $0.1066 | 24.5% | $0.1067 |
| GPT-6.1 Terra | `medium` | 31.8% | $0.2757 | 34.5% | $0.2575 |
| GPT-6.1 Terra | `high` | 42.9% | $0.4375 | 37.5% | $0.3919 |
| GPT-6.1 Terra | `xhigh` | 46.5% | $0.6570 | 36.9% | $0.5702 |
| GPT-6.1 Terra | `max` | 56.6% | $1.4853 | 42.1% | $1.2925 |
| GPT-6.2 Sol | `low` | 37.9% | $0.3500 | 31.4% | $0.2236 |
| GPT-6.2 Sol | `medium` | 53.5% | $0.6775 | 41.4% | $0.4577 |
| GPT-6.2 Sol | `high` | 58.1% | $0.7706 | 40.2% | $0.6579 |
| GPT-6.2 Sol | `xhigh` | 55.1% | $0.9339 | 42.8% | $0.8015 |
| GPT-6.2 Sol | `max` | 60.1% | $1.2935 | 44.4% | $1.2978 |

Terra’s `none` setting is available through the OpenAI API and is outside the subagent effort list. [Terra API reference](https://developers.openai.com/api/docs/models/gpt-6.1-terra)

## Comparisons that affect routing

- On FrontierCode-AA, Terra `medium` scores 34.5% for $0.2575, and Terra `high` reaches 37.5% for $0.3919. Sol `medium` reaches 41.4% for $0.4577, 3.9 points above Terra `high` for about $0.07 more per task.
- Sol `medium` costs less and scores higher on FrontierCode-AA than either Terra `xhigh` or Sol `high`. Sol `xhigh` and `max` raise the score to 42.8% and 44.4% for $0.8015 and $1.2978.
- On Terminal-Bench, Sol `medium` reaches 53.5% for $0.6775, 7.0 points above Terra `xhigh` for about $0.02 more per task. Sol `high` reaches 58.1% for $0.7706, 1.5 points above Terra `max` at 48% lower cost. Sol `xhigh` scores lower and costs more than Sol `high`. Sol `max` adds 2.0 points for about $0.52 more per task.

## Codex Ultra

Codex Radar reports a score out of 150 across four tasks and API-equivalent cost per successful task, excluding grading and failed attempts. OpenAI describes Ultra as a mode that can use subagents. These four-task results provide limited evidence for subagent routing. [Codex Radar](https://codexradar.com/en/?station=codex) · [Codex model guide](https://learn.chatgpt.com/docs/models#choose-a-model)

| Model | Effort | Score out of 150 | USD/task |
| --- | --- | ---: | ---: |
| GPT-6.1 Terra | `ultra` | 119.40 | $0.05136 |
| GPT-6.2 Sol | `ultra` | 131.18 | $0.2921 |

## Cost interpretation

Actual cost depends on context, tool use, output, retries, and verification. Use scores to compare settings on the same benchmark. Task-level outcomes and the cost of a retry depend on the task and what the first attempt revealed.
