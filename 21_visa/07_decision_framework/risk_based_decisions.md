<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Risk-Based Decision Framework

## Purpose

Security architecture requires constant decision-making under uncertainty. The VISA Risk-Based Decision Framework provides a structured approach for making, documenting, and governing security decisions. It ensures that tradeoffs are explicit, risk acceptance is informed, and exceptions are tracked through resolution.

---

## Decision Categories

VISA recognizes five categories of security decisions:

| Category | Description | Example |
|---|---|---|
| **Control Selection** | Choosing which controls to implement and at what depth | Selecting MFA type: TOTP vs. FIDO2 vs. push notification |
| **Architecture Tradeoff** | Balancing security against other quality attributes | Performance vs. encryption overhead on internal traffic |
| **Risk Acceptance** | Accepting a known risk when remediation is not feasible or proportional | Accepting a medium-severity vulnerability in a system nearing EOL |
| **Exception** | Granting a temporary deviation from policy or standard | Allowing legacy system to operate without MFA during migration |
| **Compliance Interpretation** | Determining how a regulatory requirement applies to a specific context | Whether GDPR Article 17 (right to erasure) applies to blockchain-stored data |

---

## Decision-Making Process

### Step 1: Frame the Decision

| Element | Description |
|---|---|
| Decision Statement | Clear, specific statement of what needs to be decided |
| Context | Business context, technical context, and constraints |
| Stakeholders | Who is affected and who must be consulted |
| Urgency | Timeline for the decision |
| Risk Tier | The risk tier of the system or project involved |

### Step 2: Identify Options

For each decision, identify at least two options (including the status quo if applicable):

| Element | Description |
|---|---|
| Option Name | Short descriptive name |
| Description | What this option entails |
| Security Impact | How this option affects security posture |
| Compliance Impact | How this option affects compliance obligations |
| Business Impact | How this option affects business operations, cost, or performance |
| Implementation Effort | Resources required to implement |
| Residual Risk | Risk remaining after this option is implemented |

### Step 3: Analyze Risk

For each option, assess risk using the VISA risk scoring model:

**Likelihood Scale:**

| Score | Level | Definition |
|---|---|---|
| 5 | Almost Certain | Expected to occur in most circumstances |
| 4 | Likely | Will probably occur in most circumstances |
| 3 | Possible | Might occur at some time |
| 2 | Unlikely | Could occur at some time |
| 1 | Rare | May occur only in exceptional circumstances |

**Impact Scale:**

| Score | Level | Financial | Operational | Reputational | Regulatory |
|---|---|---|---|---|---|
| 5 | Critical | >$10M or >5% revenue | Complete service loss | National/international media, loss of major customers | Regulatory sanctions, loss of license |
| 4 | Major | $1M-$10M | Major service degradation | Regional media, customer attrition | Regulatory investigation, significant fines |
| 3 | Moderate | $100K-$1M | Partial service impact | Industry awareness, some customer concern | Audit findings, corrective action plans |
| 2 | Minor | $10K-$100K | Minimal service impact | Internal awareness only | Minor compliance gaps |
| 1 | Negligible | <$10K | No service impact | No external awareness | No compliance impact |

**Risk Score**: Likelihood x Impact

| Risk Score | Level | Treatment |
|---|---|---|
| 20-25 | Critical | Must be mitigated; no acceptance without CISO/Board approval |
| 12-19 | High | Should be mitigated; acceptance requires VP/CISO approval |
| 6-11 | Medium | Mitigate or accept with documented justification; Director approval |
| 1-5 | Low | Accept or mitigate based on cost-benefit; Manager approval |

### Step 4: Make the Decision

Decisions are made by the appropriate authority based on risk level:

| Risk Level | Decision Authority | Consultation Required |
|---|---|---|
| Critical | CISO or Board/Risk Committee | Legal, Compliance, Business Unit Executive |
| High | VP of Security or CISO | Compliance, Business Unit Director |
| Medium | Security Architecture Director/Manager | Compliance (if regulatory impact) |
| Low | Security Architect | Project team |

### Step 5: Document the Decision

Every security decision with risk implications must be documented using the Architecture Decision Record (ADR) format:

---

## Security Decision Record Template

### SDR-[YYYY]-[NNN]: [Decision Title]

**Date:** [Date]
**Status:** [Proposed / Accepted / Deprecated / Superseded]
**Decision Authority:** [Name, Title]
**Risk Level:** [Critical / High / Medium / Low]
**Related UCF Controls:** [Control IDs]
**Related Compliance Frameworks:** [Framework names]

