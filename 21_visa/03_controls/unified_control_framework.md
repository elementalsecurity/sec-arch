<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Unified Control Framework

## Purpose

The Unified Control Framework (UCF) is the central control taxonomy used by VISA. It normalizes security controls from multiple internal and external sources into a single, manageable framework. This eliminates the problem of managing overlapping, redundant, or conflicting control requirements from different standards and regulations.

Rather than maintaining separate control inventories for NIST 800-53, ISO 27001, PCI DSS, HIPAA, GDPR, SOC 2, and internal policies, the UCF provides one canonical control set with mappings to all applicable source frameworks.

---

## Framework Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    VISA Unified Control Framework                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Control      │  │  Control      │  │  Control             │  │
│  │  Domains      │──│  Objectives   │──│  Specifications      │  │
│  │  (16 domains) │  │  (per domain) │  │  (implementation)    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                  │                      │              │
│         ▼                  ▼                      ▼              │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Framework Mapping Layer                      │   │
│  │  NIST 800-53 │ ISO 27001 │ PCI DSS │ HIPAA │ GDPR │ ... │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Source Layer                                  │   │
│  │  Internal Policies │ Regulatory │ Contractual │ Industry  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Control Domain Taxonomy

The UCF organizes controls into 16 domains, each addressing a fundamental aspect of security:

| Domain ID | Domain Name | Description |
|---|---|---|
| **UCF-01** | Governance and Risk Management | Policies, risk management processes, organizational structure |
| **UCF-02** | Identity and Access Management | Authentication, authorization, account lifecycle, privileged access |
| **UCF-03** | Data Protection | Classification, encryption, DLP, retention, disposal |
| **UCF-04** | Network Security | Segmentation, firewalls, IDS/IPS, secure communications |
| **UCF-05** | Application Security | Secure SDLC, code review, security testing, API security |
| **UCF-06** | Infrastructure Security | Server hardening, patch management, configuration management |
| **UCF-07** | Cloud Security | Cloud IAM, CSPM, workload protection, shared responsibility |
| **UCF-08** | Endpoint Security | EPP, EDR, device management, mobile security |
| **UCF-09** | Security Operations | Monitoring, SIEM, incident detection, SOC operations |
| **UCF-10** | Incident Response | IR planning, containment, eradication, recovery, lessons learned |
| **UCF-11** | Business Continuity and Resilience | BCP, DRP, availability, failover, backup |
| **UCF-12** | Third-Party and Supply Chain | Vendor assessment, contract security, supply chain integrity |
| **UCF-13** | Privacy | Data subject rights, consent management, privacy impact assessments |
| **UCF-14** | Physical Security | Facility access, environmental controls, media handling |
| **UCF-15** | Human Security | Security awareness, background checks, acceptable use, insider threat |
| **UCF-16** | Compliance and Audit | Audit readiness, evidence management, regulatory reporting |

---

## Control Structure

Each control in the UCF follows a standardized structure:

```
UCF-[Domain]-[Sequence]: [Control Name]

Category:        [Preventive | Detective | Corrective | Deterrent | Compensating]
Priority:        [Critical | High | Medium | Low]
Implementation:  [Technical | Administrative | Physical]

Objective:       [What the control achieves]
Specification:   [How the control is implemented]
Evidence:        [What demonstrates the control is operating]

Framework Mappings:
  NIST 800-53:   [Control ID(s)]
  ISO 27001:     [Annex A control(s)]
  PCI DSS 4.0:   [Requirement(s)]
  HIPAA:         [Safeguard reference(s)]
  GDPR:          [Article(s)]
  SOC 2:         [TSC reference(s)]
  CIS Controls:  [Control(s)]
  Internal:      [Policy reference(s)]
```

---

## Domain Detailed Control Objectives

