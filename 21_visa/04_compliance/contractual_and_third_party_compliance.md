<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Contractual and Third-Party Compliance

## Purpose

This document defines how VISA manages security obligations that originate from contractual relationships and third-party dependencies. Unlike regulatory requirements that are imposed by law, contractual compliance is negotiated, but no less binding. Third-party risk extends the organization's attack surface and compliance burden beyond systems it directly controls.

VISA treats contractual and third-party compliance as integral components of the Unified Control Framework, not as separate processes.

---

## Contractual Compliance Sources

### Customer Contracts

Organizations providing services to customers often face security requirements imposed through:

| Contract Element | Description | Example Requirements |
|---|---|---|
| **Security Exhibit/Schedule** | Dedicated contract section specifying security controls | Encryption standards, access controls, incident notification timelines |
| **Data Processing Agreement (DPA)** | GDPR-mandated agreement for data processors | Processing instructions, subprocessor management, audit rights |
| **Business Associate Agreement (BAA)** | HIPAA-mandated agreement for business associates | PHI safeguards, breach notification (60 days), subcontractor obligations |
| **Service Level Agreement (SLA)** | Availability and performance commitments | 99.9% uptime, incident response SLAs, RTO/RPO commitments |
| **Security Questionnaire Responses** | Pre-contractual security representations | SIG/CAIQ responses that become contractual representations |
| **Certification Commitments** | Obligations to maintain specific certifications | SOC 2 Type II annually, ISO 27001 certification maintenance |
| **Right to Audit Clause** | Customer right to audit security controls | Annual audit rights, remediation timeline obligations |

### Partner and Vendor Contracts

When the organization is the customer:

