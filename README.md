# CloudGuard | Cloud Security Alert Triage

**Understand the risk. Investigate the evidence. Take the right action.**

CloudGuard is a proposed cloud security alert triage experience designed to help security engineers prioritise alerts, investigate supporting evidence and manage resolution through a controlled, auditable workflow.

## Problem

Security engineers often face large volumes of alerts across multiple cloud accounts and environments. Severity labels alone may not communicate the actual business risk, while missing context and fragmented investigation workflows slow down resolution.

CloudGuard brings alert prioritisation, investigation and resolution into one connected experience.

## Target User

**Primary persona:** Cloud Security Engineer managing alerts across multiple cloud providers, accounts and environments.

## Product Workflow

| Screen | Purpose |
|---|---|
| Alert Workspace | Review, filter and prioritise alerts using risk context |
| Investigation & Evidence | Examine affected resources, supporting evidence and potential impact |
| Remediation & Resolution | Manage recommendations, approval, verification and audit history |

## Key Product Decisions

- Prioritisation considers severity, asset criticality, environment and exposure.
- The interface explains why an alert is prioritised.
- Verified evidence is separated from suggested recommendations.
- Sensitive remediation requires human approval.
- Resolution decisions and verification are recorded for auditability.
- Automated remediation is deferred from the initial release.

## Design Screenshots

### 1. Alert Workspace
![Alert Workspace](design/01-alert-workspace.png)

### 2. Investigation & Evidence
![Investigation and Evidence](design/02-investigation-evidence.png)

### 3. Remediation & Resolution
![Remediation and Resolution](design/03-remediation-resolution.png)

## Prototype

See [Figma Prototype](design/figma-link.md).

## Documentation

- [Problem Statement & User Persona](docs/problem-statement.md)
- [Product Design & Prioritisation](docs/product-writeup.md)
- [Development Action Items](docs/development-action-items.md)

## Success Metrics

The primary success metric is reduced median Mean Time to Resolve (MTTR) for actionable alerts.

Supporting metrics include Mean Time to Acknowledge (MTTA), alert assignment rate, false-positive rate and reopened-alert rate.

## Prototype Scope

This submission demonstrates a product concept using synthetic data. It is not a live cloud security platform and does not execute real infrastructure changes.
