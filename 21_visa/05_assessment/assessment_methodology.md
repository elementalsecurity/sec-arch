<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Assessment Methodology

## Purpose

The VISA Assessment Methodology defines how security controls are evaluated for design adequacy, implementation completeness, and operational effectiveness. It provides a structured, repeatable approach to determining whether the security posture of a system meets the requirements identified by the Compliance Determination Engine and the Unified Control Framework.

---

## Assessment Types

VISA uses four assessment types, each suited to different lifecycle phases and objectives:

| Assessment Type | Purpose | When Used | Depth |
|---|---|---|---|
| **Readiness Assessment** | Determine current security posture before a compliance engagement or project | Plan phase, pre-audit | Broad, moderate depth |
| **Design Assessment** | Validate that security architecture meets requirements before build | Design phase | Deep on architecture |
| **Implementation Assessment** | Verify that controls are correctly implemented and configured | Build phase | Deep on configuration |
| **Effectiveness Assessment** | Confirm controls operate as intended and achieve their objective | Operate phase | Deep on outcomes |

---

## Assessment Process

### Step 1: Define Assessment Scope

**Inputs:**
- VISA Context Profile
- Compliance Applicability Matrix (from CDE)
- Control Selection Matrix (from UCF)
- Risk tier classification

**Activities:**
- Identify which UCF control domains are in scope
- Determine which specific controls will be assessed
- Define assessment boundaries (systems, environments, data flows)
- Identify assessment constraints (access limitations, scheduling)
- Determine assessment type (readiness, design, implementation, effectiveness)

**Output:**
- Assessment Scope Document

---

### Step 2: Gather Evidence

**Evidence Categories:**

| Category | Examples |
|---|---|
| **Documentation** | Policies, procedures, standards, architecture diagrams, runbooks |
| **Configuration** | System configurations, firewall rules, IAM policies, encryption settings |
| **Technical Testing** | Vulnerability scans, penetration test results, SAST/DAST reports |
| **Operational Data** | Logs, alerts, metrics, incident reports, change records |
| **Interviews** | Conversations with control owners, operators, and stakeholders |
| **Observation** | Walkthrough of processes, observation of operations |
| **Third-Party Reports** | SOC 2 reports, ISO certificates, penetration test reports from vendors |

**Evidence Quality Criteria:**

| Criterion | Description |
|---|---|
| **Relevant** | Directly addresses the control being assessed |
| **Sufficient** | Enough evidence to form a conclusion |
| **Reliable** | From a trustworthy source, not self-attested without verification |
| **Timely** | Current and within the assessment period |
| **Complete** | Covers the full scope of the control, not just a sample |

---

### Step 3: Evaluate Controls

Each control is evaluated against three dimensions:

#### Dimension 1: Design Adequacy

Does the control, as designed, address the identified risk and meet the requirement?

| Rating | Definition |
|---|---|
| **Adequate** | Control design fully addresses the risk and meets all requirements |
| **Partially Adequate** | Control design addresses some aspects but has gaps |
| **Inadequate** | Control design does not address the risk or meet requirements |
| **Not Designed** | No control design exists for this requirement |

#### Dimension 2: Implementation Completeness

Is the control fully implemented as designed across the entire scope?

| Rating | Definition |
|---|---|
| **Fully Implemented** | Control is deployed across 100% of in-scope systems/processes |
| **Substantially Implemented** | Control is deployed across >80% of scope with minor gaps |
| **Partially Implemented** | Control is deployed across 50-80% of scope |
| **Minimally Implemented** | Control is deployed across <50% of scope |
| **Not Implemented** | Control is not deployed |

#### Dimension 3: Operational Effectiveness

Is the control operating as intended and producing the expected security outcome?

| Rating | Definition |
|---|---|
| **Effective** | Control consistently achieves its security objective; evidence supports |
| **Mostly Effective** | Control achieves objective most of the time with minor exceptions |
| **Partially Effective** | Control achieves objective intermittently; significant exceptions exist |
| **Ineffective** | Control does not achieve its security objective |
| **Not Assessed** | Effectiveness has not been tested |

---

### Step 4: Identify Gaps

Gaps are categorized by type and severity:

**Gap Types:**

