# docs/: index

Project context for teammates and agents. Each file has one job; link to it rather than repeating it.

| File | Purpose | Update when |
| --- | --- | --- |
| [STATUS.md](STATUS.md) | Current state: what exists, what was checked, open items, next steps | Every meaningful working session |
| **challenge/** | | |
| [challenge/statement.md](challenge/statement.md) | Official requirements, condensed, with IDs (R, O, C, B) | Only if NASA changes the statement |
| [challenge/rules-and-timeline.md](challenge/rules-and-timeline.md) | Dates, submission requirements, eligibility and disclosure, claims policy | When rules or dates are confirmed or change |
| [challenge/alignment-2026-10-29.md](challenge/alignment-2026-10-29.md) | Requirement-to-contract map: what v1 carries, what is defined but missing, what lies outside the contract | With every contract or requirement change |
| **architecture/** | | |
| [architecture/contracts.md](architecture/contracts.md) | What the analysis request and result contracts mean: conventions, missing state, provenance, known limits | With every schema change |
| **data/** | | |
| [data/sources.md](data/sources.md) | Pinned scientific inputs: sources, citations, checksums, runtime paths, label facts, and sources not yet used | When an input is added or changes |
| **science/** | | |
| [science/metrics.md](science/metrics.md) | Exact metric and event definitions: the source of truth for labels and contract fields | Before changing any metric |
| [science/method.md](science/method.md) | Baseline geometry method (specification, not yet implemented): terrain horizon, ephemeris, visibility, events, precision targets, validation | When the method changes |
| [science/reference-numbers.md](science/reference-numbers.md) | Physical constants and sanity numbers, with their checks. Not results | Rarely |
| [glossary-id.md](glossary-id.md) | Indonesian glossary of the domain and contract terms used here | When a new term is introduced |
| **sources/** | | |
| [sources/challenge-statement-2026.pdf](sources/challenge-statement-2026.pdf) | Official challenge statement PDF (6 pages), unmodified | Never edit; add new versions alongside |

Root documents: [README.md](../README.md) (overview), [AGENTS.md](../AGENTS.md) (working rules), [CLAUDE.md](../CLAUDE.md) (Claude-specific notes), [PRODUCT.md](../PRODUCT.md) (product intent).

Machine-readable contracts live in [contracts/](../contracts/) and their synthetic fixtures in [examples/](../examples/).

Documents for sites, the wider architecture and design decisions are added here when the component they describe exists in this repository.

## Conventions for writing docs

- Lead with the answer. Tables for things people compare, prose for reasoning.
- External facts carry a source and an "as of" date.
- Mark the status of proposals clearly: **proposed**, **accepted** or **superseded**.
- Never put a computed lunar number in a doc without its run and provenance.
