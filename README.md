# LLM-Search

A continuously growing technical knowledge base for LLMs, AI Agents, AI Infrastructure, AI Coding, and reliable AI systems.

The repository is organized around a weekly research cycle: discover a topic, study primary papers and official implementations, explain the architecture, reproduce a small implementation, and record what was actually verified.

## Research principles

- Prefer primary sources: papers, official documentation, source code, release notes, and RFCs.
- Separate facts, source-backed claims, interpretation, and hypotheses.
- Pin software versions or commit SHAs when discussing implementation details.
- Never invent citations, source paths, benchmark results, or experiment outcomes.
- Clearly label code as **not run**, **partially tested**, or **verified**, with environment and commands.
- Preserve historical reports; improve indexes and add follow-up notes rather than silently rewriting history.

## Repository map

```text
LLM-Search/
├── README.md
├── ROADMAP.md
├── weekly-reports/
│   └── 2027/
├── docs/
│   ├── LLM-Fundamentals/
│   ├── AI-Agent/
│   ├── Agent-Memory/
│   ├── Context-Engineering/
│   ├── Multi-Agent/
│   ├── AI-Infrastructure/
│   ├── AI-Coding/
│   └── AI-System-Engineering/
├── papers/
│   ├── summaries/
│   └── reading-list.md
├── implementations/
├── diagrams/
└── resources/
    ├── papers.md
    ├── github-projects.md
    └── technical-resources.md
```

Directories are created as substantive content is added; avoid empty placeholder files unless they serve a clear purpose.

## Weekly research report

Each weekly report should cover:

1. Research question, motivation, prerequisites, and learning objectives.
2. Concepts, algorithms, formulas, complexity, and design trade-offs.
3. Representative papers and their contributions/limitations.
4. Architecture, module boundaries, data flow, and sequence diagrams (Mermaid where useful).
5. Official open-source implementation and verified source paths/call chains.
6. A hands-on implementation with runnable instructions where feasible.
7. Production concerns: concurrency, persistence, failure handling, observability, cost, and performance.
8. Comparisons, experiment design/results, limitations, and follow-up exercises.
9. References with direct links and access dates.

## Contribution format

- Weekly report: `weekly-reports/YYYY/week-NN-topic.md`
- Topic notes: `docs/<topic-area>/<topic>.md`
- Paper notes: `papers/summaries/<paper-short-name>.md`
- Practical code: `implementations/<topic>/`
- Architecture diagrams: embed Mermaid in Markdown or place reusable diagrams in `diagrams/`.

Use conventional commits, for example:

`docs(agent): add research on agent memory`

## Research status labels

- **Verified**: executed or checked against the stated version/source.
- **Partially verified**: only some steps/results were checked.
- **Not run**: proposed code or experiment not executed.
- **Source claim**: directly supported by a cited primary source.
- **Analysis**: reasoned interpretation, not a directly measured fact.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the initial research sequence and progress tracking.
