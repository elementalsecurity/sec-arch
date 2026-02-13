<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Lifecycle Deliverables

## Purpose

This document defines the security artifacts that VISA produces at each lifecycle phase. Every deliverable has a defined purpose, audience, format, and ownership. These deliverables create the audit trail, evidence base, and institutional knowledge that support compliance, risk management, and continuous improvement.

---

## Deliverables by Lifecycle Phase

### Phase 1: PLAN

| Deliverable | Description | Owner | Audience | Format |
|---|---|---|---|---|
| **VISA Context Profile** | Project security context including sector, geography, data types, deployment model, and risk tier | Security Architect | Project Team, Compliance | Structured template |
| **Compliance Applicability Matrix** | Output of the CDE identifying all applicable frameworks | Security Architect | Compliance, Legal, Project Team | Matrix/table |
| **Data Classification Register** | Inventory of data types with classification levels | Data Owner | Security, Compliance, Development | Register/table |
| **Preliminary Risk Assessment** | High-level risk identification based on project context | Security Architect | Project Sponsor, Risk Committee | Risk register |
| **Security Requirements Specification** | Security and compliance requirements for the project | Security Architect | Development Team, QA | Requirements document |
| **Third-Party Dependency Inventory** | Catalog of third-party services, libraries, and integrations | Project Lead | Security, Procurement | Inventory list |

### Phase 2: DESIGN

| Deliverable | Description | Owner | Audience | Format |
|---|---|---|---|---|
| **Threat Model** | Systematic analysis of threats, attack vectors, and mitigations | Security Architect | Development Team, Security | STRIDE/PASTA/LINDDUN output |
| **Control Selection Matrix** | UCF controls selected for the project with compliance mappings | Security Architect | Compliance, Development | Matrix/table |
| **Security Architecture Design Document** | Security architecture overlaying the solution architecture | Security Architect | Development Team, Architecture Board | Architecture document with diagrams |
| **Architecture Decision Records (ADRs)** | Documented security design decisions with context, options, and rationale | Security Architect | Architecture Board, Future Maintainers | ADR template |
| **Data Flow Diagrams (Security Annotated)** | Data flows with trust boundaries, encryption points, and access controls | Security Architect | Development Team | Diagram |
| **Monitoring and Detection Plan** | Logging, alerting, and detection requirements | Security Architect / SecOps | SOC, Development Team | Plan document |
| **Security Design Review Report** | Formal review findings and recommendations | Review Board | Project Team, Architecture Board | Review report |

### Phase 3: BUILD

| Deliverable | Description | Owner | Audience | Format |
|---|---|---|---|---|
| **Security Testing Reports** | SAST, DAST, SCA, and penetration test results | Security Testing | Development Team, Security | Testing reports |
| **Configuration Validation Report** | Verification of security configurations against baselines | Security Engineer | Security, Operations | Validation report |
| **Compliance Evidence Package** | Artifacts demonstrating control implementation | Security Architect | Compliance, Auditors | Evidence repository |
| **Remediation Tracker** | Tracking of security findings through remediation | Security Lead | Development Team, Management | Tracker/board |
| **Security Acceptance Criteria** | Criteria that must be met before production deployment | Security Architect | QA, Release Management | Acceptance checklist |
| **Risk Acceptance Documentation** | Formal acceptance of residual risks with justification | Risk Owner | Risk Committee, Compliance | Risk acceptance form |
| **Secure Configuration Baselines** | Documented secure configurations for all components | Security Engineer | Operations, Development | Configuration documents |

### Phase 4: OPERATE

| Deliverable | Description | Owner | Audience | Format |
|---|---|---|---|---|
| **Security Monitoring Dashboard** | Real-time and trend security metrics | SOC / SecOps | Security Leadership, Operations | Dashboard |
| **Control Effectiveness Reports** | Periodic assessment of control operation and outcomes | Security Architect | Risk Committee, Compliance | Assessment report |
| **Compliance Status Reports** | Per-framework compliance posture reporting | Compliance | Management, Auditors, Board | Status report |
| **Vulnerability Management Reports** | Vulnerability discovery, prioritization, and remediation tracking | Vulnerability Mgmt | Security, Operations, Development | Reports |
| **Incident Response Reports** | Post-incident documentation and analysis | Incident Commander | Management, Legal, Regulators (if applicable) | IR report |
| **Access Review Reports** | Periodic access review findings and remediation | IAM Team | Security, HR, Compliance | Review report |
| **Audit Evidence Packages** | Evidence prepared for internal and external audits | Compliance | Auditors | Evidence repository |
| **Threat Intelligence Briefings** | Sector-specific threat updates relevant to the system | Threat Intel | Security Team, Architecture | Briefing document |

