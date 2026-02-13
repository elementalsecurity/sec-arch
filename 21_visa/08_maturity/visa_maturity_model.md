<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Maturity Model

## Purpose

The VISA Maturity Model provides a structured framework for measuring, benchmarking, and improving an organization's security architecture capability. It defines five maturity levels across eight capability domains, enabling organizations to assess their current state, set target state goals, and track progress over time.

---

## Maturity Levels

| Level | Name | Description |
|---|---|---|
| **Level 1** | Initial | Security architecture is ad hoc and reactive. Activities occur without repeatable processes. Individual effort drives outcomes. |
| **Level 2** | Developing | Basic security architecture processes are defined but inconsistently applied. Some documentation exists. Awareness of frameworks and controls is growing. |
| **Level 3** | Defined | Security architecture processes are documented, standardized, and consistently applied across the organization. VISA methodology is adopted. |
| **Level 4** | Managed | Security architecture activities are measured, monitored, and governed with metrics. Continuous improvement is practiced. Data drives decisions. |
| **Level 5** | Optimizing | Security architecture is a strategic capability. Processes are continuously refined based on threat intelligence, business change, and operational experience. Predictive and proactive. |

---

## Capability Domains

The maturity model assesses eight capability domains:

### Domain 1: Governance and Strategy

| Level | Characteristics |
|---|---|
| L1 | No formal security architecture governance. Security decisions made ad hoc by available personnel. |
| L2 | Basic security architecture role defined. Some policies exist. Security considered for major projects. |
| L3 | Security Architecture Review Board (ARB) established. Governance framework documented. All projects assessed for security impact. |
| L4 | ARB operates with defined SLAs. Security architecture governance integrated with enterprise architecture and risk management. Metrics tracked. |
| L5 | Security architecture governance informs business strategy. Predictive risk assessment. Architecture decisions proactively shape business capabilities. |

### Domain 2: Compliance and Regulatory Management

| Level | Characteristics |
|---|---|
| L1 | Compliance is reactive, addressed only when auditors or regulators require it. Framework knowledge is limited. |
| L2 | Known compliance requirements are documented. Some framework mappings exist. Compliance is addressed per project. |
| L3 | Compliance Determination Engine is operational. Unified Control Framework maps controls across all applicable frameworks. Systematic gap analysis. |
| L4 | Continuous compliance monitoring is operational. Automated evidence collection. Multi-framework reporting from single control inventory. Regulatory change tracking. |
| L5 | Compliance is predictive: new regulations are assessed before they take effect. Compliance-as-code is implemented. Organization influences regulatory development. |

### Domain 3: Risk Management Integration

| Level | Characteristics |
|---|---|
| L1 | Risk assessment is informal or absent. Risks are identified reactively after incidents. |
| L2 | Risk assessments conducted for major projects. Risk register exists but is not consistently maintained. |
| L3 | Risk assessment is embedded in every project lifecycle. Risk appetite is defined. Risk-based control selection is standard practice. |
| L4 | Quantitative risk analysis supplements qualitative. Risk metrics feed executive reporting. Risk treatment is tracked through closure. |
| L5 | Real-time risk monitoring. Risk models incorporate threat intelligence, business context, and control effectiveness data. Predictive risk analytics. |

### Domain 4: Control Framework and Implementation

| Level | Characteristics |
|---|---|
| L1 | Controls are implemented inconsistently. No standard control taxonomy. Control selection is based on individual knowledge. |
| L2 | Some control standards adopted (e.g., CIS Controls, NIST). Control selection is documented for some projects. |
| L3 | Unified Control Framework (UCF) is adopted. Controls are systematically selected, mapped, and tracked. Internal and external controls integrated. |
| L4 | Control effectiveness is measured. Automated control validation (CSPM, vulnerability scanning, config drift). Control lifecycle management is operational. |
| L5 | Controls are adaptive: auto-scaling based on threat level. Continuous validation. Control optimization based on operational data. Controls-as-code. |

### Domain 5: Lifecycle Integration

