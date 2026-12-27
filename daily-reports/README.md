# Daily AI Technology Reports

This directory stores the **daily AI technology briefing** archive. It is intentionally separate from `weekly-reports/`, which is reserved for systematic deep-dive research.

## File naming

Use the Asia/Taipei local date:

```text
daily-reports/
└── YYYY/
    └── MM/
        └── YYYY-MM-DD.md
```

Example: `daily-reports/2026/12/2026-12-28.md`.

## Report scope

A daily report should capture meaningful developments across:

- LLMs, model architectures, training, and inference
- AI Agents, tools, memory, context engineering, and multi-agent systems
- AI infrastructure, serving, accelerators, and inference optimization
- AI coding systems and software engineering automation
- Papers, open-source projects, RFCs, and technical standards
- Material industry and product developments with technical significance

Prioritize the previous 24 hours. Extend the window to seven days only when the 24-hour window lacks enough high-value material, and state the actual coverage period. Distinguish publication dates, repository update dates, and event dates.

## Suggested report structure

1. Daily highlights with importance, date, source, technical significance, and original link.
2. One to three technical deep dives.
3. Agent-focused developments and engineering implications.
4. Noteworthy GitHub projects with verified repository links and update details.
5. Important papers with contributions, limitations, and original links.
6. Trend analysis: durable technical shifts versus short-lived news.
7. Actionable learning tasks and verification status.

Quality is more important than item count. Merge duplicate coverage, avoid low-signal filler, and clearly label uncertain or unverified information.

## Archive and update rules

- Preserve each day's report as a standalone Markdown document.
- Never overwrite an existing daily report silently.
- If the same date is processed again, read the existing file first and append a timestamped update, or create a clearly named non-conflicting supplement.
- Keep citations and original source URLs close to the claims they support.
- Record whether code, experiments, and repository details were actually verified.
- Daily reports may link to reusable notes under `docs/`, `papers/`, and `implementations/`; avoid duplicating large unchanged content.

## Relationship to weekly research

Daily reports are for **what changed and why it matters now**. Weekly reports are for **how a system or technique works in depth**. A daily finding may inspire a future weekly topic, but its archived report must remain in this directory.