### UCF-01: Governance and Risk Management

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-01-001 | Information Security Policy | Critical | Administrative |
| UCF-01-002 | Security Roles and Responsibilities | Critical | Administrative |
| UCF-01-003 | Risk Assessment Process | Critical | Administrative |
| UCF-01-004 | Risk Treatment Plan | High | Administrative |
| UCF-01-005 | Management Review | High | Administrative |
| UCF-01-006 | Security Program Metrics | Medium | Administrative |
| UCF-01-007 | Exception Management Process | High | Administrative |
| UCF-01-008 | Regulatory Change Management | High | Administrative |
| UCF-01-009 | Security Architecture Governance | High | Administrative |
| UCF-01-010 | Risk Appetite Statement | High | Administrative |

### UCF-02: Identity and Access Management

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-02-001 | User Identity Verification | Critical | Preventive |
| UCF-02-002 | Multi-Factor Authentication | Critical | Preventive |
| UCF-02-003 | Role-Based Access Control | Critical | Preventive |
| UCF-02-004 | Least Privilege Enforcement | Critical | Preventive |
| UCF-02-005 | Privileged Access Management | Critical | Preventive |
| UCF-02-006 | Account Lifecycle Management | High | Preventive |
| UCF-02-007 | Access Reviews and Recertification | High | Detective |
| UCF-02-008 | Service Account Management | High | Preventive |
| UCF-02-009 | Single Sign-On (SSO) | Medium | Preventive |
| UCF-02-010 | Federation and External Identity | Medium | Preventive |
| UCF-02-011 | Session Management | High | Preventive |
| UCF-02-012 | Authentication Logging and Monitoring | High | Detective |

### UCF-03: Data Protection

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-03-001 | Data Classification | Critical | Administrative |
| UCF-03-002 | Encryption at Rest | Critical | Preventive |
| UCF-03-003 | Encryption in Transit | Critical | Preventive |
| UCF-03-004 | Key Management | Critical | Preventive |
| UCF-03-005 | Data Loss Prevention | High | Detective |
| UCF-03-006 | Data Retention and Disposal | High | Administrative |
| UCF-03-007 | Data Masking and Tokenization | High | Preventive |
| UCF-03-008 | Database Security | High | Preventive |
| UCF-03-009 | Backup and Recovery | High | Corrective |
| UCF-03-010 | Data Integrity Monitoring | Medium | Detective |

### UCF-04: Network Security

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-04-001 | Network Segmentation | Critical | Preventive |
| UCF-04-002 | Firewall Management | Critical | Preventive |
| UCF-04-003 | Intrusion Detection and Prevention | High | Detective |
| UCF-04-004 | Secure Remote Access | High | Preventive |
| UCF-04-005 | DNS Security | Medium | Preventive |
| UCF-04-006 | Network Access Control | High | Preventive |
| UCF-04-007 | Traffic Encryption | High | Preventive |
| UCF-04-008 | DDoS Protection | High | Preventive |
| UCF-04-009 | Network Monitoring and Flow Analysis | High | Detective |
| UCF-04-010 | Wireless Security | Medium | Preventive |

### UCF-05: Application Security

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-05-001 | Secure Development Lifecycle | Critical | Preventive |
| UCF-05-002 | Static Application Security Testing | High | Detective |
| UCF-05-003 | Dynamic Application Security Testing | High | Detective |
| UCF-05-004 | Software Composition Analysis | High | Detective |
| UCF-05-005 | Input Validation and Output Encoding | Critical | Preventive |
| UCF-05-006 | API Security | High | Preventive |
| UCF-05-007 | Secure Configuration Management | High | Preventive |
| UCF-05-008 | Application Logging | High | Detective |
| UCF-05-009 | Penetration Testing | High | Detective |
| UCF-05-010 | Software Supply Chain Security | High | Preventive |

### UCF-06: Infrastructure Security

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-06-001 | System Hardening | Critical | Preventive |
| UCF-06-002 | Patch Management | Critical | Corrective |
| UCF-06-003 | Configuration Management | High | Preventive |
| UCF-06-004 | Vulnerability Management | Critical | Detective |
| UCF-06-005 | Infrastructure as Code Security | High | Preventive |
| UCF-06-006 | Container Security | High | Preventive |
| UCF-06-007 | Virtualization Security | Medium | Preventive |
| UCF-06-008 | Administrative Access Controls | Critical | Preventive |
| UCF-06-009 | Change Management | High | Administrative |
| UCF-06-010 | Asset Inventory | High | Administrative |

