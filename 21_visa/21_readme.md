<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA: Virtual Security Architect

## Purpose

The **Virtual Security Architect (VISA)** is an end-to-end security architecture methodology that provides structured, repeatable guidance across the entire project lifecycle. VISA acts as the authoritative security decision framework for any project, system, or initiative, ensuring that security controls, regulatory compliance, and risk management are embedded from inception through decommission.

VISA is not a replacement for human judgment. It is a systematic approach that ensures no critical security consideration is overlooked, regardless of project complexity, industry sector, or geographic scope.

---

## The Problem VISA Solves

Organizations face compounding challenges when integrating security into projects:

- **Fragmented compliance requirements** across jurisdictions and industries
- **Inconsistent security engagement** depending on which architect is available
- **Late-stage security reviews** that create costly rework
- **Control gaps** between internal policies and external regulatory obligations
- **Lack of traceability** from risk identification through control implementation
- **No systematic method** for determining which frameworks apply to a given project

VISA addresses each of these by providing a deterministic, context-aware methodology.

---

## Core Capabilities

| Capability | Description |
|---|---|
| **Lifecycle Integration** | Security activities mapped to every phase: Plan, Design, Build, Operate, Improve, Decommission |
| **Unified Control Framework** | Single taxonomy covering internal policies, industry standards, and regulatory mandates |
| **Compliance Determination** | Systematic identification of applicable frameworks based on industry, location, data types, and contractual obligations |
| **Industry Sector Profiles** | Pre-built risk and control profiles for Healthcare, Finance, Government, Technology, Retail, Energy, Manufacturing, and more |
| **Geographic Regulatory Matrix** | Jurisdiction-specific requirements mapped across US, EU, UK, APAC, and emerging markets |
| **Assessment Methodology** | Structured approach for control assessment, gap analysis, and remediation planning |
| **Risk-Based Decisions** | Framework for making and documenting security tradeoffs with business context |
| **Contractual Compliance** | Third-party, vendor, and contractual obligation tracking integrated into the control framework |
| **Maturity Model** | Measurement and improvement framework for VISA adoption effectiveness |

---

## How VISA Works

### Step 1: Context Gathering
Collect project metadata: industry sector, geographic scope, data classification, system type, deployment model, third-party dependencies, and contractual obligations.

### Step 2: Compliance Determination
The Compliance Determination Engine processes context inputs and produces a tailored set of applicable regulatory, contractual, and internal control requirements.

### Step 3: Control Selection
The Unified Control Framework maps applicable requirements to specific controls, identifying both mandatory and recommended controls based on risk appetite.

### Step 4: Lifecycle Engagement
VISA defines specific security activities, deliverables, and decision gates at each project lifecycle phase.

### Step 5: Assessment and Gap Analysis
Continuous assessment against selected controls, with gap identification and remediation tracking.

### Step 6: Evidence and Traceability
Every control selection, risk decision, and compliance mapping is documented with full traceability from requirement to implementation.

---

## Document Map

| Document | Location | Purpose |
|---|---|---|
| VISA Overview | `01_overview/visa_overview.md` | Mission, principles, and methodology |
| Lifecycle Integration | `02_lifecycle/visa_lifecycle_integration.md` | Phase-by-phase security activities |
| Unified Control Framework | `03_controls/unified_control_framework.md` | Master control taxonomy |
| Internal Controls | `03_controls/internal_controls.md` | Organization-specific control sets |
| External Controls | `03_controls/external_controls.md` | Regulatory and standards-based controls |
| Compliance Determination Engine | `04_compliance/compliance_determination_engine.md` | Logic for identifying applicable frameworks |
| Industry Sector Profiles | `04_compliance/industry_sector_profiles.md` | Sector-specific requirements |
| Geographic Regulatory Matrix | `04_compliance/geographic_regulatory_matrix.md` | Jurisdiction-based requirements |
| Contractual and Third-Party Compliance | `04_compliance/contractual_and_third_party_compliance.md` | Vendor and contract obligations |
| Assessment Methodology | `05_assessment/assessment_methodology.md` | How to assess and measure |
| Gap Analysis Template | `05_assessment/gap_analysis_template.md` | Structured gap identification |
| Lifecycle Deliverables | `06_deliverables/lifecycle_deliverables.md` | Artifacts per phase |
| Risk-Based Decision Framework | `07_decision_framework/risk_based_decisions.md` | Tradeoff and exception management |
| VISA Maturity Model | `08_maturity/visa_maturity_model.md` | Measuring VISA effectiveness |

---

## Integration with Existing Knowledge Base

VISA builds upon and references the following sections of this repository:

- **Section 00 (Blueprint)**: Security Architecture Lifecycle aligns with VISA lifecycle phases
- **Section 02 (Fundamentals)**: Risk management and threat modeling principles inform VISA assessments
- **Section 03 (Security Domains)**: Domain controls feed into the Unified Control Framework
- **Section 05 (Frameworks and Standards)**: Regulatory frameworks are inputs to the Compliance Determination Engine
- **Section 12 (Architecture Review Playbook)**: Review processes integrate as VISA lifecycle checkpoints
- **Section 17 (Secure-by-Design Playbook)**: Design principles are embedded in VISA's Design phase
- **Section 18 (Threat Modeling Deep Dive)**: Threat modeling methods drive VISA risk analysis
- **Section 20 (Maturity Model)**: Organizational maturity informs VISA engagement depth

---

## Guiding Principles

1. **Context over dogma**: Controls are selected based on actual risk, not checkbox compliance
2. **Proportionality**: Security investment scales with the value and sensitivity of what is protected
3. **Traceability**: Every control maps back to a requirement; every requirement maps to a risk
4. **Lifecycle continuity**: Security is not a phase; it is present at every stage
5. **Adaptability**: VISA adjusts to new regulations, emerging threats, and organizational changes
6. **Evidence-driven**: Assertions are backed by artifacts, not assumptions

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
