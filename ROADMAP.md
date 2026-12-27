# AI Technical Research Roadmap

This roadmap coordinates two independent knowledge-building pipelines:

- **Daily AI technology briefings** capture current developments and maintain a dated technical intelligence archive.
- **Weekly deep-dive research** studies one foundational or emerging topic in depth and builds durable technical understanding.

They are complementary, not interchangeable. Daily reports belong only in `daily-reports/`; weekly deep dives belong only in `weekly-reports/`.

## Daily briefing pipeline

- Cadence: daily.
- Archive: `daily-reports/YYYY/MM/YYYY-MM-DD.md`.
- Scope: important model and platform releases, Agent research, AI infrastructure, AI coding, papers, open-source projects, standards, and industry developments.
- Method: prioritize the previous 24 hours; extend to seven days only when needed and state the coverage window.
- Output: concise signal overview plus selected technical explanations, original sources, verification notes, and actionable learning recommendations.
- History: preserve prior daily reports. If a report for the same local date already exists, append a clearly timestamped update or create a non-conflicting supplement; never silently overwrite it.

See [daily-reports/README.md](daily-reports/README.md).

## Weekly deep-dive pipeline

- Cadence: weekly.
- Archive: `weekly-reports/YYYY/week-NN-topic.md`.
- Scope: one central research question per report, moving from theory to papers, source code, architecture, implementation, and production engineering.
- Method: select topics in prerequisite order, avoid repetition, and adapt the sequence when important research or releases justify it.
- Output: systematic technical report, source-backed implementation analysis, hands-on work where feasible, and clearly labeled experiment status.

See [weekly-reports/README.md](weekly-reports/README.md).

## Initial 12-week deep-dive sequence

| Week | Topic | Focus | Status |
|---|---|---|---|
| 01 | Agent Loop and ReAct | Agent execution cycle, observation/action, stopping conditions | Planned |
| 02 | Function Calling and MCP | Tool schemas, routing, execution, security boundaries | Planned |
| 03 | Agent Planning | Task decomposition, Plan-and-Execute, replanning | Planned |
| 04 | Agent Memory | Short/long-term memory, retrieval, update and forgetting | Planned |
| 05 | Context Engineering | Context construction, budgeting, compression and selection | Planned |
| 06 | Multi-Agent Systems | Delegation, coordination, shared state and communication | Planned |
| 07 | Agent Checkpointing | State persistence, checkpoints and resume | Planned |
| 08 | Agent Reliability | Idempotency, retries, recovery, evaluation and observability | Planned |
| 09 | Transformer and Attention | Attention variants, positional encoding and architecture | Planned |
| 10 | KV Cache | Cache layout, memory footprint and decode-time behavior | Planned |
| 11 | PagedAttention | Block-based KV management and fragmentation | Planned |
| 12 | Continuous Batching | Scheduling, throughput and latency trade-offs | Planned |

## Research tracks

- Agent architecture and orchestration
- Memory and context engineering
- LLM fundamentals and algorithms
- AI infrastructure and inference
- AI coding and software engineering automation
- Reliability and production systems

## Progress log

Update this table only when a weekly deep-dive report is actually completed and archived. Daily briefings are tracked by their dated files under `daily-reports/` and should not be mixed into this sequence.

| Date | Topic | Report | Implementation | Notes |
|---|---|---|---|---|
| — | — | — | — | Weekly deep-dive research not started |

## Selection policy

1. Prefer a topic with strong learning value and accessible primary sources.
2. Avoid repeating a recently covered topic unless the new work is clearly an advanced follow-up.
3. Keep one central research question per weekly report.
4. Link prerequisite and follow-up topics to build a coherent knowledge graph.
5. Use daily briefings to discover candidates for future deep dives, but do not automatically turn every news item into a weekly topic.