| Contract Element | Description | VISA Requirement |
|---|---|---|
| **Vendor Security Assessment** | Pre-engagement security evaluation | Complete before contract execution |
| **Security Addendum** | Security requirements imposed on the vendor | Include minimum control requirements from UCF |
| **Subprocessor Restrictions** | Controls on vendor's use of subcontractors | Notification requirements, approval rights |
| **Data Return/Destruction** | End-of-contract data handling | Certified destruction, data return procedures |
| **Incident Notification** | Vendor obligation to report security incidents | Notification timeline (should be shorter than organization's regulatory obligations) |
| **Continuous Monitoring Rights** | Ongoing security posture assessment | Periodic assessment rights, continuous monitoring feeds |

### Insurance Contracts

Cyber insurance policies impose specific security requirements as conditions of coverage:

| Common Requirement | Description | UCF Mapping |
|---|---|---|
| Multi-Factor Authentication | MFA on remote access, email, and privileged accounts | UCF-02-002 |
| Endpoint Detection and Response | EDR deployed on all endpoints | UCF-08-002 |
| Backup and Recovery | Regular backups with offline/immutable copies | UCF-03-009, UCF-11-003 |
| Patch Management | Timely patching of critical vulnerabilities | UCF-06-002 |
| Security Awareness Training | Annual training for all employees | UCF-15-001 |
| Incident Response Plan | Documented and tested IR plan | UCF-10-001 |
| Privileged Access Management | PAM controls for administrative accounts | UCF-02-005 |
| Email Security | Advanced email filtering and anti-phishing | UCF-04 (supplementary) |

**Warning**: Failure to maintain insurance prerequisites may void coverage. VISA tracks insurance requirements as mandatory controls.

---

## Third-Party Risk Management Integration

### Third-Party Risk Tiers

VISA classifies third parties by the risk they introduce:

| Tier | Criteria | Assessment Depth | Review Frequency |
|---|---|---|---|
| **Critical** | Processes regulated data, has administrative access, or is a single point of failure | Full security assessment, on-site or detailed remote | Annually |
| **High** | Accesses sensitive data, provides security-relevant services, or is difficult to replace | Detailed security questionnaire, evidence review | Annually |
| **Moderate** | Accesses internal systems or non-sensitive data | Standard security questionnaire | Every 2 years |
| **Low** | No data access, no system access, easily replaceable | Self-certification | Every 3 years |

### Third-Party Assessment Process

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│             │     │              │     │              │     │              │
│  Identify   │────►│    Assess    │────►│   Contract   │────►│   Monitor    │
│  & Classify │     │   Security   │     │   Security   │     │   Ongoing    │
│             │     │   Posture    │     │   Terms      │     │              │
└─────────────┘     └──────────────┘     └──────────────┘     └──────┬───────┘
                                                                      │
                    ┌──────────────┐     ┌──────────────┐            │
                    │              │     │              │            │
                    │  Offboard    │◄────│   Reassess   │◄───────────┘
                    │  Securely    │     │  Periodically│
                    │              │     │              │
                    └──────────────┘     └──────────────┘
```

### Pre-Engagement Assessment

| Assessment Area | Critical Tier | High Tier | Moderate Tier | Low Tier |
|---|---|---|---|---|
| Security Governance | Full review | Questionnaire | Self-attestation | N/A |
| Access Controls | Detailed review | Questionnaire | Self-attestation | N/A |
| Data Protection | Full review | Detailed review | Questionnaire | N/A |
| Incident Response | Plan review + test evidence | Plan review | Confirmation | N/A |
| Business Continuity | Full review | Plan review | Confirmation | N/A |
| Compliance Certifications | Verify + review report | Verify | Verify | N/A |
| Vulnerability Management | Evidence review | Questionnaire | Self-attestation | N/A |
| Subprocessor Management | Full chain review | Inventory review | Confirmation | N/A |
| Physical Security | On-site or SOC report | SOC report | Self-attestation | N/A |
| Personnel Security | Policy review | Confirmation | Self-attestation | N/A |

### Ongoing Monitoring

| Monitoring Activity | Critical | High | Moderate | Low |
|---|---|---|---|---|
| Continuous security rating monitoring (BitSight, SecurityScorecard) | Yes | Yes | Optional | No |
| Annual reassessment | Yes | Yes | Yes (biennial) | Yes (triennial) |
| SOC 2 / ISO 27001 report review | Yes (annually) | Yes (annually) | If available | No |
| Incident notification tracking | Yes | Yes | Yes | No |
| Contractual compliance review | Yes | Yes | At renewal | At renewal |
| Subprocessor change notification | Yes | Yes | No | No |
| Financial health monitoring | Yes | Yes | No | No |

---

## Contractual Security Requirements Template

When negotiating contracts where the organization imposes security requirements, use this template as a baseline:

### Minimum Security Requirements (for Critical and High Tier Vendors)

**Access Management:**
- Multi-factor authentication for all access to organization data
- Least privilege access controls
- Background checks for personnel accessing organization data
- Prompt access revocation upon personnel termination or role change

**Data Protection:**
- Encryption at rest using AES-256 or equivalent
- Encryption in transit using TLS 1.2 or higher
- Data classification and handling aligned with organization's classification scheme
- No commingling of organization data with other customer data without isolation controls

**Incident Management:**
- Security incident notification within 24 hours of detection
- Full incident report within 72 hours
- Cooperation with organization's incident response process
- Preservation of forensic evidence

**Compliance:**
- Maintenance of relevant compliance certifications (SOC 2 Type II, ISO 27001)
- Annual SOC 2 Type II report provided to organization
- Cooperation with organization's audit activities
- Compliance with all applicable data protection regulations

**Business Continuity:**
- Documented business continuity and disaster recovery plans
- Annual testing of recovery procedures
- RPO and RTO commitments aligned with organization's requirements
- Communication plan for service disruptions

**Subprocessing:**
- Prior written notification of new subprocessors
- Organization right to object to subprocessor changes
- Flow-down of security requirements to subprocessors
- Subprocessor inventory maintained and available

**Data Handling at Termination:**
- Return of all organization data in a standard format within 30 days
- Certified destruction of organization data within 90 days
- Written confirmation of destruction
- No data retention beyond contractual obligations

---

## Fourth-Party (Nth-Party) Risk

VISA recognizes that risk extends beyond direct third parties to their subcontractors and suppliers:

### Fourth-Party Risk Considerations

| Consideration | VISA Approach |
|---|---|
| Subprocessor visibility | Require third parties to disclose subprocessors who access organization data |
| Concentration risk | Identify common fourth parties across multiple third-party relationships |
| Cascading breach impact | Assess how a breach at a fourth party could affect the organization |
| Contractual flow-down | Ensure third-party contracts require equivalent security from their subprocessors |
| Monitoring limitations | Accept that direct monitoring of fourth parties is often impractical; rely on contractual protections and third-party governance |

### Supply Chain Risk for Software

| Risk Area | Control | UCF Mapping |
|---|---|---|
| Open source vulnerabilities | Software Composition Analysis (SCA) | UCF-05-004 |
| Malicious dependencies | Dependency pinning, integrity verification | UCF-05-010 |
| Build pipeline compromise | Signed builds, provenance verification | UCF-05-010 |
| Software Bill of Materials | SBOM generation and review | UCF-05-010 |
| Vendor software updates | Patch verification, staged rollout | UCF-06-002 |

---

## Contractual Compliance Tracking

VISA tracks contractual compliance obligations using the following structure:

| Field | Description |
|---|---|
| Obligation ID | Unique identifier |
| Source Contract | Contract name and reference |
| Counterparty | Customer, partner, vendor, or insurer |
| Obligation Description | Specific security obligation |
| UCF Control Mapping | Corresponding UCF control(s) |
| Compliance Status | Compliant, Partially Compliant, Non-Compliant |
| Evidence | Artifacts demonstrating compliance |
| Review Date | When compliance was last verified |
| Next Review | When compliance must be verified again |
| Owner | Person responsible for maintaining compliance |
| Risk if Non-Compliant | Contractual, financial, and reputational consequences |

---

## Integration with VISA Lifecycle

| Phase | Third-Party and Contractual Activities |
|---|---|
| **Plan** | Identify third-party dependencies; review contractual security obligations; classify third-party risk tiers |
| **Design** | Design controls to meet contractual requirements; define third-party integration security architecture |
| **Build** | Implement contractual controls; execute third-party security assessments; finalize contracts with security terms |
| **Operate** | Monitor third-party security posture; track contractual compliance; manage subprocessor changes |
| **Improve** | Reassess third-party risks; update contracts at renewal; improve vendor management processes |
| **Decommission** | Execute data return/destruction; terminate vendor access; close contracts with security confirmation |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
