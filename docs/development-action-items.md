# CloudGuard: Development Action Items

The following items translate the proposed alert triage experience into an initial engineering plan.

## 1. Alert Ingestion and Normalisation
- Identify the initial cloud alert sources to support.
- Build ingestion APIs or connectors for selected providers.
- Map incoming alerts into a common internal data model.
- Preserve source alert IDs, timestamps and original evidence.
- Define a consistent internal severity mapping.

## 2. Prioritisation and Alert Workspace
- Implement filtering by severity, provider, account, environment, status and owner.
- Incorporate asset criticality and exposure into prioritisation.
- Provide an explainable reason for each prioritisation decision.
- Support alert assignment, reassignment and status changes.
- Add pagination and search for large alert volumes.

## 3. Investigation and Evidence
- Create an alert detail API for affected resources and configurations.
- Store evidence references and detection timestamps.
- Distinguish verified evidence from generated recommendations.
- Display business impact and investigation history.
- Record updates made during investigation.

## 4. Approval and Remediation Workflow
- Implement role-based permissions for approval and execution.
- Prevent sensitive remediation actions while approval is pending.
- Record approval decisions, approver identity and timestamps.
- Track Proposed, Approved, Executed and Verified states separately.
- Require verification evidence before marking an alert as remediated.
- Support Risk accepted and False positive outcomes with mandatory notes.

## 5. Audit, Security and Reliability
- Maintain an append-only audit history for important workflow events.
- Protect cloud credentials using secure secrets management.
- Apply least-privilege access to cloud integrations.
- Protect sensitive resource information through access controls.
- Add error handling, retries and monitoring for ingestion services.

## 6. Testing and Validation
- Test severity mapping and prioritisation rules.
- Validate role-based access and approval restrictions.
- Test incomplete, failed and repeated remediation attempts.
- Verify that audit records capture the correct user and action.
- Conduct usability testing with cloud security engineers.

## Suggested Implementation Sequence

**Phase 1:** Alert ingestion, normalised data model, alert workspace and filters.

**Phase 2:** Investigation details, evidence handling, ownership and audit history.

**Phase 3:** Approval workflow, remediation tracking, verification and outcome management.

**Future:** Additional cloud providers, advanced risk scoring and carefully controlled remediation automation.

The prototype uses synthetic data. These action items describe proposed development work, not integrations or capabilities already implemented.
