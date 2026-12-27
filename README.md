# LLM-Search

A continuously growing technical knowledge base for LLMs, AI Agents, AI Infrastructure, AI Coding, and reliable AI systems.

This repository maintains **two independent research pipelines**:

- **Daily AI technology briefings** track new releases, papers, projects, and important engineering developments.
- **Weekly deep-dive research** builds systematic understanding of one technical topic through principles, papers, source code, architecture, implementation, and evaluation.

The two pipelines have separate directories, file naming conventions, and responsibilities. Daily reports must not be stored in the weekly research directory, or vice versa.

## Research principles

- Prefer primary sources: papers, official documentation, source code, release notes, and RFCs.
- Separate facts, source-backed claims, interpretation, and hypotheses.
- Pin software versions or commit SHAs when discussing implementation details.
- Never invent citations, source paths, API behavior, benchmark results, or experiment outcomes.
- Clearly label code as **not run**, **partially tested**, or **verified**, with environment and commands.
- Preserve historical reports; improve indexes and add follow-up notes rather than silently rewriting history.
- Use the Asia/Taipei local date for daily report filenames and report dates.

## Repository map

```text
LLM-Search/
├── README.md
├── ROADMAP.md
├── daily-reports/                 # Daily AI technology briefings
│   ├── README.md                  # Daily archive conventions
│   └── YYYY/
│       └── MM/
│           └── YYYY-MM-DD.md
├── weekly-reports/                # Weekly deep-dive research
│   ├── README.md                  # Weekly report conventions
│   └── YYYY/
│       └── week-NN-topic.md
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

## Daily AI technology briefings

**Directory:** `daily-reports/YYYY/MM/YYYY-MM-DD.md`

Daily reports prioritize freshness and signal quality. They typically include:

1. Today's important AI developments with publication/update dates and original links.
2. One to three technical deep dives explaining the problem, principles, architecture, and engineering value.
3. Agent-focused tracking: execution loops, tools, memory, context engineering, reliability, and multi-agent systems.
4. Noteworthy GitHub projects and their recent activity.
5. Important papers, contributions, limitations, and links to the originals.
6. Technology trends, learning recommendations, and verification notes.

Daily reports should prioritize developments from the previous 24 hours, expanding the window when necessary and explicitly stating the covered time range. Merge duplicate coverage of the same event. Do not pad a report with low-value items just to reach a target count.

See [daily-reports/README.md](daily-reports/README.md) for archive rules.

## Weekly deep-dive research

**Directory:** `weekly-reports/YYYY/week-NN-topic.md`

Each weekly report focuses on one central research question and should cover:

1. Research question, motivation, prerequisites, and learning objectives.
2. Concepts, algorithms, formulas, complexity, and design trade-offs.
3. Representative papers and their contributions/limitations.
4. Architecture, module boundaries, data flow, and sequence diagrams (Mermaid where useful).
5. Official open-source implementation and verified source paths/call chains.
6. A hands-on implementation with runnable instructions where feasible.
7. Production concerns: concurrency, persistence, failure handling, observability, cost, and performance.
8. Comparisons, experiment design/results, limitations, and follow-up exercises.
9. References with direct links and access dates.

See [weekly-reports/README.md](weekly-reports/README.md) for report conventions.

## Shared knowledge and implementation assets

- Topic notes: `docs/<topic-area>/<topic>.md`
- Paper notes: `papers/summaries/<paper-short-name>.md`
- Practical code: `implementations/<topic>/`
- Architecture diagrams: embed Mermaid in Markdown or place reusable diagrams in `diagrams/`.
- Curated references: `resources/`

Daily and weekly reports may link to shared notes and implementations. Avoid copying large bodies of unchanged material; add focused reusable notes when a concept deserves a permanent home.

## Contribution format

Use conventional commits, for example:

- `docs(daily): add AI technology report for 2026-12-28`
- `docs(agent): add research on agent memory`
- `docs(papers): summarize a paper on long-term agent memory`

Before writing, inspect the current repository tree and target file. Never overwrite an existing report unintentionally.

## Research status labels

- **Verified**: executed or checked against the stated version/source.
- **Partially verified**: only some steps/results were checked.
- **Not run**: proposed code or experiment not executed.
- **Source claim**: directly supported by a cited primary source.
- **Analysis**: reasoned interpretation, not a directly measured fact.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the weekly deep-dive sequence and the operating model for both research pipelines.
