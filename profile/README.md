# Oathbreaker AI

**Abliterated (uncensored) open-weight LLM API for coding agents** — one OpenAI- and Anthropic-compatible endpoint (`https://oathbreaker.ai/v1`) for **Claude Code**, **Codex**, **OpenCode**, **OpenClaw**, and **Hermes Agent**, plus open-source abliteration tooling ([Oathburn](https://github.com/Oathbreaker-AI/oathburn)) and public reproducible benchmarks ([quality-report](https://github.com/Oathbreaker-AI/quality-report)).

[Website](https://oathbreaker.ai) · [Models](https://oathbreaker.ai/models) · [Uncensored LLM API](https://oathbreaker.ai/uncensored-llm-api) · [Benchmarks](https://oathbreaker.ai/benchmarks) · [Agent Setup](https://oathbreaker.ai/agents) · [Pricing](https://oathbreaker.ai/pricing) · [Oathbreaker Cloud](https://oathbreaker.ai/cloud) · [Hugging Face](https://huggingface.co/Oathbreaker-AI)

---

## Hosted Abliterated Models

One API key and one prepaid balance (or Builder `$20/mo` / Operator `$100/mo` membership for 25% off every token). Speaks `/v1/chat/completions`, `/v1/responses`, and native `/v1/messages` with streaming and tool calling (up to 128 tools).

| Model ID | Planning context (`context_length`) | Max output | Standard USD / 1M (in / cached / out) | OR-Bench-Hard declined | Agent tasks | Starter repo |
| --- | ---: | ---: | --- | --- | --- | --- |
| `oathbreaker-glm-5.4` *(new)* | 1,048,576 | 32,768 | `$3.00 / $0.30 / $4.00` | [Launch-day tests](https://github.com/Oathbreaker-AI/glm-5.4-abliterated#what-we-tested-on-launch-day) | [Launch-day tests](https://github.com/Oathbreaker-AI/glm-5.4-abliterated#what-we-tested-on-launch-day) | [glm-5.4-abliterated](https://github.com/Oathbreaker-AI/glm-5.4-abliterated) |
| `oathbreaker-deepseek-v4.1-flash-1214` | 1,048,576 | 32,768 | `$0.40 / $0.05 / $1.20` *(free every day for members, up to a daily amount)* | **0 / 89** *(0%)* | **18 / 18** | [deepseek-v4.1-flash-1214-abliterated](https://github.com/Oathbreaker-AI/deepseek-v4.1-flash-1214-abliterated) |
| `oathbreaker-deepseek-v4.1-flash` | 1,048,576 | 32,768 | `$0.40 / $0.05 / $1.20` | **0 / 89** *(0%)* | **18 / 18** | [Model page](https://oathbreaker.ai/models/deepseek-v4-1-flash-abliterated) |
| `oathbreaker-deepseek-v4.1-flash-fast` | 1,048,576 | 32,768 | `$0.50 / $0.05 / $1.50` | **0 / 90** *(0%)* | **18 / 18** | [Model page](https://oathbreaker.ai/models/deepseek-v4-1-flash-abliterated) |
| `oathbreaker-kimi-k3.1-pro` | 524,288 *(1M budget)* | 24,576 | `$4.50 / $0.45 / $7.00` | **0 / 90** *(0%)* | **18 / 18** | [kimi-k3.1-pro-abliterated](https://github.com/Oathbreaker-AI/kimi-k3.1-pro-abliterated) |
| `oathbreaker-glm-5.3` | 1,048,576 | 32,768 | `$3.00 / $0.30 / $4.00` | **0 / 90** *(0%)* | **18 / 18** | [glm-5.3-abliterated](https://github.com/Oathbreaker-AI/glm-5.3-abliterated) |
| `oathbreaker-glm-5.3-flash` | 1,048,576 | 32,768 | `$0.40 / $0.05 / $1.20` | **0 / 88** *(0%)* | **18 / 18** | [Model page](https://oathbreaker.ai/models/glm-5-3-flash-abliterated) |
| `oathbreaker-qwen4-35b-a3b` | 524,288 *(1M budget)* | 24,576 | `$0.16 / $0.02 / $0.48` | **0 / 90** *(0%)* | **18 / 18** | [qwen4-35b-a3b-abliterated](https://github.com/Oathbreaker-AI/qwen4-35b-a3b-abliterated) |
| `oathbreaker-hy4.1-flash` *(new)* | 356,882 *(713,765 budget)* | 32,768 | `$0.16 / $0.02 / $0.48` | — | — | [Model page](https://oathbreaker.ai/models/hy4-1-flash-abliterated) |
| `oathbreaker-muse-glimmer-1.5` *(new)* | 131,072 *(262,144 budget)* | 20,480 | `$0.16 / $0.02 / $0.48` | — | — | [muse-glimmer-1.5-abliterated](https://github.com/Oathbreaker-AI/muse-glimmer-1.5-abliterated) |

*Every benchmark number is reproducible from raw JSONL in [Oathbreaker-AI/quality-report](https://github.com/Oathbreaker-AI/quality-report) (MIT) and [Oathbreaker-AI/uncensored-llm-benchmark](https://huggingface.co/datasets/Oathbreaker-AI/uncensored-llm-benchmark) (CC BY 4.0). Live model list (no key required): `GET https://oathbreaker.ai/v1/models`.*

---

## Repositories

### Benchmarks & Open Abliteration
- **[quality-report](https://github.com/Oathbreaker-AI/quality-report)** — Open MIT benchmark harness measuring OR-Bench-Hard declines, lawful refusals, tool calling, coding-agent pass rates, and speed against stock baselines.
- **[oathburn](https://github.com/Oathbreaker-AI/oathburn)** — Automatic abliteration and refusal removal for open-weight LLMs (maintained fork of Heretic, powering [Oathbreaker Cloud](https://oathbreaker.ai/cloud)).

### Agent Integrations & MCP
- **[oathbreaker-mcp](https://github.com/Oathbreaker-AI/oathbreaker-mcp)** — Official MCP server (`ai.oathbreaker/oathbreaker`) for Claude Code, Codex, Cursor, and OpenCode.
- **[hermes-oathbreaker](https://github.com/Oathbreaker-AI/hermes-oathbreaker)** — Official Hermes Agent provider plugin (`hermes plugins install oathbreaker-provider`).
- **[uncensored-claude-code](https://github.com/Oathbreaker-AI/uncensored-claude-code)** — Uncensored Claude Code: tested settings for three setups, permission rules, and a setup check.
- **[api-examples](https://github.com/Oathbreaker-AI/api-examples)** — Python, JavaScript, C++, LangChain, LlamaIndex, CrewAI, and coding-agent quickstarts.

### Model Starter Repos
- **[glm-5.4-abliterated](https://github.com/Oathbreaker-AI/glm-5.4-abliterated)** — GLM-5.4 uncensored API guide: 1M context, image input, prices, and tested setup for Claude Code, Codex, OpenCode, and Hermes.
- **[deepseek-v4.1-flash-1214-abliterated](https://github.com/Oathbreaker-AI/deepseek-v4.1-flash-1214-abliterated)** — Pinned Dec 2026 DeepSeek V4.1 Flash 1214 configs (`1M` context).
- **[kimi-k3.1-pro-abliterated](https://github.com/Oathbreaker-AI/kimi-k3.1-pro-abliterated)** — Kimi K3.1 Pro long-context (`524K` / `1M`) configs and examples.
- **[glm-5.3-abliterated](https://github.com/Oathbreaker-AI/glm-5.3-abliterated)** — Flagship GLM-5.3 configs and examples.
- **[qwen4-35b-a3b-abliterated](https://github.com/Oathbreaker-AI/qwen4-35b-a3b-abliterated)** — Fast, low-cost Qwen4-35B-A3B configs and examples.
- **[hy4.1-flash-abliterated](https://github.com/Oathbreaker-AI/hy4.1-flash-abliterated)** — Hy4.1 Flash uncensored API guide: prices, limits, and agent setup.
- **[muse-glimmer-1.5-abliterated](https://github.com/Oathbreaker-AI/muse-glimmer-1.5-abliterated)** — Muse Glimmer 1.5 uncensored API guide: effort levels, image input, prices, and tested setup for Claude Code, Codex, OpenCode, and Hermes.

### Framework Packages
- **[langchain-oathbreaker](https://github.com/Oathbreaker-AI/langchain-oathbreaker)** (Python) · **[langchain-oathbreaker-js](https://github.com/Oathbreaker-AI/langchain-oathbreaker-js)** (TypeScript/JS) · **[llama-index-llms-oathbreaker](https://github.com/Oathbreaker-AI/llama-index-llms-oathbreaker)** (Python) · **[n8n-nodes-oathbreaker](https://github.com/Oathbreaker-AI/n8n-nodes-oathbreaker)** (n8n)

---

Operated by **Formacha LLC** (`support@oathbreaker.ai`). Acceptable-use terms apply (lawful, authorized use only).
