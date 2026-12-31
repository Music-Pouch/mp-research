# Music Pouch Research

**Provider-agnostic research infrastructure for Music Pouch.**

Research should produce evidence that outlives the tool that gathered it. Music Pouch Research turns research briefs into structured, reviewable evidence bundles, whether the work runs locally or through a hosted research engine.

## Why it exists

Music Pouch explores unfamiliar technical and product ideas through research spikes. The runner gives those investigations a consistent foundation: one evidence format, reproducible evaluation criteria, and a clear distinction between a finding and an architectural decision.

```mermaid
flowchart LR
  B[Research brief] --> E[Research engine]
  E --> N[Normalized evidence]
  N --> R[Evaluation and review]
  R --> D[Proposed ADR]
```

Research engines can recommend decisions. People decide whether to adopt them.

## What it does

- Accepts a research brief from the CLI or a GitHub research-spike issue.
- Routes research through an engine adapter.
- Normalizes findings into Music Pouch’s evidence contract.
- Produces Markdown and JSON alongside the original engine output.
- Evaluates results against a deterministic rubric.

The evidence contract belongs to Music Pouch, not to any individual model or research framework.

## FREE GAME

The default path is designed to stay useful without paid API credits wherever practical. The current local baseline combines **GPT Researcher, Ollama, Qwen and DuckDuckGo**. Paid models and retrievers are optional upgrades, not requirements.

## Quickstart

```sh
python -m venv .venv
source .venv/bin/activate
pip install -e ".[gpt-researcher]"
cp .env.example .env

ollama pull qwen3:4b
ollama pull nomic-embed-text

mp-research \
  --engine gpt-researcher \
  --brief examples/briefs/technical-archaeology.md \
  --out runs
```

Start Ollama before running the command. The checked-in `.env.example` contains the free local configuration. To use paid providers, set the provider, model and retriever options explicitly in `.env`.

## Output

```text
runs/<job-id>/
├── evidence.json
├── report.md
└── raw/
    └── engine-output.json
```

## GitHub Actions

A research-spike issue can be routed through `workflow_dispatch` to the same evidence-bundle workflow. FREE GAME is the default provider mode. Configured providers require an explicit opt-in; their credentials alone do not change the default.

## Current status

**RS-002 · Bootstrap**

| Capability | Status |
| --- | --- |
| Engine adapter protocol | Implemented |
| Evidence schema and CLI | Implemented |
| GPT Researcher adapter | Implemented |
| Open Deep Research | Adapter slot |
| STORM / Co-STORM | Adapter slot |
| Deterministic evaluation rubric | Implemented |

No engine has been selected as the long-term winner. RS-002 compares research approaches across technical archaeology, market and product research, and exploratory research.

## Architecture boundary

Research execution and architecture approval are separate. A research result can inform an Architecture Decision Record (ADR); an ADR becomes accepted through human review and the corresponding pull request being merged.

See `src/mp_research/models.py` for the evidence contract.
