# Music Pouch Research

**One evidence contract for research that outlives its tools.**

Music Pouch uses research spikes to investigate technical systems, evaluate product ideas, and inform architecture decisions. This is the execution layer: a portable research brief goes in, a structured evidence bundle comes out.

[Quickstart](#quickstart) · [Evidence contract](#the-evidence-contract) · [Current state](#current-state) · [Roadmap](#roadmap)

## The problem

A research engine produces a report recommending a dependency. Before acting on it, we need to know:

- Where did the information come from?
- Which claims are supported by evidence, and which are still assumptions?
- Can another engine investigate the same question without changing the evidence format?
- Who decides whether the recommendation becomes an architectural commitment?

A report alone doesn't answer those questions. Switching research engines shouldn't mean redesigning the research process or losing the provenance of earlier work.

## How it works

```mermaid
flowchart LR
  B[Research brief] --> A[Engine adapter]
  A --> E[Evidence bundle]
  A --> R[Native output]
  E --> V[Evaluation and review]
  V --> D[Proposed ADR]
  D --> H[Human decision]
```

The runner separates four responsibilities:

| Layer | Responsibility |
| --- | --- |
| Research brief | Define the question, constraints and expected outputs |
| Engine adapter | Execute the investigation and normalize engine output |
| Evidence bundle | Preserve sources, run metadata, findings and unresolved questions |
| Review and decision | Evaluate evidence and decide whether to promote a recommendation |

A research engine can recommend an Architecture Decision Record (ADR). It cannot accept one. Acceptance remains a human decision expressed through a merged ADR pull request.

## The evidence contract

An engine supplies information; Music Pouch owns the format. A bundle records the brief, the engine and model configuration, source references, claims, assumptions, contradictions, open questions, recommendations, alternatives and implementation implications.

This is an illustrative excerpt of the current schema, not a recorded research result:

```json
{
  "schema_version": "0.1.0",
  "run": {
    "engine": "gpt-researcher"
  },
  "sources": [
    {
      "id": "gptr-source-1",
      "url": "https://example.com/project",
      "source_type": "gpt-researcher"
    }
  ],
  "claims": [],
  "unresolved_questions": [
    "Claim-level extraction is not implemented yet."
  ],
  "raw_artifacts": ["raw/engine-output.json"]
}
```

A claim can reference specific source IDs and record confidence and support level. The current GPT Researcher adapter deliberately leaves claims empty: a narrative report and a collection of URLs are not enough to establish claim-level provenance. Review what the engine returned before promoting anything into durable research.

See [the Pydantic models](src/mp_research/models.py) and [GPT Researcher adapter](src/mp_research/adapters/gpt_researcher.py).

## Quickstart

Use Python 3.11 or newer. No paid API account is required for the default local path.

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

Start Ollama before running the command. The [example brief](examples/briefs/technical-archaeology.md) investigates a mature open-source music or DJ system, prioritizing primary sources, licensing, dependencies and tradeoffs.

A successful run writes:

```text
runs/<job-id>/
├── evidence.json
├── report.md
└── raw/
    └── engine-output.json
```

The raw directory is present when the engine supplies native output. The JSON bundle is for programmatic consumers; the Markdown is for people reviewing the investigation.

To read and validate an existing evidence file with the same schema:

```python
from pathlib import Path
from mp_research.models import EvidenceBundle

bundle = EvidenceBundle.model_validate_json(
    Path("runs/<job-id>/evidence.json").read_text()
)

print(bundle.run.engine)
print(len(bundle.sources))
print(bundle.unresolved_questions)
```

Replace `<job-id>` with a completed run's actual directory name. Schema validation verifies structure, not whether a conclusion is true.

## FREE GAME

The open baseline should remain useful without paid API credits wherever practical. The default configuration uses GPT Researcher, Ollama, Qwen and DuckDuckGo.

Paid models and retrievers are supported through explicit configuration in `.env`, but not required. In the hosted GitHub Actions workflow, FREE GAME mode remains the default even if paid-provider credentials exist. Configured mode is an explicit opt-in.

## Current state

**0.1.0 · RS-002 Bootstrap**

| Capability | Today | Still ahead |
| --- | --- | --- |
| Research execution | CLI and GitHub Actions workflow | Compare execution across engines |
| Evidence contract | Pydantic models, JSON bundle and Markdown report | Validate claim-to-source provenance |
| GPT Researcher | Implemented adapter; captures sources, narrative and raw output | Claim-level extraction |
| Open Deep Research | Adapter slot | Implementation and evaluation |
| STORM / Co-STORM | Adapter slots | Implementation and evaluation |
| Evaluation | Deterministic rubric | Comparative benchmark runs |
| Architecture decisions | Human review boundary | Refine promotion into durable research and ADR proposals |

No benchmark winner has been declared.

## Roadmap

The following are directions for subsequent research and development, not completed milestones.

1. **Make evidence trustworthy.** Establish explicit claim-to-source mappings, preserve contradictions and uncertainty, and document what cannot be verified.
2. **Compare engines fairly.** Complete the additional adapters and run the same briefs across technical archaeology, market/product research and exploratory investigations. Evaluate the results against the same rubric.
3. **Make research reusable.** Refine the workflow from research issue to reviewed evidence, reusable findings and proposed ADRs, without delegating architecture approval to a research engine.

## Decisions that shape it

- **One evidence format, multiple research engines.** Engine-specific outputs are preserved separately rather than becoming the project’s public contract.
- **Provenance comes before confidence.** A persuasive report is not a verified claim.
- **Local-first where practical.** Paid providers are an option, not the foundation.
- **Research informs architecture.** People remain accountable for decisions.

## Work on mp-research

| Path | Contents |
| --- | --- |
| [`src/mp_research/models.py`](src/mp_research/models.py) | Canonical evidence models |
| [`src/mp_research/cli.py`](src/mp_research/cli.py) | Research execution entry point |
| [`src/mp_research/registry.py`](src/mp_research/registry.py) | Engine adapter selection |
| [`src/mp_research/io.py`](src/mp_research/io.py) | Brief loading and bundle persistence |
| [`examples/briefs/`](examples/briefs/) | Research briefs |

Part of [Music Pouch](https://github.com/Music-Pouch).
