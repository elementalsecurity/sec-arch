<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Internal Controls

## Purpose

Internal controls are security controls derived from the organization's own policies, standards, risk appetite, and operational requirements. They are not externally mandated but reflect the organization's commitment to security beyond minimum regulatory compliance. Internal controls often fill gaps between regulatory requirements, address organization-specific risks, and enforce cultural and operational security standards.

VISA treats internal controls as first-class citizens in the Unified Control Framework, mapping them alongside external regulatory and standards-based controls.

---

## Sources of Internal Controls

Internal controls originate from several organizational functions:

| Source | Examples |
|---|---|
| **Information Security Policy** | Acceptable use, data handling, access management, encryption standards |
| **Enterprise Risk Management** | Risk appetite statements, risk treatment decisions, risk exception criteria |
| **IT Governance** | Change management, architecture standards, technology standards |
| **Data Governance** | Data classification scheme, data ownership, retention schedules |
| **Privacy Program** | Privacy notices, consent requirements, data processing records |
| **Human Resources** | Background check requirements, onboarding/offboarding procedures |
| **Legal and Contracts** | IP protection, non-disclosure requirements, regulatory commitments |
| **Business Operations** | SLAs, availability requirements, business continuity objectives |
| **Board and Executive** | Fiduciary obligations, risk oversight, strategic direction |
| **Security Architecture** | Reference architectures, approved technology list, design patterns |

---

## Internal Control Categories

### Category 1: Policy-Derived Controls

Controls that implement specific organizational security policy requirements.

| Control Area | Example Requirements |
|---|---|
| Password and Authentication Policy | Minimum length, complexity, rotation, MFA requirements beyond regulatory minimums |
| Data Handling Policy | Internal classification levels, handling procedures per level, labeling requirements |
| Acceptable Use Policy | Permitted and prohibited uses of organizational systems, BYOD requirements |
| Remote Work Policy | VPN requirements, approved device types, home network security |
| Change Management Policy | Change approval workflows, emergency change procedures, rollback requirements |
| Vendor Management Policy | Approved vendor criteria, security assessment frequency, contract requirements |
| Incident Response Policy | Escalation timelines stricter than regulatory minimums, internal notification chains |
| Encryption Policy | Approved algorithms, minimum key lengths, key rotation schedules |

### Category 2: Architecture Standards

Controls that enforce organizational architecture and technology decisions.

| Standard | Example Controls |
|---|---|
| Approved Technology List | Only approved languages, frameworks, cloud services, and tools may be used |
| Reference Architecture Compliance | Systems must conform to published reference architectures |
| API Standards | All APIs must use OAuth 2.0/OIDC, rate limiting, and versioning |
| Logging Standards | All systems must emit structured logs to centralized SIEM within defined schema |
| Cloud Standards | All cloud deployments must use Infrastructure as Code, no console-only changes |
| Container Standards | All container images must be sourced from approved registries, scanned before deployment |
| Network Standards | All internal services must use mTLS, no unencrypted internal traffic |
| Database Standards | All databases must use encryption at rest, parameterized queries, connection pooling |

### Category 3: Operational Controls

Controls that govern day-to-day security operations.

| Operational Area | Example Controls |
|---|---|
| SOC Operations | Alert triage SLAs, escalation procedures, shift handoff requirements |
| Vulnerability Management | Remediation SLAs by severity (Critical: 48h, High: 7d, Medium: 30d, Low: 90d) |
| Access Reviews | Quarterly reviews for privileged access, semi-annual for standard access |
| Backup and Recovery | RPO/RTO targets per data classification tier, monthly recovery testing |
| Patching | Critical patches within 72 hours, monthly patching cadence for routine updates |
| Configuration Drift Detection | Daily scanning for configuration drift, automated remediation where possible |
| Secret Rotation | API keys rotated every 90 days, service account credentials every 180 days |
| Certificate Management | Certificate renewal 30 days before expiry, certificate pinning for critical services |

### Category 4: Risk-Driven Controls

Controls implemented to address specific risks identified in the organization's risk register.

| Risk Area | Example Controls |
|---|---|
| Insider Threat | User behavior analytics, DLP on egress points, privileged session recording |
| Intellectual Property Protection | Code repository access controls, watermarking, exfiltration monitoring |
| Business Email Compromise | Advanced email filtering, executive account monitoring, wire transfer verification procedures |
| Ransomware | Immutable backups, network segmentation, endpoint isolation capability |
| Supply Chain Compromise | SBOM requirements, dependency pinning, build provenance verification |
| Cloud Misconfiguration | CSPM enforcement, guardrails-as-code, preventive service control policies |
| Credential Compromise | Credential monitoring on dark web, impossible travel detection, conditional access |
| Data Leakage | DLP policies on email, cloud storage, and endpoints, print monitoring |

### Category 5: Cultural and Behavioral Controls

Controls that shape security-aware behavior across the organization.

| Area | Example Controls |
|---|---|
| Security Awareness | Annual security training, monthly phishing simulations, role-specific training |
| Security Champions | Developer security champion program, champion training and recognition |
| Secure Coding Practice | Mandatory secure coding training for developers, code review checklists |
| Security Reporting Culture | Anonymous reporting channel, no-blame incident reporting, gamified security reporting |
| Executive Communication | Quarterly security posture briefing to board, monthly metrics to executive team |

---

## Internal Control Assessment

Internal controls should be assessed using the following effectiveness scale:

| Rating | Definition | Evidence |
|---|---|---|
| **Effective** | Control is fully implemented, operating as designed, producing expected outcomes | Testing shows consistent enforcement, metrics meet targets |
| **Partially Effective** | Control is implemented but not consistently operating or has gaps | Testing shows intermittent enforcement, some metrics miss targets |
| **Ineffective** | Control is not implemented, not operating, or not producing expected outcomes | Testing shows no enforcement, metrics consistently miss targets |
| **Not Assessed** | Control has not yet been evaluated | No evidence available |

---

## Internal Control Documentation

Each internal control should be documented with:

| Field | Description |
|---|---|
| Control ID | Unique identifier (maps to UCF taxonomy) |
| Control Name | Descriptive name |
| Policy Source | Originating policy or standard |
| Control Owner | Person or role responsible for the control |
| Implementation Description | How the control is implemented |
| Evidence Requirements | What artifacts demonstrate the control operates |
| Assessment Frequency | How often the control is evaluated |
| Last Assessment Date | When the control was last assessed |
| Last Assessment Result | Effective, Partially Effective, Ineffective |
| Remediation Plan | Actions to improve effectiveness (if needed) |
| UCF Mapping | Corresponding UCF control ID |
| External Framework Mapping | If the control also satisfies external requirements |

---

## Integration with VISA

Internal controls are integrated into the VISA workflow at multiple points:

1. **Plan Phase**: Internal policies are reviewed as inputs to the Compliance Determination Engine
2. **Design Phase**: Architecture standards constrain design decisions
3. **Build Phase**: Operational controls define implementation requirements
4. **Operate Phase**: Ongoing internal control monitoring and assessment
5. **Improve Phase**: Control optimization based on assessment results
6. **Decommission Phase**: Internal retention and disposal requirements guide decommission

VISA ensures that internal controls are not treated as secondary to external requirements. In many cases, internal controls exceed external requirements, and this "above and beyond" posture should be maintained and measured.

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
