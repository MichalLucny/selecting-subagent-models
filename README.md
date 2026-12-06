# selecting-subagent-models

Codex skill for choosing subagent reasoning effort and balancing quality with cost. The policy uses GPT-6.1 Terra for routine work and GPT-6.2 Sol for difficult coding and multi-step terminal work.

See the [routing policy](SKILL.md) and [benchmark results by effort](references/benchmarks.md).

Enable model selection in `config.toml`.

```toml
[features.multi_agent_v2]
enabled = true
hide_spawn_agent_metadata = false
tool_namespace = "agents"
```