### UCF-07: Cloud Security

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-07-001 | Cloud IAM and Entitlements | Critical | Preventive |
| UCF-07-002 | Cloud Security Posture Management | High | Detective |
| UCF-07-003 | Cloud Workload Protection | High | Preventive |
| UCF-07-004 | Cloud Network Controls | High | Preventive |
| UCF-07-005 | Cloud Data Encryption | Critical | Preventive |
| UCF-07-006 | Cloud Logging and Monitoring | High | Detective |
| UCF-07-007 | Multi-Cloud Governance | Medium | Administrative |
| UCF-07-008 | Cloud Resource Tagging and Inventory | Medium | Administrative |
| UCF-07-009 | Serverless and PaaS Security | High | Preventive |
| UCF-07-010 | Cloud Shared Responsibility Validation | High | Administrative |

### UCF-08: Endpoint Security

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-08-001 | Endpoint Protection Platform | Critical | Preventive |
| UCF-08-002 | Endpoint Detection and Response | Critical | Detective |
| UCF-08-003 | Full Disk Encryption | Critical | Preventive |
| UCF-08-004 | Mobile Device Management | High | Preventive |
| UCF-08-005 | Endpoint Patch Management | High | Corrective |
| UCF-08-006 | USB and Peripheral Control | Medium | Preventive |
| UCF-08-007 | Application Whitelisting | High | Preventive |
| UCF-08-008 | Browser Security | Medium | Preventive |

### UCF-09: Security Operations

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-09-001 | Security Information and Event Management | Critical | Detective |
| UCF-09-002 | Security Orchestration and Automation | High | Corrective |
| UCF-09-003 | Threat Intelligence Integration | High | Detective |
| UCF-09-004 | Log Management and Retention | Critical | Detective |
| UCF-09-005 | Alert Triage and Escalation | High | Detective |
| UCF-09-006 | Threat Hunting | Medium | Detective |
| UCF-09-007 | Security Operations Center | High | Detective |
| UCF-09-008 | Correlation and Analytics | High | Detective |

### UCF-10: Incident Response

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-10-001 | Incident Response Plan | Critical | Corrective |
| UCF-10-002 | Incident Classification and Triage | High | Corrective |
| UCF-10-003 | Containment Procedures | Critical | Corrective |
| UCF-10-004 | Evidence Preservation | High | Corrective |
| UCF-10-005 | Eradication and Recovery | High | Corrective |
| UCF-10-006 | Incident Communication Plan | High | Administrative |
| UCF-10-007 | Post-Incident Review | High | Corrective |
| UCF-10-008 | Regulatory Breach Notification | Critical | Administrative |

### UCF-11: Business Continuity and Resilience

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-11-001 | Business Continuity Plan | Critical | Corrective |
| UCF-11-002 | Disaster Recovery Plan | Critical | Corrective |
| UCF-11-003 | Backup Management | Critical | Corrective |
| UCF-11-004 | Recovery Testing | High | Corrective |
| UCF-11-005 | High Availability Design | High | Preventive |
| UCF-11-006 | Business Impact Analysis | High | Administrative |
| UCF-11-007 | Failover and Redundancy | High | Corrective |
| UCF-11-008 | Crisis Management | High | Administrative |

### UCF-12: Third-Party and Supply Chain

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-12-001 | Vendor Risk Assessment | Critical | Preventive |
| UCF-12-002 | Third-Party Contract Security Requirements | Critical | Administrative |
| UCF-12-003 | Vendor Security Monitoring | High | Detective |
| UCF-12-004 | Supply Chain Integrity Verification | High | Preventive |
| UCF-12-005 | Subprocessor Management | High | Administrative |
| UCF-12-006 | Fourth-Party Risk Assessment | Medium | Detective |
| UCF-12-007 | Third-Party Access Management | High | Preventive |
| UCF-12-008 | Vendor Offboarding | High | Administrative |

