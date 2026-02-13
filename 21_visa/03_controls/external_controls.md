<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA External Controls

## Purpose

External controls are security controls mandated or recommended by sources outside the organization. These include regulatory requirements, industry standards, contractual obligations, and recognized security frameworks. VISA maps all applicable external controls into the Unified Control Framework to ensure comprehensive, non-duplicative coverage.

---

## External Control Sources

External controls are categorized by their origin and binding nature:

### Tier 1: Legally Mandated (Regulatory)

Controls required by law. Non-compliance carries legal penalties, fines, or enforcement action.

| Framework | Jurisdiction | Applicability Trigger | Penalty Range |
|---|---|---|---|
| **GDPR** | EU/EEA (global reach) | Processing personal data of EU/EEA data subjects | Up to €20M or 4% global turnover |
| **CCPA/CPRA** | California, USA | $25M+ revenue, or 100K+ CA consumer records | $2,500-$7,500 per violation |
| **HIPAA** | USA | Processing Protected Health Information (PHI) | $100-$1.9M per violation category per year |
| **SOX** | USA | Publicly traded companies on US exchanges | Criminal penalties, fines, imprisonment |
| **GLBA** | USA | Financial institutions | Up to $100K per violation for institutions |
| **FERPA** | USA | Educational institutions receiving federal funds | Loss of federal funding |
| **COPPA** | USA | Online services directed at children under 13 | Up to $50,120 per violation |
| **PIPEDA** | Canada | Private-sector organizations collecting personal data | Up to $100K CAD per violation |
| **LGPD** | Brazil | Processing personal data in Brazil or of Brazilian individuals | Up to 2% revenue, capped at R$50M |
| **POPIA** | South Africa | Processing personal information in South Africa | Up to R10M or imprisonment |
| **PDPA** | Singapore | Organizations collecting personal data in Singapore | Up to S$1M |
| **PDPA** | Thailand | Processing personal data in Thailand | Up to THB 5M |
| **Privacy Act** | Australia | Organizations with >$3M AUD turnover handling personal info | Up to AUD $50M |
| **APPI** | Japan | Business operators handling personal information | Criminal penalties, name disclosure |
| **NIS2** | EU | Essential and important entities in critical sectors | Up to €10M or 2% turnover |
| **DORA** | EU | Financial entities and critical ICT service providers | Regulatory sanctions, operational restrictions |
| **EU Data Act** | EU | Manufacturers of connected products, data holders | Regulatory enforcement |
| **CIRCIA** | USA | Critical infrastructure entities | Mandatory incident reporting |
| **UK Data Protection Act 2018** | UK | Processing personal data under UK jurisdiction | Up to £17.5M or 4% global turnover |

### Tier 2: Industry Standards (Mandatory by Industry)

Controls required by industry bodies. Non-compliance results in loss of ability to operate within the industry.

| Standard | Industry | Applicability Trigger | Consequence |
|---|---|---|---|
| **PCI DSS 4.0.1** | Payment Card | Processing, storing, or transmitting cardholder data | Loss of card processing ability, fines |
| **SWIFT CSP** | Banking | Using SWIFT messaging network | Disconnection from SWIFT network |
| **NERC CIP** | Energy | Operating bulk electric system components | Fines up to $1M per day per violation |
| **TSA Security Directives** | Transportation | Pipeline and surface transportation operators | Operational penalties |
| **FedRAMP** | Government (US) | Cloud services sold to US federal agencies | Inability to sell to federal government |
| **CMMC** | Defense (US) | Defense Industrial Base contractors | Loss of DoD contracts |
| **TISAX** | Automotive | Suppliers in the automotive industry (EU) | Loss of supplier relationships |
| **HITRUST CSF** | Healthcare | Healthcare organizations (voluntary but expected) | Market disadvantage |

### Tier 3: Voluntary Standards and Frameworks

Controls from widely recognized frameworks that organizations adopt voluntarily for risk management, market positioning, or customer requirements.

| Framework | Purpose | Common Adoption Trigger |
|---|---|---|
| **NIST CSF 2.0** | Comprehensive cybersecurity risk management | Executive decision, customer requirement, risk management |
| **NIST 800-53** | Detailed security and privacy controls | Federal requirements, comprehensive control baseline |
| **ISO/IEC 27001** | Information security management system | Customer requirement, market positioning, global operations |
| **ISO/IEC 27701** | Privacy information management | GDPR compliance support, privacy program maturity |
| **SOC 2** | Service organization controls attestation | Customer requirement, SaaS/B2B trust |
| **CIS Controls v8** | Prioritized cybersecurity best practices | Operational security improvement, benchmark |
| **CSA CCM** | Cloud security controls matrix | Cloud security governance, customer assurance |
| **COBIT** | IT governance and management | IT governance, SOX support |

