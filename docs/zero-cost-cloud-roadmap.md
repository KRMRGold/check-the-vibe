---
title: Zero-cost cloud multiplayer roadmap
status: proposed
---

# Check the Vibe — Resource-conscious cloud engineering

## Goal

Implement the existing design's online sessions and Jackbox-style party mode as a practical Google Cloud portfolio case study. Target $0 recurring infrastructure cost without sacrificing useful functionality, security or maintainability. Demonstrate cost per successful game, capacity and tradeoffs rather than treating free hosting as an achievement by itself.

This is future work, not an implemented architecture. Preserve the desktop/local library, decks and offline experience described in [the design](../design-doc.md).

## Proposed architecture

- Keep the existing Electron desktop host and local SQLite data. Explore a lightweight browser participant client hosted on Cloudflare or Firebase Hosting.
- Evaluate Firebase Spark with Firestore real-time listeners and supported authentication for room membership, turn state, submissions, voting and shared deck references. Keep paid billing disabled.
- Synchronize only necessary metadata and game state, not audio files. Respect music provider terms and keep personal collections private by default.
- Compare Firebase Realtime Database and a local-network-only mode before committing to Firestore. Keep the transport separable from game rules.
- Use local Firebase emulators to test authentication, rules and session behavior before deploying. Verify current service eligibility, quotas and account requirements before setup.
- Treat Cloud Run, Docker, Artifact Registry, IAM, Cloud Build, Secret Manager and monitoring as optional later learning targets. Cloud Run free allowances are not hard spending caps; do not enable billing or provision paid resources without a separate decision.

## Capacity and cost model

Illustrative Firestore model: P players, R rounds, G games/day, one write per player per round, each write observed by P players. Writes = P × R × G; reads = P² × R × G. At 5 players, 25 rounds and 54 games/day this gives 6,750 writes and 33,750 reads/day before overhead. Compare against the published daily free quotas (historically 20,000 writes and 50,000 reads; recheck before implementation). Include host listeners, initial snapshots, reconnects, security-rule dependent reads, room setup, cleanup, bandwidth and storage. Daily games are not a concurrency benchmark.

Measure actual operations per game, peak concurrent rooms, latency, error rate, storage and network usage. Model a safety margin and graceful quota exhaustion. Compare alternative data layouts, bounded listeners, compact state and event-driven updates; avoid polling and unbounded history. Define a cost-per-game model for a hypothetical paid deployment and identify when spending becomes justified.

## Security and reliability

Use deny-by-default rules, authenticated room membership, host permissions, validated state transitions, bounded document sizes and tested access restrictions. Room codes are discovery mechanisms, not authorization. Assess abuse, quota exhaustion, cheating and concurrent writes; do not claim client-side validation provides authoritative security. If the free architecture cannot enforce a required invariant, document the limitation and evaluate alternatives. Preserve local play when cloud services are unavailable. Minimize retained personal data and design explicit session cleanup compatible with free-tier capabilities.

## Future milestones

1. Inspect existing session/game implementation and define minimal host/phone flow and acceptance criteria.
2. Prototype one room and turn synchronization using local emulators; test unauthorized access, reconnects, concurrent submissions and quota-failure behavior.
3. Compare measured resource use across candidate architectures and select the simplest viable option.
4. Deploy a limited free-tier demo only after verifying billing settings and quotas; measure real usage and document limitations.
5. Publish a portfolio case study with architecture diagram, reproducible tests, measured cost/capacity, security decisions, tradeoffs and optional interactive cost calculator.
6. Optionally explore a containerized backend locally and compare its operational complexity and hypothetical cost with Spark. No automatic paid migration.

## Portfolio evidence

Show the working multiplayer flow, architecture and decision records, measured usage, test results, cost assumptions and date of verification. Distinguish actual deployed experience from proposals and local experiments. Explain why the chosen architecture is appropriate and when a paid service would improve reliability or scale. The broader principle is to deliver useful software with minimal unnecessary infrastructure and financial overhead, not to insist that all production systems must be free.

## References

- https://firebase.google.com/pricing
- https://firebase.google.com/docs/firestore/quotas
- https://firebase.google.com/docs/emulator-suite
- https://firebase.google.com/docs/firestore/security/get-started
- https://cloud.google.com/run/pricing
- https://cloud.google.com/free

Pricing and quotas must be reverified before implementation. No cloud deployment, billing change or implementation is authorized by this roadmap.