| Level | Characteristics |
|---|---|
| L1 | Security is engaged late in the lifecycle (often post-build). No formal security checkpoints. |
| L2 | Security reviews occur at build phase. Some Design phase engagement for high-risk projects. |
| L3 | VISA lifecycle is fully implemented: Plan through Decommission. Decision gates are enforced. Deliverables produced per phase. |
| L4 | Lifecycle activities are measured for effectiveness. Feedback loops operate between Operate/Improve and Design phases. DevSecOps integration. |
| L5 | Security architecture is seamlessly integrated into all delivery methodologies (Agile, DevOps, waterfall). Automated security gates in CI/CD. Real-time architecture feedback. |

### Domain 6: Threat Intelligence and Modeling

| Level | Characteristics |
|---|---|
| L1 | No formal threat modeling. Threats are considered reactively. No threat intelligence consumption. |
| L2 | Threat modeling performed for high-risk projects. Generic threat intelligence consumed (news, alerts). |
| L3 | Threat modeling is standard for all Tier 1 and Tier 2 projects. Sector-specific threat intelligence integrated. MITRE ATT&CK coverage mapping. |
| L4 | Threat models are continuously updated based on operational data and intelligence. Purple team exercises validate threat model accuracy. |
| L5 | Predictive threat modeling using advanced analytics. Threat intelligence drives proactive architecture changes. Organization contributes to threat intelligence sharing. |

### Domain 7: Assessment and Assurance

| Level | Characteristics |
|---|---|
| L1 | Assessments are ad hoc, typically audit-driven. Penetration testing may occur annually. |
| L2 | Regular vulnerability scanning. Annual penetration testing. Gap analysis performed pre-audit. |
| L3 | VISA assessment methodology is fully implemented. Assessments scheduled by risk tier. Evidence management is systematic. |
| L4 | Continuous assessment through automated scanning, monitoring, and validation. Assessment results feed improvement plans. Metrics-driven. |
| L5 | Self-healing assessment: automated detection and remediation. Continuous assurance. Red team and adversary simulation programs. |

### Domain 8: People and Culture

| Level | Characteristics |
|---|---|
| L1 | Security architecture relies on individual expertise. No formal training. Security awareness is minimal. |
| L2 | Security architecture role is defined. Annual security training. Some security champions identified. |
| L3 | Security architecture team is staffed and skilled. Role-specific training programs. Security champion network is operational. |
| L4 | Security architecture career paths defined. Mentorship programs. Cross-functional collaboration. Security culture is measured and improved. |
| L5 | Security architecture is an organizational strategic competency. Innovation and thought leadership. Industry engagement and contribution. |

---

## Maturity Assessment Process

### Step 1: Self-Assessment

Each capability domain is assessed using the maturity level criteria above. For each domain:

1. Review the characteristics at each level
2. Determine which level best describes the current state
3. Identify the highest level where ALL characteristics are consistently met
4. Document evidence supporting the assessment
5. Note any partial achievements at the next level

### Step 2: Score and Visualize

| Domain | Current Level | Target Level | Gap |
|---|---|---|---|
| Governance and Strategy | [1-5] | [1-5] | [0-4] |
| Compliance and Regulatory | [1-5] | [1-5] | [0-4] |
| Risk Management | [1-5] | [1-5] | [0-4] |
| Control Framework | [1-5] | [1-5] | [0-4] |
| Lifecycle Integration | [1-5] | [1-5] | [0-4] |
| Threat Intelligence | [1-5] | [1-5] | [0-4] |
| Assessment and Assurance | [1-5] | [1-5] | [0-4] |
| People and Culture | [1-5] | [1-5] | [0-4] |
| **Overall Average** | [Avg] | [Avg] | [Avg Gap] |

### Step 3: Develop Improvement Roadmap

For each domain where there is a gap between current and target:

| Domain | Current | Target | Key Actions to Advance | Dependencies | Priority |
|---|---|---|---|---|---|
| [Domain] | [Level] | [Level] | [Specific actions] | [What is needed] | [H/M/L] |

