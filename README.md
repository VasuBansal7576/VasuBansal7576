# Vasu Bansal

I build AI agents and fix the problems that make them difficult to operate.
My work focuses on runtime reliability, tool integrations, code analysis, and clear feedback for users.

## Recent open-source work

- **OpenClaw: remote configuration feedback, merged.** Reproduced a UI action that opened a file on the Gateway computer but left the remote browser silent.
  Added success feedback and verified real Gateway behavior, failure cases, repeated actions, and clipboard behavior.
  [PR #138757](https://github.com/openclaw/openclaw/pull/138757)
- **Graphify: JS/TS extraction performance, open.** Changed parse-tree lifetimes and syntax-node indexing.
  A recorded 34,432-file OpenClaw extraction ran 3.66x faster with byte-identical graph output.
  This is a single before/after pair on macOS; the full benchmark predates the current-base port.
  [PR #3353, measurements and limitations](https://github.com/Graphify-Labs/graphify/pull/3353)
- **Graphify: dependency retention, open.** Fixed external dependencies disappearing during unchanged incremental scans, with real CLI regressions and upgrade instructions.
  [PR #3342](https://github.com/Graphify-Labs/graphify/pull/3342)
- **OpenClaw: Copilot tenant ownership, open.** Added tenant-scoped credential sharing checks so Doctor repair preserves another tenant's credential.
  Includes persisted-store tests and passing CI; real-provider validation remains outstanding.
  [PR #139131](https://github.com/openclaw/openclaw/pull/139131)

Earlier merged contributions to **Aden Hive** include [shared MCP connections](https://github.com/aden-hive/hive/pull/6534), [Unix/SSE transports](https://github.com/aden-hive/hive/pull/6531), and [MiniMax provider fallback](https://github.com/aden-hive/hive/pull/5896).

## A project to explore

[PaywallProof](https://github.com/VasuBansal7576/PaywallProof) checks whether subscription state and paid-feature access agree across the API, browser, and application state.
Its recorded Polar sandbox lifecycle passed 12/12 assertions across free access, checkout, cancellation, expiry, and cleanup.
It remains a local, single-operator MVP.
[Demo](https://youtu.be/z-bXuMFx9lQ) · [Verification and limits](https://github.com/VasuBansal7576/PaywallProof/blob/main/docs/verification.md)

## Working interests

Python and TypeScript, agent runtimes, MCP, durable workflows, evaluation, and customer engineering.
I use AI coding tools extensively and distinguish recorded runtime results from mocks, local replay, and unverified claims.

## Contact

[Email](mailto:bansalv8198@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vasu-bansal-994711233)
