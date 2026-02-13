<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Lifecycle Integration

## Purpose

This document defines how VISA integrates security architecture activities into every phase of the project lifecycle. Each phase has defined security objectives, activities, decision gates, required inputs, and mandatory outputs. No project should advance through a phase without completing the corresponding VISA activities at a depth appropriate to its risk tier.

---

## Lifecycle Overview

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────────┐
│          │    │          │    │          │    │          │    │          │    │              │
│   PLAN   │───►│  DESIGN  │───►│  BUILD   │───►│ OPERATE  │───►│ IMPROVE  │───►│ DECOMMISSION │
│          │    │          │    │          │    │          │    │          │    │              │
└────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘    └──────┬───────┘
     │               │               │               │               │                 │
  Context         Threat          Security        Continuous      Lessons           Secure
  Gathering       Modeling        Validation      Monitoring      Learned           Disposal
  Compliance      Control         Config          Incident        Control           Data
  Scoping         Selection       Hardening       Readiness       Optimization      Retention
  Risk Tier       Architecture    Testing         Compliance      Maturity          Access
  Assignment      Review                          Reporting       Assessment        Revocation
```

---

## Phase 1: PLAN

### Security Objectives
- Establish security context and applicable requirements before any design work begins
- Identify and classify data that will be processed, stored, or transmitted
- Determine the compliance landscape based on industry, geography, and contractual obligations
- Assign a risk tier to calibrate VISA engagement depth

### VISA Activities

| Activity | Description | Risk Tier Applicability |
|---|---|---|
| Project Security Intake | Collect project metadata, business objectives, and constraints | All Tiers |
| Data Classification | Identify and classify all data types in scope (PII, PHI, PCI, financial, IP, public) | All Tiers |
| Compliance Determination | Run the Compliance Determination Engine to identify applicable frameworks | All Tiers |
| Preliminary Risk Assessment | High-level risk identification based on system type and data sensitivity | Tier 1, 2, 3 |
| Stakeholder Identification | Identify security stakeholders, data owners, and compliance contacts | Tier 1, 2 |
| Security Requirements Elicitation | Derive security requirements from compliance, policy, and risk analysis | Tier 1, 2 |
| Third-Party Risk Scoping | Identify third-party dependencies and their security implications | Tier 1, 2 |
| Supply Chain Assessment | Evaluate software supply chain risks for critical components | Tier 1 |

### Decision Gate: Plan Exit

Before advancing to Design, the following must be confirmed:

- [ ] VISA Context Profile is complete
- [ ] Data classification is documented
- [ ] Applicable compliance frameworks are identified
- [ ] Risk tier is assigned and approved
- [ ] Security requirements are captured (Tier 1 and 2)
- [ ] Third-party dependencies are inventoried (Tier 1 and 2)

### Key Outputs
- VISA Context Profile
- Data Classification Register
- Compliance Applicability Matrix
- Risk Tier Assignment
- Preliminary Security Requirements
- Third-Party Dependency Inventory

---

## Phase 2: DESIGN

### Security Objectives
- Translate security requirements into architectural controls
- Validate that the proposed architecture addresses identified threats
- Ensure compliance requirements are architecturally achievable
- Document security architecture decisions with rationale

### VISA Activities

| Activity | Description | Risk Tier Applicability |
|---|---|---|
| Threat Modeling | Systematic identification of threats using STRIDE, PASTA, or LINDDUN | Tier 1, 2, 3 |
| Control Selection | Map threats and compliance requirements to controls from the Unified Control Framework | All Tiers |
| Security Architecture Design | Create security architecture overlaying the solution architecture | Tier 1, 2 |
| Architecture Decision Records | Document key security decisions with context, options, and rationale | Tier 1, 2 |
| Compliance Control Mapping | Map selected controls to applicable regulatory requirements | All Tiers |
| Security Design Review | Formal review of security architecture by qualified reviewers | Tier 1, 2 |
| Network and Data Flow Analysis | Analyze trust boundaries, data flows, and segmentation requirements | Tier 1, 2, 3 |
| Identity and Access Design | Design authentication, authorization, and privilege management | Tier 1, 2, 3 |
| Encryption and Key Management Design | Define encryption requirements and key management approach | Tier 1, 2 |
| Monitoring and Detection Design | Define logging, monitoring, alerting, and detection requirements | Tier 1, 2 |
| Resilience Design | Define availability, disaster recovery, and business continuity requirements | Tier 1, 2 |
| Secure-by-Default Configuration | Define secure baseline configurations for all components | Tier 1, 2, 3 |

### Decision Gate: Design Exit

Before advancing to Build, the following must be confirmed:

- [ ] Threat model is complete and reviewed
- [ ] All applicable controls are selected and mapped
- [ ] Security architecture is documented
- [ ] Architecture decision records are filed
- [ ] Compliance control mapping is complete
- [ ] Security design review is passed (Tier 1 and 2)
- [ ] No unmitigated critical or high risks without documented risk acceptance

### Key Outputs
- Threat Model Document
- Control Selection Matrix (with compliance mapping)
- Security Architecture Design Document
- Architecture Decision Records
- Security Design Review Report
- Monitoring and Detection Requirements

---

## Phase 3: BUILD

### Security Objectives
- Verify that implementations match the security architecture
- Validate that security controls are correctly configured and effective
- Ensure secure coding practices and configuration hardening
- Collect compliance evidence during construction

### VISA Activities

| Activity | Description | Risk Tier Applicability |
|---|---|---|
| Secure Code Review | Review application code for security vulnerabilities | Tier 1, 2 |
| Static Application Security Testing (SAST) | Automated code analysis for vulnerabilities | Tier 1, 2, 3 |
| Software Composition Analysis (SCA) | Identify vulnerable dependencies and license risks | Tier 1, 2, 3 |
| Infrastructure as Code Review | Review IaC templates for security misconfigurations | Tier 1, 2, 3 |
| Configuration Baseline Validation | Verify deployed configurations match secure baselines | All Tiers |
| Dynamic Application Security Testing (DAST) | Test running application for vulnerabilities | Tier 1, 2 |
| Penetration Testing | Authorized adversarial testing of the system | Tier 1 |
| Compliance Evidence Collection | Gather artifacts demonstrating control implementation | All Tiers |
| Third-Party Security Assessment | Validate third-party security posture against requirements | Tier 1, 2 |
| Security Acceptance Testing | Verify security requirements are met before deployment | Tier 1, 2 |
| Container and Image Scanning | Scan container images for vulnerabilities and misconfigurations | Tier 1, 2, 3 |
| Secrets Management Validation | Verify no hardcoded secrets, proper vault integration | All Tiers |

### Decision Gate: Build Exit (Pre-Production)

Before advancing to Operate (production deployment), the following must be confirmed:

- [ ] All critical and high severity findings are remediated or risk-accepted
- [ ] Security testing is complete per risk tier requirements
- [ ] Configuration baselines are validated
- [ ] Compliance evidence is collected and cataloged
- [ ] Monitoring and alerting are operational
- [ ] Incident response procedures are documented and tested
- [ ] Runbooks are available for security-relevant operations

### Key Outputs
- Security Testing Reports (SAST, DAST, SCA, Penetration Test)
- Configuration Validation Report
- Compliance Evidence Package
- Remediation Tracker
- Risk Acceptance Documentation (for accepted findings)
- Security Acceptance Sign-off

---

## Phase 4: OPERATE

### Security Objectives
- Maintain continuous security posture through monitoring and response
- Ensure ongoing compliance with applicable frameworks
- Detect and respond to security events and incidents
- Validate control effectiveness over time

### VISA Activities

| Activity | Description | Risk Tier Applicability |
|---|---|---|
| Continuous Security Monitoring | Monitor logs, alerts, and telemetry for security events | All Tiers |
| Control Effectiveness Measurement | Periodically validate that controls operate as intended | Tier 1, 2 |
| Compliance Reporting | Generate compliance status reports per framework requirements | All Tiers |
| Vulnerability Management | Ongoing identification, prioritization, and remediation of vulnerabilities | All Tiers |
| Incident Response Execution | Execute incident response plan when security events occur | All Tiers |
| Access Review | Periodic review of access permissions and privilege | Tier 1, 2, 3 |
| Change Security Review | Assess security impact of changes to the system | Tier 1, 2 |
| Third-Party Monitoring | Monitor third-party security posture and compliance | Tier 1, 2 |
| Threat Intelligence Integration | Incorporate sector-specific threat intelligence into monitoring | Tier 1, 2 |
| Compliance Audit Support | Support internal and external audit activities | All Tiers |
| Tabletop Exercises | Conduct security incident simulations | Tier 1, 2 |
| Red/Purple Team Exercises | Adversarial testing of operational security controls | Tier 1 |

### Ongoing Checkpoints

| Checkpoint | Frequency | Risk Tier |
|---|---|---|
| Vulnerability scan and remediation | Weekly to Monthly | All |
| Access review | Quarterly | Tier 1, 2, 3 |
| Control effectiveness assessment | Quarterly to Semi-annually | Tier 1, 2 |
| Compliance status report | Monthly to Quarterly | All |
| Incident response drill | Semi-annually to Annually | Tier 1, 2 |
| Full security re-assessment | Annually | Tier 1, 2 |
| Third-party re-assessment | Annually | Tier 1, 2 |
| Penetration test | Annually | Tier 1 |

### Key Outputs
- Security Monitoring Dashboard
- Control Effectiveness Reports
- Compliance Status Reports
- Vulnerability Management Reports
- Incident Response Reports
- Access Review Reports
- Audit Evidence Packages

---

## Phase 5: IMPROVE

### Security Objectives
- Learn from operational experience, incidents, and near-misses
- Optimize controls for effectiveness and efficiency
- Adapt to changes in threat landscape, regulations, and business requirements
- Advance maturity model level

### VISA Activities

| Activity | Description | Risk Tier Applicability |
|---|---|---|
| Lessons Learned Analysis | Review incidents, near-misses, and audit findings for improvements | All Tiers |
| Control Optimization | Refine controls to improve effectiveness or reduce operational friction | Tier 1, 2 |
| Regulatory Change Impact Assessment | Assess impact of new or changed regulations on existing controls | All Tiers |
| Threat Landscape Review | Update threat model based on evolving threat intelligence | Tier 1, 2 |
| Architecture Modernization Assessment | Evaluate whether architecture changes would improve security posture | Tier 1, 2 |
| Maturity Assessment | Conduct VISA maturity assessment and identify advancement opportunities | All Tiers |
| Framework Update Integration | Incorporate updates to compliance frameworks (e.g., new NIST revisions) | All Tiers |
| Security Debt Remediation | Address accumulated security technical debt | Tier 1, 2, 3 |
| Automation Enhancement | Identify opportunities to automate security controls and monitoring | Tier 1, 2 |

### Key Outputs
- Improvement Plan
- Updated Threat Model
- Regulatory Change Impact Report
- Maturity Assessment Report
- Security Debt Register
- Updated Control Framework Mappings

---

## Phase 6: DECOMMISSION

### Security Objectives
- Ensure secure disposal of data and system components
- Maintain compliance with data retention requirements
- Revoke all access and credentials
- Document decommission for audit trail

### VISA Activities

| Activity | Description | Risk Tier Applicability |
|---|---|---|
| Data Retention Assessment | Determine what data must be retained, migrated, or destroyed per policy and regulation | All Tiers |
| Secure Data Destruction | Execute certified data destruction for data not subject to retention | All Tiers |
| Access and Credential Revocation | Revoke all system access, API keys, certificates, and service accounts | All Tiers |
| Third-Party Notification | Notify third parties of decommission and terminate data sharing agreements | Tier 1, 2, 3 |
| Infrastructure Deprovisioning | Securely decommission infrastructure components | All Tiers |
| Compliance Closure | Confirm all compliance obligations are satisfied or transferred | All Tiers |
| Decommission Documentation | Create complete record of decommission actions for audit | All Tiers |
| Lessons Learned | Capture lessons from the system's lifecycle for future projects | Tier 1, 2 |

### Decision Gate: Decommission Exit

- [ ] All data subject to retention is migrated or archived per policy
- [ ] All data not subject to retention is securely destroyed with certificates
- [ ] All access, credentials, and API keys are revoked
- [ ] Third parties are notified and agreements terminated
- [ ] Infrastructure is deprovisioned
- [ ] Decommission documentation is complete and archived
- [ ] Compliance closure is confirmed

### Key Outputs
- Data Retention and Destruction Report
- Access Revocation Confirmation
- Third-Party Notification Records
- Decommission Audit Package
- Lessons Learned Report

---

## Lifecycle Integration Matrix

This matrix shows which VISA activities apply at each lifecycle phase:

| VISA Activity | Plan | Design | Build | Operate | Improve | Decommission |
|---|---|---|---|---|---|---|
| Risk Assessment | Primary | Update | Validate | Monitor | Refine | Close |
| Compliance Mapping | Primary | Refine | Evidence | Report | Update | Confirm |
| Threat Modeling | Scope | Primary | Validate | Update | Refine | N/A |
| Control Selection | Identify | Primary | Implement | Measure | Optimize | Revoke |
| Architecture Review | N/A | Primary | Validate | Change Review | Modernize | N/A |
| Security Testing | N/A | Plan | Primary | Ongoing | Targeted | N/A |
| Monitoring | Plan | Design | Deploy | Primary | Enhance | Disable |
| Incident Response | Plan | Design | Test | Primary | Improve | N/A |
| Access Management | Plan | Design | Implement | Review | Optimize | Revoke |
| Evidence Collection | Scope | Artifacts | Primary | Ongoing | Archive | Close |

---

## Risk Tier Quick Reference

| Criterion | Tier 1: Critical | Tier 2: High | Tier 3: Moderate | Tier 4: Low |
|---|---|---|---|---|
| Data Sensitivity | Highly regulated (PHI, PCI) | PII, financial, confidential | Internal, business-sensitive | Public, non-sensitive |
| Business Impact | Existential risk | Major financial/reputational | Moderate operational | Minimal |
| Regulatory Exposure | Multiple frameworks, high penalties | One or more frameworks | Policy-only | None |
| External Exposure | Internet-facing, third-party integration | Internet-facing or partner integration | Internal with some integration | Internal only |
| VISA Engagement | Full embedded lifecycle | Advisory at key phases | Review and checklist | Self-service with spot-check |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
