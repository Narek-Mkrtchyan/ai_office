# MOD-001: Central Orchestrator

**Version:** 2.0.0  
**Ticket:** PROJ-4

---

## Overview

| Property | Value |
|---|---|
| Module ID | MOD-001 |
| Name | Central Orchestrator |
| Technology | Python 3.11, Celery, Redis |
| Responsibility | Coordinate all autonomous subsystems, enforce policy, manage state machine |

---

## Responsibilities

1. Receive and validate events from all subsystem modules
2. Maintain authoritative pipeline state machine
3. Issue authorization tokens for all autonomous actions
4. Evaluate approval gates before state transitions to DEPLOYING
5. Enforce escalation policy
6. Write immutable audit log entries for all decisions
7. Manage Celery task queue and worker pool
8. Expose read-only status API for observability

---

## Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Runtime | Python 3.11 | Core orchestration logic |
| Task Queue | Celery | Async task dispatch and worker management |
| State Store | Redis 7.x | Pipeline state, event queue, distributed lock |
| Audit Log | Append-only PostgreSQL table + S3 archive | Immutable decision record |
| API | FastAPI | Internal status/control REST API |
| Config | YAML + environment variables | Runtime configuration |