### UCF-13: Privacy

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-13-001 | Privacy Impact Assessment | Critical | Administrative |
| UCF-13-002 | Consent Management | Critical | Preventive |
| UCF-13-003 | Data Subject Rights Fulfillment | Critical | Administrative |
| UCF-13-004 | Data Processing Records | High | Administrative |
| UCF-13-005 | Cross-Border Data Transfer Controls | Critical | Preventive |
| UCF-13-006 | Privacy by Design | High | Preventive |
| UCF-13-007 | Data Minimization | High | Preventive |
| UCF-13-008 | Anonymization and Pseudonymization | High | Preventive |
| UCF-13-009 | Privacy Breach Notification | Critical | Corrective |
| UCF-13-010 | Data Protection Officer | High | Administrative |

### UCF-14: Physical Security

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-14-001 | Facility Access Control | High | Preventive |
| UCF-14-002 | Visitor Management | Medium | Preventive |
| UCF-14-003 | Environmental Controls | High | Preventive |
| UCF-14-004 | Secure Media Handling | High | Preventive |
| UCF-14-005 | Clean Desk and Clear Screen | Medium | Preventive |
| UCF-14-006 | Physical Security Monitoring | Medium | Detective |

### UCF-15: Human Security

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-15-001 | Security Awareness Training | Critical | Preventive |
| UCF-15-002 | Background Checks | High | Preventive |
| UCF-15-003 | Acceptable Use Policy | High | Administrative |
| UCF-15-004 | Insider Threat Program | High | Detective |
| UCF-15-005 | Security Champion Program | Medium | Preventive |
| UCF-15-006 | Separation of Duties | High | Preventive |
| UCF-15-007 | Termination Procedures | High | Administrative |

### UCF-16: Compliance and Audit

| Control ID | Control Name | Priority | Category |
|---|---|---|---|
| UCF-16-001 | Compliance Program Management | Critical | Administrative |
| UCF-16-002 | Internal Audit Program | High | Detective |
| UCF-16-003 | Evidence Management | High | Administrative |
| UCF-16-004 | External Audit Coordination | High | Administrative |
| UCF-16-005 | Regulatory Reporting | High | Administrative |
| UCF-16-006 | Compliance Monitoring Dashboard | Medium | Detective |
| UCF-16-007 | Policy Exception Tracking | High | Administrative |
| UCF-16-008 | Continuous Compliance Validation | High | Detective |

---

## Cross-Framework Mapping Matrix

The following matrix demonstrates how UCF control domains map to major external frameworks:

