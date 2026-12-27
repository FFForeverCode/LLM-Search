# Weekly Deep-Dive Research Reports

This directory stores the **weekly systematic AI research** archive. It is separate from `daily-reports/`, which is reserved for current developments and daily technical briefings.

## File naming

```text
weekly-reports/
└── YYYY/
    └── week-NN-topic.md
```

Example: `weekly-reports/2027/week-01-agent-loop-react.md`.

## Research expectations

Each report should focus on one central technical question and develop the topic from fundamentals to engineering practice.

1. Research question, motivation, background, prerequisites, and learning objectives.
2. Core concepts, algorithms, formulas, data structures, complexity, and trade-offs.
3. Representative papers: problem, method, contributions, limitations, and relation to prior work.
4. System architecture, component boundaries, data flow, control flow, and Mermaid diagrams where useful.
5. Source-code analysis grounded in a verifiable project version or commit, including real paths and call chains.
6. Hands-on implementation or reproducible experiment with setup, code, commands, and expected output.
7. Production engineering: concurrency, persistence, idempotency, retries, recovery, security, observability, performance, and cost.
8. Comparisons, evaluation design, limitations, exercises, and follow-up topics.
9. Direct references and access dates.

## Verification rules

- Prefer papers, official documentation, source code, RFCs, and release notes.
- Do not invent source paths, APIs, benchmark results, or experiment outcomes.
- Mark code as **Not run**, **Partially verified**, or **Verified**.
- A result may be labeled verified only when the stated command or procedure was actually executed or the claim was directly checked against the specified source/version.
- Separate source-backed facts from analysis and hypotheses.

## Relationship to daily briefings

Weekly reports are for **systematic understanding**, not daily news aggregation. Use `daily-reports/` for dated briefings. Daily discoveries may inform topic selection, but weekly reports should add substantial depth and must not duplicate a daily report as-is.
