# Orchestrator State Machine — MOD-001

**Version:** 2.0.0  
**Ticket:** PROJ-4

---

## States

| State | Description |
|---|---|
| IDLE | No active pipeline. Waiting for trigger event. |
| PLANNING | Analyzing commit, classifying risk, building execution plan. |
| BUILDING | CI/CD pipeline executing build, lint, static analysis. |
| TESTING | Unit, integration, performance, contract tests running. |
| STAGING | Deployed to staging. Canary traffic analysis in progress. |
| DEPLOYING | Production deployment executing (Blue-Green cutover). |
| MONITORING | Post-deployment health monitoring window active. |
| ROLLBACK | Automated rollback to last known good state executing. |
| ESCALATED | Human operator intervention required. All autonomous actions suspended. |

---

## State Transition Table

| From | To | Trigger | Guard Condition |
|---|---|---|---|
| IDLE | PLANNING | new_commit_detected | Valid webhook signature |
| PLANNING | BUILDING | plan_validated | Risk classification complete |
| BUILDING | TESTING | build_success | All artifacts signed and pushed to registry |
| TESTING | STAGING | all_tests_passed | Coverage >= 85%, no critical CVEs, perf delta < 5% |
| STAGING | DEPLOYING | staging_health_confirmed AND approval_gate_cleared | Canary error rate < 1%, observation window complete |
| DEPLOYING | MONITORING | deployment_success | Health checks passing on new deployment slot |
| MONITORING | IDLE | monitoring_window_complete | No anomalies detected in observation window |
| ANY | ROLLBACK | failure_threshold_exceeded OR anomaly_detected | Rollback path validated |
| ANY | ESCALATED | confidence_below_threshold OR critical_failure OR self_improvement_boundary_breach | Always allowed |
| ROLLBACK | IDLE | rollback_complete | Previous known-good state restored and verified |
| ROLLBACK | ESCALATED | rollback_failure | Human intervention required |
| ESCALATED | IDLE | human_operator_resolved | Manual sign-off recorded in audit log |

---

## Escalation Triggers (Full List)

| Trigger | Category | Action |
|---|---|---|
| confidence_score < 0.92 | Autonomy Boundary | ESCALATED |
| critical_failure | System Health | ESCALATED |
| self_improvement_scope_change | Safety Boundary | ESCALATED |
| rollback_failure | Recovery Failure | ESCALATED |
| security_policy_modification_detected | Security | ESCALATED |
| infrastructure_cost_delta > 20% | Resource Governance | ESCALATED |
| new_external_integration_detected | Scope Boundary | ESCALATED |
| critical_CVE_detected | Security | ESCALATED (pipeline halted) |
| secrets_exposed | Security | ESCALATED (pipeline halted) |
