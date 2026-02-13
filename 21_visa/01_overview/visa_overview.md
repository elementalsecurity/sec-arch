<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Overview: Mission, Principles, and Methodology

## What is VISA?

The **Virtual Security Architect (VISA)** is a structured methodology that systematically applies security architecture principles across the entire project lifecycle. It serves as an always-available security architecture capability that ensures consistent, comprehensive, and context-appropriate security guidance for any project, system, or business initiative.

VISA operates at the intersection of three disciplines:

```
                    ┌─────────────────────┐
                    │  Risk Management    │
                    │  (What can go wrong)│
                    └────────┬────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
    ┌─────────▼──────┐      │     ┌────────▼─────────┐
    │  Security      │      │     │  Compliance      │
    │  Engineering   │◄─────┼────►│  & Governance    │
    │  (How to fix)  │      │     │  (What is required)│
    └────────────────┘      │     └──────────────────┘
                             │
                    ┌────────▼────────────┐
                    │  Business Context   │
                    │  (Why it matters)   │
                    └─────────────────────┘
```

---

## Mission

To provide every project with a security architecture capability that is:

- **Comprehensive**: Covers all control domains, compliance frameworks, and lifecycle phases
- **Contextual**: Adapts to industry, geography, data sensitivity, and organizational risk appetite
- **Consistent**: Delivers the same rigor regardless of who performs the engagement
- **Traceable**: Links every security decision to a business risk and compliance requirement
- **Actionable**: Produces concrete deliverables, not abstract recommendations

---

## VISA Operating Principles

### 1. Risk-First Orientation

Every VISA engagement begins with risk context, not technology selection. Before recommending controls, VISA establishes:

- What assets are in scope
- What threats are credible
- What the business impact of compromise would be
- What the organization's risk appetite is

### 2. Regulatory Determinism

VISA does not guess which compliance frameworks apply. It uses a deterministic process based on:

- **Industry sector** (e.g., healthcare triggers HIPAA; payment processing triggers PCI DSS)
- **Geographic scope** (e.g., EU data subjects trigger GDPR; California residents trigger CCPA/CPRA)
- **Data types** (e.g., PHI, PII, PCI, classified, financial)
- **Deployment model** (e.g., cloud, on-premises, hybrid, multi-cloud)
- **Contractual obligations** (e.g., customer contracts, partner agreements, insurance requirements)
- **Organization type** (e.g., public company triggers SOX; critical infrastructure triggers NIS2/CIRCIA)

### 3. Unified Control Taxonomy

VISA maintains a single control framework that normalizes controls across all applicable standards and regulations. Rather than managing separate control sets for NIST, ISO, PCI, and GDPR independently, VISA maps them to a unified taxonomy where:

- Each control has a canonical identifier
- Multiple regulatory requirements can map to a single control implementation
- Control effectiveness is measured once but satisfies multiple compliance obligations
- Gaps are identified across all applicable frameworks simultaneously

### 4. Lifecycle Embedding

Security is not a gate or a phase in VISA. It is a continuous presence across six lifecycle stages:

| Phase | VISA Role |
|---|---|
| **Plan** | Risk identification, compliance scoping, security requirements |
| **Design** | Threat modeling, control selection, architecture review |
| **Build** | Security validation, secure coding review, configuration hardening |
| **Operate** | Monitoring, incident readiness, control effectiveness measurement |
| **Improve** | Lessons learned, control optimization, maturity advancement |
| **Decommission** | Secure disposal, data retention compliance, access revocation |

### 5. Proportional Response

VISA scales its depth and rigor based on project risk:

| Risk Tier | Engagement Depth | Example |
|---|---|---|
| **Tier 1: Critical** | Full lifecycle engagement with dedicated architecture oversight | Core banking platform, patient records system |
| **Tier 2: High** | Architecture review at Design and Build phases, monitoring guidance | Customer-facing SaaS application, internal HR system |
| **Tier 3: Moderate** | Design review and compliance checklist | Internal tooling, non-sensitive data processing |
| **Tier 4: Low** | Self-service checklist with spot-check validation | Static marketing site, internal wiki |

### 6. Evidence-Driven Assurance

VISA produces artifacts, not opinions. Every engagement generates:

- Documented risk assessments
- Control selection rationale
- Compliance mapping evidence
- Architecture decision records
- Gap analysis with remediation plans
- Traceability matrices linking risks to controls to implementations

---

## VISA Methodology: The Six Phases

### Phase 1: Contextualize