### Phase 5: IMPROVE

| Deliverable | Description | Owner | Audience | Format |
|---|---|---|---|---|
| **Improvement Plan** | Prioritized security improvements based on operational experience | Security Architect | Management, Development, Operations | Plan document |
| **Lessons Learned Report** | Analysis of incidents, near-misses, and operational issues | Security Architect | Project Teams, Management | Report |
| **Updated Threat Model** | Revised threat model reflecting current threat landscape | Security Architect | Development Team, Security | Updated threat model |
| **Regulatory Change Impact Assessment** | Assessment of how new or changed regulations affect the system | Compliance | Legal, Security, Management | Impact assessment |
| **Maturity Assessment Report** | VISA maturity model evaluation and advancement roadmap | Security Architect | Security Leadership, CIO/CISO | Maturity report |
| **Security Debt Register** | Inventory of known security technical debt with prioritization | Security Architect | Development Lead, Management | Register |
| **Updated Control Framework Mappings** | Revised mappings reflecting new frameworks or requirements | Security Architect | Compliance, Auditors | Updated matrix |

### Phase 6: DECOMMISSION

| Deliverable | Description | Owner | Audience | Format |
|---|---|---|---|---|
| **Data Retention and Destruction Report** | Documentation of data retained, migrated, or securely destroyed | Data Owner | Legal, Compliance, Auditors | Report with certificates |
| **Access Revocation Confirmation** | Verification that all access, credentials, and keys are revoked | IAM Team | Security, Operations | Confirmation report |
| **Third-Party Notification Records** | Records of vendor and partner notifications of decommission | Procurement | Legal, Compliance | Notification log |
| **Decommission Audit Package** | Complete record of all decommission actions | Security Architect | Auditors, Compliance | Audit package |
| **Infrastructure Deprovisioning Confirmation** | Verification that infrastructure is securely decommissioned | Operations | Security, Finance | Confirmation report |
| **Lessons Learned Report** | System lifecycle lessons for future projects | Security Architect | Architecture Team, PMO | Report |

---

## Deliverable Requirements by Risk Tier

Not all deliverables are required at every risk tier. The following matrix indicates requirements:

| Deliverable | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|---|---|---|---|---|
| VISA Context Profile | Required | Required | Required | Simplified |
| Compliance Applicability Matrix | Required | Required | Required | Simplified |
| Data Classification Register | Required | Required | Required | Simplified |
| Preliminary Risk Assessment | Required | Required | Simplified | N/A |
| Security Requirements Specification | Required | Required | Checklist | N/A |
| Threat Model | Full | Full | Lightweight | N/A |
| Control Selection Matrix | Full | Full | Simplified | Checklist |
| Security Architecture Design | Full | Full | Focused | N/A |
| ADRs | Required | Required | Optional | N/A |
| Security Testing Reports | Full suite | SAST+DAST | SAST | Self-assessment |
| Compliance Evidence Package | Full | Full | Targeted | Minimal |
| Control Effectiveness Reports | Quarterly | Semi-annual | Annual | N/A |
| Incident Response Reports | Required | Required | Required | Simplified |
| Maturity Assessment | Annual | Annual | Biennial | N/A |
| Decommission Package | Required | Required | Simplified | Checklist |

---

## Deliverable Storage and Retention

| Category | Storage Location | Retention Period | Access Control |
|---|---|---|---|
| Architecture Documents | Architecture repository | Life of system + 3 years | Architecture team, project team |
| Compliance Evidence | GRC platform or evidence repository | Per framework requirement (typically 3-7 years) | Compliance, auditors |
| Risk Documentation | Risk management platform | Life of system + 3 years | Risk committee, security leadership |
| Testing Reports | Security testing platform | 3 years minimum | Security team, development leads |
| Incident Reports | Incident management system | 7 years minimum | Security, legal, compliance |
| Decommission Records | Archive | 7 years minimum or per retention policy | Compliance, legal |

---

## Deliverable Quality Criteria

Every VISA deliverable should meet these quality standards:

| Criterion | Description |
|---|---|
| **Complete** | All required sections are populated; no placeholder content |
| **Accurate** | Information reflects the actual state of the system and controls |
| **Current** | Reflects the latest known state; dated and versioned |
| **Clear** | Written for the intended audience; free of ambiguity |
| **Traceable** | Links to source requirements, risks, and controls |
| **Actionable** | Findings include specific, achievable recommendations |
| **Reviewable** | Structured for efficient review by stakeholders |
| **Archivable** | Stored in a durable, accessible format |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