| UCF Domain | NIST 800-53 | ISO 27001 Annex A | PCI DSS 4.0 | HIPAA | GDPR | SOC 2 TSC | CIS Controls v8 | NIS2 |
|---|---|---|---|---|---|---|---|---|
| UCF-01: Governance | PL, PM, RA | A.5.1-A.5.37 | Req 12 | §164.308(a)(1) | Art. 5, 24, 32 | CC1, CC2 | CIS 1 | Art. 20 |
| UCF-02: IAM | AC, IA | A.5.15-A.5.18, A.8.2-A.8.5 | Req 7, 8 | §164.312(d) | Art. 32 | CC6.1-CC6.3 | CIS 5, 6 | Art. 21(2)(d) |
| UCF-03: Data Protection | SC, MP | A.5.33-A.5.34, A.8.10-A.8.12 | Req 3, 4 | §164.312(a)(2)(iv), §164.312(e) | Art. 5, 25, 32 | CC6.1, CC6.7 | CIS 3 | Art. 21(2)(d) |
| UCF-04: Network | SC, AC | A.8.20-A.8.23 | Req 1, 2 | §164.312(e) | Art. 32 | CC6.6 | CIS 9, 12, 13 | Art. 21(2)(a) |
| UCF-05: Application | SA, SI | A.8.25-A.8.31 | Req 6 | §164.312(c) | Art. 25, 32 | CC7.1, CC8.1 | CIS 16 | Art. 21(2)(e) |
| UCF-06: Infrastructure | CM, MA, SI | A.8.8-A.8.9 | Req 2, 5 | §164.310 | Art. 32 | CC6.8, CC7.1 | CIS 2, 4, 7 | Art. 21(2)(a) |
| UCF-07: Cloud | AC, SC, SA | A.5.23, A.8.26 | Req 1-12 (cloud) | §164.308(b) | Art. 28, 32 | CC6, CC7 | CIS 3, 6, 16 | Art. 21(2)(a) |
| UCF-08: Endpoint | SC, SI, MP | A.8.1, A.8.7 | Req 5 | §164.310(d) | Art. 32 | CC6.8 | CIS 2, 10 | Art. 21(2)(a) |
| UCF-09: SecOps | AU, SI, IR | A.8.15-A.8.17 | Req 10 | §164.312(b) | Art. 32, 33 | CC7.2, CC7.3 | CIS 8 | Art. 21(2)(b) |
| UCF-10: Incident Response | IR | A.5.24-A.5.28 | Req 12.10 | §164.308(a)(6) | Art. 33, 34 | CC7.3, CC7.4 | CIS 17 | Art. 21(2)(b), 23 |
| UCF-11: BC/DR | CP | A.5.29-A.5.30, A.8.13-A.8.14 | Req 12.10 | §164.308(a)(7) | Art. 32 | A1.1-A1.3 | CIS 11 | Art. 21(2)(c) |
| UCF-12: Third-Party | SA, SR | A.5.19-A.5.22 | Req 12.8, 12.9 | §164.308(b) | Art. 28, 29 | CC9.2 | CIS 15 | Art. 21(2)(d) |
| UCF-13: Privacy | N/A (see NIST PF) | A.5.33-A.5.36 | N/A | Privacy Rule | Art. 5-22, 44-49 | P1-P8 | N/A | N/A |
| UCF-14: Physical | PE | A.7.1-A.7.14 | Req 9 | §164.310 | Art. 32 | CC6.4 | CIS 1 | Art. 21(2)(a) |
| UCF-15: Human | PS, AT | A.6.1-A.6.8 | Req 12.6 | §164.308(a)(5) | Art. 39 | CC1.4 | CIS 14 | Art. 21(2)(g) |
| UCF-16: Compliance | CA, AU | A.5.35-A.5.37 | Req 12.4 | §164.308(a)(8) | Art. 5(2) | CC4.1, CC4.2 | CIS 18 | Art. 21(2)(f) |

---

## Using the UCF

### For Control Selection
1. Identify the project's risk tier (from VISA Context Profile)
2. Identify applicable frameworks (from Compliance Determination Engine)
3. Select controls from relevant UCF domains at the appropriate priority level
4. For Tier 1: All Critical and High controls, plus risk-appropriate Medium controls
5. For Tier 2: All Critical and High controls
6. For Tier 3: All Critical controls, plus risk-appropriate High controls
7. For Tier 4: All Critical controls relevant to the deployment model

### For Gap Analysis
1. Inventory existing controls against UCF control IDs
2. Identify controls that are required by applicable frameworks but not implemented
3. Categorize gaps by priority and domain
4. Develop remediation plan with timelines

### For Compliance Reporting
1. Map implemented UCF controls to specific framework requirements
2. Generate per-framework compliance reports from the single UCF inventory
3. Identify shared controls that satisfy multiple frameworks
4. Track evidence against UCF control IDs

---

## Control Lifecycle

Controls in the UCF follow a defined lifecycle:

```
Identified → Selected → Designed → Implemented → Validated → Operating → Reviewed → Retired
```

| State | Description |
|---|---|
| Identified | Control is recognized as applicable based on requirements |
| Selected | Control is chosen for implementation based on risk and priority |
| Designed | Control implementation is specified in the architecture |
| Implemented | Control is deployed or enacted |
| Validated | Control effectiveness is tested and confirmed |
| Operating | Control is in steady-state operation with monitoring |
| Reviewed | Control is periodically reassessed for effectiveness |
| Retired | Control is decommissioned when no longer applicable |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