**Objective**: Establish the security context for the engagement.

**Inputs**:
- Project charter or initiative description
- System architecture (proposed or existing)
- Data classification inventory
- Business requirements and constraints
- Organizational policies and standards

**Activities**:
- Identify industry sector(s)
- Determine geographic scope
- Classify data types in scope
- Identify deployment model
- Catalog contractual and regulatory obligations
- Determine risk tier

**Outputs**:
- VISA Context Profile
- Applicable Compliance Framework List
- Risk Tier Classification

---

### Phase 2: Analyze

**Objective**: Identify threats, risks, and control requirements.

**Inputs**:
- VISA Context Profile
- Applicable Compliance Framework List
- Existing control inventory (if available)
- Threat intelligence (sector-specific)

**Activities**:
- Conduct threat modeling (STRIDE, PASTA, or LINDDUN as appropriate)
- Perform risk assessment against identified threats
- Map applicable controls from Unified Control Framework
- Identify existing control coverage and gaps
- Assess third-party and supply chain risk

**Outputs**:
- Threat Model
- Risk Assessment
- Control Requirements Matrix
- Gap Analysis (if existing system)

---

### Phase 3: Prescribe

**Objective**: Define the security architecture and control implementation plan.

**Inputs**:
- Threat Model and Risk Assessment
- Control Requirements Matrix
- Gap Analysis
- Organizational risk appetite

**Activities**:
- Select controls mapped to identified risks
- Define control implementation specifications
- Create security architecture design
- Document architecture decision records (ADRs)
- Define security requirements for development teams
- Establish monitoring and detection requirements

**Outputs**:
- Security Architecture Design Document
- Control Implementation Plan
- Architecture Decision Records
- Security Requirements Specification
- Monitoring and Detection Plan

---

### Phase 4: Validate

**Objective**: Verify that implemented controls meet requirements.

**Inputs**:
- Control Implementation Plan
- Security Requirements Specification
- Implemented system or system components

**Activities**:
- Security design review
- Configuration validation against baselines
- Security testing (SAST, DAST, penetration testing as appropriate)
- Compliance evidence collection
- Control effectiveness testing
- Third-party assessment coordination

**Outputs**:
- Validation Report
- Compliance Evidence Package
- Remediation Items (if applicable)
- Risk Acceptance Documentation (for residual risks)

---

### Phase 5: Monitor

**Objective**: Ensure ongoing control effectiveness and compliance.

**Inputs**:
- Validation Report
- Monitoring and Detection Plan
- Compliance calendar

**Activities**:
- Continuous control monitoring
- Security event analysis
- Compliance status reporting
- Periodic control re-assessment
- Threat landscape monitoring
- Incident response readiness verification

**Outputs**:
- Control Effectiveness Reports
- Compliance Status Dashboard
- Incident Response Readiness Assessment
- Threat Intelligence Briefings (sector-specific)

---

### Phase 6: Evolve

**Objective**: Improve security posture based on operational experience.

**Inputs**:
- Control Effectiveness Reports
- Incident post-mortems
- Threat landscape changes
- Regulatory updates
- Maturity assessment results

**Activities**:
- Lessons learned analysis
- Control optimization
- Framework update integration
- Maturity model progression
- Architecture modernization recommendations
- Decommission planning (when applicable)

**Outputs**:
- Improvement Plan
- Updated Control Framework Mappings
- Maturity Assessment Report
- Decommission Security Plan (when applicable)

---

## VISA Engagement Model

VISA can operate in three modes depending on organizational needs:

### Embedded Mode
VISA is integrated directly into project teams, participating in standups, design sessions, and reviews. Best for Tier 1 and Tier 2 projects.

### Advisory Mode
VISA provides guidance at key decision points and review gates. The project team drives execution with VISA oversight. Best for Tier 2 and Tier 3 projects.

### Self-Service Mode
VISA provides templates, checklists, and automated compliance checks. The project team self-assesses with VISA spot-check validation. Best for Tier 3 and Tier 4 projects.

---

## Key Differentiators

| Traditional Approach | VISA Approach |
|---|---|
| Security review at the end | Security embedded from inception |
| Framework-specific compliance | Unified control framework across all frameworks |
| Reactive risk management | Proactive, context-aware risk identification |
| Generic security requirements | Tailored controls based on sector, geography, and data |
| Point-in-time assessments | Continuous monitoring and improvement |
| Security as cost center | Security as business enabler with measurable outcomes |
| Tribal knowledge | Documented, repeatable, traceable methodology |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