### Tier 4: Contractual Obligations

Controls required by business agreements. Non-compliance is a breach of contract.

| Source | Examples |
|---|---|
| Customer Contracts | Security exhibits, data processing agreements, SLAs |
| Partner Agreements | API security requirements, data sharing agreements |
| Insurance Requirements | Cyber insurance policy prerequisites and conditions |
| Merger/Acquisition Obligations | Security representations and warranties |
| Grant Conditions | Research funding security requirements |
| Industry Association Membership | Code of conduct, security pledge requirements |

---

## External Control Mapping Methodology

VISA maps external controls using the following process:

### Step 1: Identify Applicable Sources

Using the Compliance Determination Engine, identify all external control sources that apply to the project based on:
- Industry sector
- Geographic scope
- Data types processed
- Deployment model
- Organizational type
- Contractual obligations

### Step 2: Extract Control Requirements

For each applicable source, extract the specific control requirements. This involves:
- Reviewing the full text of the regulation or standard
- Identifying mandatory vs. recommended controls
- Noting any sector or size-specific exemptions
- Documenting reporting and notification obligations
- Identifying cross-references to other frameworks

### Step 3: Map to UCF

Map each external control requirement to the corresponding UCF control domain and control ID:

**Example Mapping:**

| External Requirement | Source | UCF Control | Notes |
|---|---|---|---|
| Implement MFA for remote access | PCI DSS 4.0 Req 8.4.2 | UCF-02-002 | Applies to all remote CDE access |
| Implement MFA for remote access | HIPAA §164.312(d) | UCF-02-002 | Reasonable and appropriate for ePHI |
| Implement MFA for all user authentication | Internal Policy SEC-AUTH-003 | UCF-02-002 | Exceeds regulatory minimum |
| Encrypt cardholder data at rest | PCI DSS 4.0 Req 3.5 | UCF-03-002 | AES-256 or equivalent |
| Encrypt ePHI at rest | HIPAA §164.312(a)(2)(iv) | UCF-03-002 | Addressable (effectively required) |
| Encrypt personal data at rest | GDPR Art. 32 | UCF-03-002 | Appropriate technical measure |

In this example, implementing UCF-02-002 (MFA) and UCF-03-002 (Encryption at Rest) satisfies multiple external requirements simultaneously.

### Step 4: Identify Gaps

Compare the full set of applicable external requirements against the current UCF control inventory:
- Controls that are required but not yet in the UCF: Add to UCF
- Controls that are partially mapped: Refine the mapping
- Conflicts between frameworks: Implement the most stringent requirement

### Step 5: Document and Track

Create a traceability matrix documenting:
- Each external requirement
- Its UCF mapping
- Implementation status
- Evidence reference
- Assessment result

---

## Handling Framework Conflicts

When external frameworks impose conflicting requirements, VISA applies the following resolution hierarchy:

1. **Legal mandate takes precedence** over voluntary standard
2. **More restrictive requirement takes precedence** over less restrictive
3. **Jurisdiction-specific law takes precedence** over general framework for that jurisdiction
4. **Contractual obligation** must be met even if it exceeds regulatory requirement
5. **Conflict between laws** of different jurisdictions requires legal counsel determination

**Example**: GDPR requires data minimization and purpose limitation. A customer contract requires retention of all transaction data for 7 years. VISA would implement both: minimize collection to what is necessary, but retain required transaction data for 7 years with appropriate access controls and purpose limitation.

---

## External Control Monitoring

External controls require ongoing monitoring for:

| Activity | Frequency | Purpose |
|---|---|---|
| Regulatory Change Tracking | Continuous | Identify new or amended regulations |
| Framework Version Updates | As released | Assess impact of framework revisions |
| Contractual Obligation Review | Upon renewal/amendment | Ensure new obligations are captured |
| Industry Standard Evolution | Annual | Track emerging industry requirements |
| Enforcement Action Monitoring | Continuous | Learn from peer enforcement actions |
| Cross-Border Regulatory Changes | Continuous | Track new jurisdictional requirements |

---

## Key External Control Interactions

Some external control domains have complex interactions that VISA must manage:

### Privacy vs. Security
- GDPR requires data minimization; security monitoring may require data collection
- Resolution: Apply purpose limitation to security data; document legal basis for processing

### Data Localization vs. Cloud
- Some jurisdictions require data residency; cloud architectures may span regions
- Resolution: Use region-specific deployments, data sovereignty controls

### Incident Notification Timelines
- Different frameworks have different notification windows (24h, 72h, 30 days, etc.)
- Resolution: Implement the shortest applicable timeline to satisfy all requirements

### Cross-Border Data Transfers
- GDPR requires SCCs/BCRs; other jurisdictions have their own transfer mechanisms
- Resolution: Map all transfer mechanisms per jurisdiction, implement most comprehensive

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
