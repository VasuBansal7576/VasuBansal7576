# Hi, I'm Vasu.

I build AI agents that can investigate, act, recover, and show their work.

My focus is the part after the model call: tool execution, durable state, retries, approval boundaries, evidence, evaluation, and the product surface that makes an agent useful. I like agents that are autonomous while gathering evidence and deliberately conservative when an action can change the real world.

## Start here

| Project | What it proves |
|---|---|
| **[SENTINEL](https://github.com/VasuBansal7576/sentinel-incident-agent)** | A governed incident-investigation agent with a typed 52-tool registry, phase-constrained authority, scoped subagents, checkpoint recovery, and human-approved remediation. Its credentialed proof completed 34 real tool calls and verified p99 latency falling from 115.2 ms to 1.2 ms. [Watch the proof](https://youtu.be/Z9n__Ma3wL4). |
| **[Driftlock](https://github.com/VasuBansal7576/driftlock)** | A reliability layer for browser agents that separates external UI drift from internal skill regression using git-backed interaction evidence, then approval-gates adaptation or known-good rollback. |
| **[Revenue Intelligence OS](https://github.com/VasuBansal7576/revenue-intelligence-os)** | Source-backed causal deal memory with durable ingestion, as-of replay, stale-follow-up detection, and cited next actions instead of context-free sales summaries. |
| **[QuoteSquad](https://github.com/VasuBansal7576/QuoteSquad)** | An evidence-driven multi-agent system for auditing repair and contractor quotes, with PII scrubbing, confidence bands, conflict notes, verification gates, negotiation output, and downloadable reports. |

## More systems work

- **[Alchemyst Agent Console](https://github.com/VasuBansal7576/alchemyst-agent-console)** — an event-log-driven agent UI with ordered and deduplicated WebSocket state, resumable streams, large context inspection, `TOOL_ACK`, and protocol-level race evidence.
- **[Landing Page Preflight Auditor](https://github.com/VasuBansal7576/landing-page-preflight-auditor)** — a real-browser auditor that checks whether a page is safe to put ad spend behind, captures raw network/DOM/trace evidence, and distinguishes pass, risk, and unverified findings. [Open the live report surface](https://vasubansal7576.github.io/landing-page-preflight-auditor/).

## How I think about agents

- **A model is not an agent system.** The runtime around it determines whether tools, state, recovery, and authority remain reliable.
- **Evidence beats confident prose.** Important outputs should be reproducible from traces, citations, fixtures, or provider-backed runs.
- **Autonomy needs boundaries.** Read and investigate broadly; mutate only through explicit policy and approval.
- **Failure is part of the product.** Checkpoints, idempotency, resumability, replay, and honest `inconclusive` states are first-class behavior.
- **A useful agent owns an outcome.** The goal is not another chat wrapper—it is a system that closes a real operational loop.

## What I'm looking for

I'm interested in applied AI and agent-engineering roles where agents are core to the product and I can own systems end to end—from the runtime and integrations to the user-facing proof. I am especially drawn to small, ambitious teams building agent infrastructure, developer tools, operations agents, or vertical AI products.

If you're building something difficult in this space, open an issue in this repository or reach me through GitHub.
