# CloudGuard: Product Design & Prioritisation

## 1. Product Overview

CloudGuard is a cloud security alert triage platform that helps security engineers identify high-risk alerts, investigate supporting evidence and manage resolution through an accountable workflow.

The product follows three stages:

1. **Alert Workspace:** Identify and prioritise alerts.
2. **Investigation & Evidence:** Understand the affected resource, validate evidence and assess business impact.
3. **Remediation & Resolution:** Review recommendations, obtain approval, verify outcomes and maintain an audit trail.

## 2. Key Features

### Context-aware alert prioritisation
Alerts are prioritised using multiple signals:
- Source severity.
- Asset criticality.
- Production or development environment.
- Resource exposure.
- Available evidence and potential business impact.

The interface also explains why an alert has been prioritised, helping engineers understand the reasoning rather than relying on a severity label alone.

### Evidence-led investigation
Each alert provides resource details, supporting evidence, potential impact and an activity timeline. Verified evidence is clearly separated from suggested recommendations.

### Controlled remediation
CloudGuard presents recommended actions and their potential operational impact. Sensitive actions require human approval before execution. Engineers can record the decision, verify the result and retain an audit history.

## 3. Feature Prioritisation

| Priority | Features | Reason |
|---|---|---|
| P0 | Alert inbox, filters, prioritisation, investigation details, ownership and resolution tracking | Essential to the core triage workflow |
| P1 | Remediation recommendations, approval workflow and activity timeline | Improves decision-making and accountability |
| P2 | Automated remediation and advanced integrations | Valuable later, but requires stronger safeguards and operational maturity |

For the first release, the focus is on helping engineers make informed decisions. Automatic changes to cloud infrastructure are deliberately deferred.

## 4. Important Product Trade-offs

- **Context over severity alone:** A high-severity alert on a low-impact development resource may need different treatment from an exposed production asset.
- **Evidence before recommendations:** Engineers should be able to inspect supporting evidence before acting on a suggested fix.
- **Human approval for sensitive actions:** Reduces the risk of disrupting production workloads.
- **Auditability from the start:** Decisions, approvals and resolution outcomes should be traceable.

## 5. Success Metrics

The primary success metric is **reduction in median Mean Time to Resolve (MTTR) for actionable alerts**.

Supporting metrics:
- Mean Time to Acknowledge (MTTA).
- Percentage of alerts assigned to an owner.
- Unassigned alert rate.
- False-positive rate.
- Percentage of resolved alerts reopened.

Metrics should be measured against a baseline before setting improvement targets. A reduction in resolution time should not come at the cost of incorrect closures or increased reopened alerts.

## 6. Scope of the Prototype

This submission demonstrates the proposed user experience using synthetic alert data. It does not represent a live cloud integration or perform actual infrastructure remediation.
