# Architecture Overview — Fully Autonomous AI Office v2.0

**Version:** 2.0.0  
**Ticket:** PROJ-4

---

## Pattern

**Event-Driven Microservices with Centralized Orchestration**

All subsystems communicate via asynchronous events. The Central Orchestrator (MOD-001) is the single source of truth for system state. No module may take autonomous action without an event authorization token issued by the Orchestrator.

---

## Deployment Model

**Containerized — Docker Swarm (primary) / Kubernetes (adapter available)**

- All modules run as isolated containers
- Resource quotas enforced at container runtime level
- Private image registry with cosign image signing
- Immutable infrastructure: no in-place mutations on production nodes

---

## Autonomy Level

**L4 — High Autonomy with Human Escalation Gates**

| Level | Description |
|---|---|
| L1 | Human executes all actions |
| L2 | Human approves every action |
| L3 | Human approves high-risk actions |
| L4 | System autonomous; human gates on critical boundaries |
| L5 | Fully autonomous (not implemented — out of scope) |

This system operates at L4. The system autonomously manages the full SDLC pipeline for LOW and MEDIUM risk changes. HIGH and CRITICAL risk changes, self-improvement scope changes, and confidence-below-threshold states always escalate to a human operator.

---

## Data Flow Summary

1. Git event received → MOD-002 validates HMAC-SHA256 signature
2. Commit analyzed, risk classified → event dispatched to MOD-001
3. Orchestrator transitions state machine IDLE → PLANNING
4. Plan validated → BUILDING (MOD-003 triggered)
5. Build success → TESTING (unit, integration, performance, contract)
6. All tests pass → STAGING (canary at 10% traffic, 15-min observation)
7. Staging healthy + approval gate cleared → DEPLOYING (Blue-Green)
8. Deployment success → MONITORING
9. Any failure threshold exceeded → ROLLBACK
10. Confidence below threshold / critical failure → ESCALATED (human required)
