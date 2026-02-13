<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Gap Analysis Template

## Purpose

This template provides a structured format for documenting the results of a VISA security assessment. It captures the current state of controls, identifies gaps against requirements, and tracks remediation through closure.

---

## Section 1: Assessment Information

| Field | Value |
|---|---|
| Assessment ID | [GA-YYYY-NNN] |
| Assessment Date | [Date] |
| Assessment Type | [Readiness / Design / Implementation / Effectiveness] |
| Assessor(s) | [Names and roles] |
| Project/System Name | [Name] |
| Risk Tier | [Tier 1 / Tier 2 / Tier 3 / Tier 4] |
| Applicable Frameworks | [List from CDE output] |
| Assessment Scope | [Description of boundaries] |
| Overall Posture Rating | [Strong / Adequate / Developing / Weak / Critical] |

---

## Section 2: Findings Summary

| Severity | Gaps Found | Remediated | In Progress | Risk Accepted | Open |
|---|---|---|---|---|---|
| Critical | | | | | |
| High | | | | | |
| Medium | | | | | |
| Low | | | | | |
| **Total** | | | | | |

---

## Section 3: Gap Register

### Gap Entry Template

Repeat this block for each identified gap:

---

#### Gap [GA-YYYY-NNN-001]

| Field | Value |
|---|---|
| **UCF Control** | [UCF-XX-YYY: Control Name] |
| **Gap Type** | [Missing Control / Design / Implementation / Effectiveness / Evidence / Scope] |
| **Gap Severity** | [Critical / High / Medium / Low] |
| **Description** | [Clear description of the gap] |
| **Affected Systems** | [Systems, environments, or processes affected] |
| **Affected Frameworks** | [Which compliance frameworks are impacted] |
| **Current State** | [What exists today, if anything] |
| **Required State** | [What is needed to close the gap] |
| **Risk if Unmitigated** | [Business and technical risk of leaving the gap open] |
| **Compensating Control** | [Interim measure, if any] |
| **Remediation Action** | [Specific steps to close the gap] |
| **Remediation Owner** | [Name / Team] |
| **Target Date** | [Date] |
| **Estimated Effort** | [Hours / Days / Sprints] |
| **Dependencies** | [Other work or resources required] |
| **Status** | [Not Started / In Progress / Completed / Risk Accepted] |
| **Closure Evidence** | [What will demonstrate the gap is closed] |
| **Closure Date** | [Date when resolved] |
| **Verified By** | [Assessor who confirmed closure] |

---

## Section 4: Compliance Impact Matrix

Map gaps to specific compliance framework requirements:

| Gap ID | UCF Control | NIST 800-53 | ISO 27001 | PCI DSS | HIPAA | GDPR | SOC 2 | Other |
|---|---|---|---|---|---|---|---|---|
| [ID] | [Control] | [Reference] | [Reference] | [Reference] | [Reference] | [Reference] | [Reference] | [Reference] |

---

## Section 5: Risk Acceptance Register

For gaps where risk acceptance is the chosen treatment:

| Gap ID | Risk Description | Business Justification | Accepting Authority | Acceptance Date | Review Date | Conditions |
|---|---|---|---|---|---|---|
| [ID] | [Risk] | [Why accepted] | [Name/Title] | [Date] | [Date] | [Any conditions on acceptance] |

---

## Section 6: Remediation Prioritization

Recommended remediation sequence based on risk, effort, and dependencies:

| Priority | Gap ID | Severity | Effort | Dependencies | Rationale |
|---|---|---|---|---|---|
| 1 | [ID] | [Sev] | [Effort] | [Deps] | [Why this order] |
| 2 | [ID] | [Sev] | [Effort] | [Deps] | [Why this order] |
| 3 | [ID] | [Sev] | [Effort] | [Deps] | [Why this order] |

---

## Section 7: Assessment Sign-Off

| Role | Name | Signature | Date |
|---|---|---|---|
| Lead Assessor | | | |
| System Owner | | | |
| Security Architecture | | | |
| Compliance/GRC | | | |
| Risk Management | | | |

---

## Section 8: Reassessment Schedule

| Reassessment Type | Planned Date | Trigger |
|---|---|---|
| Gap closure verification | [Date] | After remediation target dates |
| Full reassessment | [Date] | Annual or after material change |
| Focused reassessment | [Date] | After new framework applicability |

---

## Appendix A: Evidence Inventory

| Evidence ID | Description | Type | Source | Date Collected | Gap Reference |
|---|---|---|---|---|---|
| [ID] | [Description] | [Doc/Config/Test/Data] | [Source] | [Date] | [Gap ID(s)] |

---

## Appendix B: Control Assessment Detail

Full per-control assessment results:

| UCF Control ID | Control Name | Design Adequacy | Implementation | Effectiveness | Gap ID(s) | Notes |
|---|---|---|---|---|---|---|
| [ID] | [Name] | [Rating] | [Rating] | [Rating] | [If any] | [Notes] |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
