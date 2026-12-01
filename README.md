# AWS Multi-Account Guardrails

A small, governed AWS organization built as code: separate accounts for security and
workloads, preventive guardrails with service control policies, central audit logging,
continuous compliance checks, and a mapping of each control to ISO 27001.

**Status:** In progress — see the [roadmap](#roadmap).

## Organization structure

```mermaid
flowchart TD
    MGMT[Management account] --> SEC[OU: Security]
    MGMT --> WL[OU: Workloads]
    SEC --> LOG[Log archive / audit account]
    WL --> DEV[Dev account]
    WL --> PROD[Prod account]
```

## Guardrails

| Type | Control |
| --- | --- |
| Preventive (SCP) | Deny leaving the organization |
| Preventive (SCP) | Deny disabling CloudTrail or AWS Config |
| Preventive (SCP) | Restrict usage to approved regions |
| Preventive (SCP) | Deny root user actions in member accounts |
| Detective (Config) | S3 public access blocked, EBS encryption, root MFA, CloudTrail enabled, required tags |
| Audit | Organization CloudTrail to a locked-down S3 bucket in the Security OU |
| Cost | AWS Budgets per account and cost anomaly detection |

The mapping of each control to ISO 27001 Annex A lives in `docs/controls.md`.

## Tech stack

AWS Organizations, IAM Identity Center, SCPs, AWS Config, CloudTrail, S3, AWS Budgets,
Terraform, Checkov, GitHub Actions.

## Repository structure

```
.
├── infra/
│   ├── organization/   # OUs, accounts, Identity Center
│   ├── scps/           # Service control policies
│   ├── logging/        # Org trail + log bucket
│   └── config/         # Config rules + aggregator
├── docs/controls.md    # ISO 27001 mapping
└── .github/workflows/
```

## Roadmap

- [ ] Organization design diagram
- [ ] OUs, member accounts and Identity Center permission sets
- [ ] Service control policies, each tested against a blocked action
- [ ] Organization CloudTrail and log archive bucket
- [ ] AWS Config rules and aggregator
- [ ] ISO 27001 control mapping
- [ ] Budgets and cost anomaly alerts
- [ ] Pipeline with plan, apply and Checkov scanning

## Author

**Praise Ademola-Adebisi** — DevOps & AWS Cloud Engineer
[LinkedIn](https://linkedin.com/in/praise-ajanaku)