#### Context
[What is the situation that requires a decision? What constraints exist?]

#### Decision
[What was decided?]

#### Options Considered

| Option | Security Impact | Compliance Impact | Business Impact | Residual Risk |
|---|---|---|---|---|
| Option A | [Impact] | [Impact] | [Impact] | [Risk score] |
| Option B | [Impact] | [Impact] | [Impact] | [Risk score] |
| Option C | [Impact] | [Impact] | [Impact] | [Risk score] |

#### Rationale
[Why was this option chosen over others?]

#### Consequences
- [Positive consequence 1]
- [Positive consequence 2]
- [Negative consequence / tradeoff 1]
- [Residual risk description]

#### Conditions and Constraints
- [Any conditions on the decision]
- [Compensating controls required]
- [Review or expiry date]

#### Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| [Authority] | [Name] | [Approve/Reject] | [Date] |

---

## Exception Management

### Exception Process

When a project or system cannot meet a required control, a formal exception must be requested:

1. **Request**: Exception requester documents the gap, reason, compensating controls, and proposed duration
2. **Assessment**: Security architecture assesses the risk of the exception
3. **Review**: Compliance assesses the regulatory impact
4. **Approval**: Decision authority approves or rejects based on risk level
5. **Conditions**: If approved, conditions and compensating controls are defined
6. **Monitoring**: Exception is actively monitored for the duration
7. **Expiry**: Exception expires on the defined date; must be re-evaluated to continue

### Exception Record Template

| Field | Value |
|---|---|
| Exception ID | [EXC-YYYY-NNN] |
| Requestor | [Name, Title] |
| System/Project | [Name] |
| UCF Control(s) | [Control IDs that cannot be met] |
| Compliance Impact | [Which frameworks are affected] |
| Reason | [Why the control cannot be met] |
| Risk Assessment | [Risk score and description] |
| Compensating Controls | [What interim measures are in place] |
| Duration | [Start date to end date] |
| Remediation Plan | [How the exception will be eliminated] |
| Approval Authority | [Name, Title] |
| Approval Date | [Date] |
| Review Schedule | [How often the exception is reviewed] |
| Status | [Active / Expired / Remediated / Renewed] |

### Exception Governance

| Governance Rule | Description |
|---|---|
| Maximum Duration | 12 months for High risk; 6 months for Critical risk; must be re-approved to extend |
| Compensating Controls | Required for all High and Critical risk exceptions |
| Review Frequency | Monthly for Critical; Quarterly for High; Semi-annually for Medium |
| Reporting | All active exceptions reported to CISO monthly; to Board quarterly |
| Escalation | Exceptions exceeding 2 renewals escalated to CISO for remediation mandate |
| No Permanent Exceptions | Exceptions are temporary; permanent gaps require control redesign |

---

## Risk Acceptance Governance

### Principles

1. **Informed acceptance**: Risk acceptance is only valid when the accepting authority understands the risk
2. **Proportional authority**: Higher risks require higher-level approval
3. **Time-bound**: All risk acceptances have an expiry date and must be reviewed
4. **Documented**: Risk acceptance is formally documented with rationale
5. **Compensated**: Accepted risks should have compensating controls where feasible
6. **Monitored**: Accepted risks are actively monitored for changes in threat landscape

### Risk Acceptance Decision Tree

```
Is the risk Critical (20-25)?
├── Yes → Can it be mitigated?
│   ├── Yes → Mitigate (no acceptance for Critical risks without Board approval)
│   └── No → Escalate to Board with compensating controls proposal
│
└── No → Is the risk High (12-19)?
    ├── Yes → Can it be mitigated cost-effectively?
    │   ├── Yes → Mitigate
    │   └── No → CISO accepts with compensating controls; 12-month max
    │
    └── No → Is the risk Medium (6-11)?
        ├── Yes → Mitigate or accept with Director approval
        │
        └── No → Low risk (1-5)
            └── Accept with Manager approval and documentation
```

---

## Decision Audit Trail

VISA maintains a complete audit trail of all security decisions:

| Tracked Element | Retention |
|---|---|
| Security Decision Records | Life of system + 3 years |
| Exception Records | 7 years after closure |
| Risk Acceptance Records | 7 years after closure |
| Decision Review Meeting Minutes | 3 years |
| Change in Decision Status | Indefinite (append-only log) |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