| Gap Type | Description | Example |
|---|---|---|
| **Missing Control** | No control exists for a required objective | No MFA implemented despite being required |
| **Design Gap** | Control exists but does not fully address the requirement | MFA only on VPN, not on cloud console |
| **Implementation Gap** | Control designed correctly but not fully deployed | MFA policy exists but 15% of accounts lack enrollment |
| **Effectiveness Gap** | Control deployed but not achieving objective | MFA bypassed through help desk social engineering |
| **Evidence Gap** | Control may be operating but no evidence to demonstrate it | No logging of MFA enforcement events |
| **Scope Gap** | Control applied to some but not all required scope | MFA on production but not staging/dev environments with production data access |

**Gap Severity:**

| Severity | Definition | Expected Response |
|---|---|---|
| **Critical** | Gap creates immediate, exploitable risk to high-value assets or regulatory non-compliance with significant penalties | Remediate within 30 days; interim compensating control within 72 hours |
| **High** | Gap creates significant risk or regulatory exposure | Remediate within 90 days |
| **Medium** | Gap creates moderate risk with limited exposure | Remediate within 180 days |
| **Low** | Gap creates minor risk with minimal exposure | Remediate within 365 days or accept with documentation |

---

### Step 5: Develop Remediation Plan

For each identified gap:

| Field | Description |
|---|---|
| Gap ID | Unique identifier |
| UCF Control Reference | Which UCF control is affected |
| Gap Description | Clear description of what is missing or deficient |
| Gap Type | Missing, Design, Implementation, Effectiveness, Evidence, Scope |
| Gap Severity | Critical, High, Medium, Low |
| Affected Frameworks | Which compliance frameworks are impacted |
| Remediation Action | Specific steps to close the gap |
| Compensating Control | Interim measure while remediation is in progress (if applicable) |
| Remediation Owner | Person or team responsible |
| Target Date | Expected completion date |
| Estimated Effort | Resources required |
| Dependencies | Other work that must complete first |
| Status | Not Started, In Progress, Completed, Risk Accepted |

---

### Step 6: Report and Track

**Assessment Report Structure:**

1. **Executive Summary**: High-level findings, overall posture rating, critical items
2. **Assessment Scope**: What was assessed, assessment type, boundaries
3. **Methodology**: How the assessment was conducted
4. **Findings Summary**: Count by severity and type
5. **Detailed Findings**: Per-control assessment results
6. **Gap Analysis**: Identified gaps with severity and remediation plan
7. **Compliance Impact**: Which framework obligations are affected by gaps
8. **Risk Summary**: Residual risks after current controls
9. **Recommendations**: Prioritized improvement actions
10. **Appendices**: Evidence inventory, control mapping details

---

## Overall Security Posture Rating

Based on assessment results, VISA assigns an overall security posture rating:

| Rating | Definition | Criteria |
|---|---|---|
| **Strong** | Security posture meets or exceeds requirements | No Critical or High gaps; <5% Medium gaps |
| **Adequate** | Security posture meets most requirements | No Critical gaps; <3 High gaps; <15% Medium gaps |
| **Developing** | Security posture has significant gaps | No more than 1 Critical gap in remediation; multiple High gaps |
| **Weak** | Security posture is materially deficient | Multiple Critical or High gaps; significant non-compliance |
| **Critical** | Security posture poses immediate risk | Unmitigated Critical gaps; active compliance violations |

---

## Assessment Scheduling

| Assessment Type | Risk Tier 1 | Risk Tier 2 | Risk Tier 3 | Risk Tier 4 |
|---|---|---|---|---|
| Readiness | At project start and annually | At project start | At project start | Self-assessment |
| Design | Full design review | Design review | Checklist review | Self-service |
| Implementation | Full implementation validation | Focused validation | Spot checks | Self-certification |
| Effectiveness | Quarterly | Semi-annually | Annually | Bi-annually |

---

## Continuous Assessment

For Tier 1 and Tier 2 systems, VISA recommends continuous assessment using:

| Method | Description | Frequency |
|---|---|---|
| Automated compliance scanning | CSPM, vulnerability scanning, config drift detection | Continuous |
| Control metrics dashboards | KPIs for control effectiveness | Real-time |
| Automated evidence collection | Log aggregation, policy compliance reports | Continuous |
| Exception tracking | Active exceptions with expiry and review | Continuous |
| Threat-informed assessment | Re-evaluate controls against current threat intelligence | Monthly |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