### Step 4: Execute and Measure

- Implement improvement actions with clear ownership and timelines
- Measure progress using defined metrics
- Re-assess maturity annually (or semi-annually for organizations in active improvement)
- Report progress to security leadership

---

## Maturity Level Prerequisites

Each level has prerequisites that must be met before advancing:

| Advancing To | Prerequisites |
|---|---|
| Level 2 | Security architecture role exists; basic policies documented; some project engagement |
| Level 3 | VISA methodology adopted; UCF operational; CDE operational; lifecycle gates enforced |
| Level 4 | Metrics defined and collected; continuous monitoring operational; automation in place |
| Level 5 | Predictive capabilities; strategic integration; continuous optimization; thought leadership |

**Important**: Levels cannot be skipped. An organization at Level 1 must achieve Level 2 and Level 3 before targeting Level 4.

---

## Key Metrics by Maturity Level

### Level 3 Metrics (Defined)

| Metric | Description | Target |
|---|---|---|
| VISA Coverage | Percentage of projects that go through VISA engagement | >90% |
| Compliance Framework Coverage | Percentage of applicable frameworks mapped in UCF | 100% |
| Decision Gate Compliance | Percentage of projects that pass all required decision gates | >95% |
| Deliverable Completeness | Percentage of required deliverables produced per lifecycle phase | >90% |
| Gap Remediation Rate | Percentage of identified gaps remediated within target timeline | >80% |

### Level 4 Metrics (Managed)

| Metric | Description | Target |
|---|---|---|
| Control Effectiveness Score | Percentage of controls rated as Effective | >85% |
| Mean Time to Remediate (MTTR) | Average time to remediate identified gaps by severity | Critical <30d, High <90d |
| Exception Count Trend | Trend in active security exceptions | Declining |
| Compliance Audit Findings | Number of audit findings per assessment | <5 per audit |
| Risk Acceptance Volume | Number of active risk acceptances | Stable or declining |
| Automated Control Validation | Percentage of controls validated automatically | >60% |

### Level 5 Metrics (Optimizing)

| Metric | Description | Target |
|---|---|---|
| Predictive Risk Accuracy | Accuracy of predictive risk models | >70% |
| Security Architecture Contribution to Revenue | Measurable business enablement through security architecture | Documented |
| Industry Benchmarking | Maturity relative to industry peers | Above median |
| Innovation Index | New security capabilities introduced per year | Increasing |
| Proactive vs. Reactive Ratio | Ratio of proactive improvements to reactive responses | >3:1 |

---

## Benchmarking Guidance

| Industry | Typical Current Maturity | Recommended Target |
|---|---|---|
| Financial Services | Level 2-3 | Level 4 |
| Healthcare | Level 1-2 | Level 3 |
| Technology/SaaS | Level 2-3 | Level 4 |
| Government (Federal) | Level 2-3 | Level 4 |
| Retail | Level 1-2 | Level 3 |
| Manufacturing | Level 1-2 | Level 3 |
| Energy/Utilities | Level 2-3 | Level 4 |
| Education | Level 1-2 | Level 3 |

---

## Maturity Advancement Patterns

### Common Advancement Strategies

**L1 to L2: Foundation Building**
- Hire or designate security architecture capability
- Document baseline policies and standards
- Begin engaging on high-risk projects
- Adopt a control framework (CIS Controls recommended as starting point)

**L2 to L3: Standardization**
- Adopt VISA methodology
- Implement UCF and CDE
- Enforce lifecycle decision gates
- Standardize deliverables and templates
- Build security champion network

**L3 to L4: Measurement**
- Define and collect key metrics
- Implement continuous monitoring and automated validation
- Integrate with GRC platforms
- Establish feedback loops between phases
- Implement DevSecOps practices

**L4 to L5: Optimization**
- Develop predictive capabilities
- Integrate security architecture with business strategy
- Contribute to industry standards and threat intelligence
- Implement adaptive and self-healing controls
- Measure and demonstrate business value

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
