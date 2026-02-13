<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Geographic Regulatory Matrix

## Purpose

This document maps security and privacy regulatory requirements by geographic jurisdiction. When the VISA Compliance Determination Engine identifies geographic scope, this matrix provides the specific regulatory frameworks, enforcement bodies, key requirements, and cross-border considerations for each jurisdiction.

---

## United States (GEO-US)

### Federal Regulations

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **FTC Act Section 5** | All commercial entities | Reasonable security measures, no deceptive practices | FTC |
| **HIPAA** | Healthcare covered entities and BAs | PHI safeguards, breach notification (60 days), access controls | HHS OCR |
| **GLBA / Reg S-P** | Financial institutions | Customer financial data protection, privacy notices | FTC, SEC, banking regulators |
| **SOX** | Public companies | Internal controls over financial reporting, audit trails | SEC, PCAOB |
| **FISMA** | Federal agencies | NIST 800-53 controls, continuous monitoring | OMB, CISA, agency IGs |
| **FERPA** | Educational institutions | Student record privacy, parental consent, access controls | Dept. of Education |
| **COPPA** | Online services for children <13 | Parental consent, data minimization, secure data handling | FTC |
| **CIRCIA** | Critical infrastructure | Incident reporting (72h), ransom payment reporting (24h) | CISA |
| **SEC Cybersecurity Rules** | Public companies | Material incident disclosure (4 business days), governance disclosure | SEC |
| **DFARS 252.204-7012** | Defense contractors | NIST 800-171 compliance, incident reporting (72h) | DoD |

### State Privacy Laws

| State | Law | Effective Date | Key Thresholds | Unique Provisions |
|---|---|---|---|---|
| **California** | CCPA/CPRA | Jan 2023 | $25M revenue or 100K consumers | Data broker registration, SPI category, opt-out preference signals |
| **Virginia** | VCDPA | Jan 2023 | 100K consumers or 25K+ with >50% revenue from data sales | No private right of action |
| **Colorado** | CPA | Jul 2023 | 100K consumers or 25K+ with data sale revenue | Universal opt-out mechanism |
| **Connecticut** | CTDPA | Jul 2023 | 100K consumers or 25K+ with >25% revenue from data sales | Protections for minors 13-16 |
| **Utah** | UCPA | Dec 2023 | $25M revenue and 100K consumers | Business-friendly, narrower scope |
| **Iowa** | ICDPA | Jan 2025 | 100K consumers or 25K+ with >50% revenue from data sales | No data protection assessment requirement |
| **Indiana** | ICDPA | Jan 2026 | 100K consumers or 25K+ with >50% revenue from data sales | Standard consumer rights framework |
| **Tennessee** | TIPA | Jul 2025 | $25M revenue and 25K+ consumers with >50% data sale revenue | Affirmative defense for NIST framework adoption |
| **Montana** | MCDPA | Oct 2024 | 50K consumers (no revenue threshold) | Low threshold captures smaller businesses |
| **Oregon** | OCPA | Jul 2024 | 100K consumers or 25K+ with >25% revenue from data sales | Includes non-profit organizations |
| **Texas** | TDPSA | Jul 2024 | No revenue or processing threshold | Broadest applicability by scope |
| **Delaware** | DPDPA | Jan 2025 | 35K consumers or 10K+ with >20% revenue from data sales | Low thresholds |
| **New Jersey** | NJDPA | Jan 2025 | 100K consumers or 25K+ with data sale revenue | Financial data exemptions |
| **New York** | NY SHIELD Act | Mar 2020 | Any private data of NY residents | Breach notification, reasonable safeguards |
| **Illinois** | BIPA | 2008 | Any biometric data collection | Private right of action, per-scan damages |

### Key US Cross-Jurisdictional Considerations

- Federal regulations preempt state laws in some areas (HIPAA for health, GLBA for financial)
- No comprehensive federal privacy law; state laws create a patchwork
- Companies operating nationally must comply with the most restrictive applicable state law
- Several states recognize universal opt-out preference signals
- Illinois BIPA remains the most litigation-intensive privacy law in the US

---

## European Union (GEO-EU)

### EU-Wide Regulations

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **GDPR** | All processing of EU personal data | Lawful basis, data subject rights, DPO, DPIA, 72h breach notification, cross-border transfer controls | National DPAs, EDPB |
| **NIS2 Directive** | Essential and important entities | Risk management, incident reporting (24h/72h/30d), supply chain security, management accountability | National competent authorities |
| **DORA** | Financial entities and critical ICT providers | ICT risk management, incident reporting (4h/72h/1mo), resilience testing (TLPT every 3 years), third-party ICT oversight | ESAs (EBA, ESMA, EIOPA) |
| **EU Data Act** | Connected product manufacturers, data holders | User data access, B2B data sharing, cloud portability, interoperability | National authorities |
| **ePrivacy Directive** | Electronic communications, cookies/tracking | Consent for cookies, communication confidentiality | National DPAs |
| **EU AI Act** | AI system providers and deployers | Risk classification, conformity assessments, transparency, human oversight | National market surveillance authorities |
| **EU Cyber Resilience Act** | Digital products with connectivity | Security by design, vulnerability handling, SBOM, incident reporting | National market surveillance |

### Member State Specifics

| Country | National Authority | Key National Additions |
|---|---|---|
| **Germany** | BfDI (federal), State DPAs | IT-Sicherheitsgesetz 2.0, BSI as national cybersecurity authority, KRITIS regulation |
| **France** | CNIL, ANSSI | Loi Informatique et Libertés, ANSSI security certification, SecNumCloud |
| **Netherlands** | AP, NCSC-NL | Wbp/UAVG, critical infrastructure additional requirements |
| **Italy** | Garante, ACN | National cybersecurity perimeter law, ACN as NIS2 authority |
| **Spain** | AEPD, CCN-CERT | LOPDGDD, Esquema Nacional de Seguridad (ENS) |
| **Belgium** | APD/GBA, CCB | National implementing legislation for NIS2 |
| **Ireland** | DPC | Major enforcement authority for Big Tech (EU HQ jurisdiction) |
| **Poland** | UODO, NASK | National Cybersecurity System Act |
| **Sweden** | IMY, MSB | National security protection act |
| **Austria** | DSB | DSG (national GDPR implementation) |

### EU Cross-Border Considerations

- GDPR One-Stop-Shop mechanism: Lead DPA for cross-border processing
- Data transfers outside EU: SCCs, BCRs, adequacy decisions, or derogations
- Adequacy decisions: US (DPF), UK, Japan, South Korea, Canada, others
- NIS2 requires transposition into national law with potential country-specific additions
- DORA is directly applicable (no national transposition needed)

---

## United Kingdom (GEO-UK)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **UK GDPR / DPA 2018** | Processing of UK personal data | Mirrors EU GDPR with UK-specific modifications | ICO |
| **NIS Regulations 2018** | Essential service operators, digital service providers | Risk management, incident notification | Sector-specific competent authorities |
| **PECR** | Electronic marketing, cookies | Consent for marketing, cookie rules | ICO |
| **UK Cyber Security Strategy** | National cybersecurity posture | Guidance for critical national infrastructure | NCSC |
| **Cyber Essentials** | Government suppliers (mandatory), all orgs (recommended) | 5 technical controls: firewalls, secure config, access control, malware protection, patch management | NCSC |
| **Financial Services Regulations** | FCA/PRA-regulated firms | Operational resilience, material outsourcing rules | FCA, PRA |

### UK-Specific Considerations

- Post-Brexit: UK GDPR is separate from EU GDPR; UK adequacy decision from EU is in effect
- ICO enforcement approach may diverge from EU DPAs over time
- UK Data Protection and Digital Information Bill may further modify UK data protection
- International data transfers use UK International Data Transfer Agreement (IDTA) or UK addendum to EU SCCs

---

## Canada (GEO-CA)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **PIPEDA** | Private-sector organizations (federal) | Consent, accountability, limiting collection, accuracy, safeguards | OPC |
| **Quebec Law 25** | Organizations in Quebec | Privacy impact assessments, consent, data portability, breach notification | CAI |
| **PHIPA** | Ontario health information | Health information custodian obligations | IPC Ontario |
| **Alberta PIPA** | Private-sector organizations in Alberta | Similar to PIPEDA with provincial variations | OIPC Alberta |
| **BC PIPA** | Private-sector organizations in BC | Similar to PIPEDA with provincial variations | OIPC BC |
| **OSFI B-13** | Federally regulated financial institutions | IT risk management, incident reporting | OSFI |

### Canada-Specific Considerations

- PIPEDA is substantially similar to GDPR (EU adequacy decision in place)
- Quebec Law 25 is the most GDPR-like provincial law
- Cross-border data transfers are permitted under PIPEDA with adequate protection
- Mandatory breach reporting under PIPEDA (as of 2018)

---

## Asia-Pacific (GEO-AP)

### Australia (GEO-AU)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **Privacy Act 1988 / APPs** | Organizations >$3M AUD turnover | 13 Australian Privacy Principles, breach notification (72h) | OAIC |
| **CPS 234** | APRA-regulated entities | Information security capability, incident notification, testing | APRA |
| **SOCI Act** | Critical infrastructure | Risk management programs, incident reporting | Home Affairs |
| **CDR** | Consumer Data Right (banking, energy) | Data sharing, security standards | ACCC |

### Japan (GEO-JP)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **APPI** | Business operators handling personal info | Consent, purpose specification, security management, breach reporting | PPC |
| **My Number Act** | Individual number (social security) | Strict handling of My Number data | PPC |
| **Cybersecurity Basic Act** | Critical infrastructure | Cybersecurity measures, incident reporting | NISC |

### Singapore (GEO-SG)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **PDPA** | Organizations collecting personal data | Consent, purpose limitation, access/correction rights, breach notification (3 days) | PDPC |
| **Cybersecurity Act** | Critical information infrastructure | Cybersecurity measures, incident reporting, audits | CSA |
| **MAS TRM** | Financial institutions | Technology risk management, outsourcing, cyber resilience | MAS |

### South Korea (GEO-KR)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **PIPA** | All personal information processing | Consent, data minimization, breach notification (72h), DPO requirement | PIPC |
| **Network Act** | IT service providers | Additional cybersecurity obligations | MSIT |
| **Credit Information Act** | Financial data | Credit information handling, rights | FSC |

### India (GEO-IN)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **DPDP Act 2023** | Digital personal data processing in India | Consent, purpose limitation, data fiduciary obligations, breach notification | Data Protection Board |
| **IT Act 2000 / SPDI Rules** | Sensitive personal data | Reasonable security practices (ISO 27001 referenced) | MEITY |
| **RBI Cybersecurity Framework** | Banks and financial institutions | Cybersecurity framework, incident reporting | RBI |
| **SEBI Cybersecurity Framework** | Stock exchanges, depositories | Cybersecurity framework, SOC requirements | SEBI |

### China (GEO-CN)

| Regulation | Scope | Key Requirements | Enforcement |
|---|---|---|---|
| **PIPL** | Personal information processing in China | Consent, purpose limitation, cross-border transfer restrictions, DPO | CAC |
| **CSL** | Network operators | Cybersecurity obligations, data localization, security reviews | CAC, MIIT |
| **DSL** | Data processing activities | Data classification, important data protections, cross-border restrictions | CAC |

### China-Specific Considerations

- Data localization requirements for critical information infrastructure operators
- Cross-border transfers require security assessment, standard contract, or certification
- Important data and personal information have separate cross-border transfer rules
- National standards (GB/T) provide implementation guidance

---

## Latin America (GEO-LA)

| Country | Key Regulation | Key Requirements | Enforcement |
|---|---|---|---|
| **Brazil** | LGPD | Consent, purpose limitation, breach notification, DPO, cross-border transfer controls | ANPD |
| **Mexico** | LFPDPPP | Consent, ARCO rights, security measures, breach notification | INAI |
| **Argentina** | PDPA (Ley 25.326) | Consent, data subject rights, adequate protection | AAIP |
| **Colombia** | Law 1581/2012 | Consent, purpose limitation, cross-border transfer authorization | SIC |
| **Chile** | Law 19.628 (reform pending) | Data subject rights, security measures | Pending DPA creation |

---

## Middle East and Africa (GEO-ME, GEO-AF)

| Country | Key Regulation | Key Requirements | Enforcement |
|---|---|---|---|
| **UAE** | PDPL (Federal Decree-Law 45/2021) | Consent, data subject rights, cross-border transfer restrictions, breach notification | UAE Data Office |
| **Saudi Arabia** | PDPL | Consent, purpose limitation, cross-border transfer authorization | SDAIA |
| **Israel** | Privacy Protection Law | Database registration, data security, cross-border transfers | PPA |
| **South Africa** | POPIA | Consent, processing conditions, breach notification, cross-border transfer controls | Information Regulator |
| **Nigeria** | NDPR/NDPA | Consent, data subject rights, breach notification (72h) | NDPC |
| **Kenya** | Data Protection Act 2019 | Consent, data subject rights, cross-border transfer restrictions | ODPC |
| **Egypt** | Data Protection Law 151/2020 | Consent, data subject rights, cross-border transfer restrictions | Data Protection Center |

---

## Cross-Border Data Transfer Mechanisms

| Mechanism | Applicable Jurisdictions | Description |
|---|---|---|
| EU Standard Contractual Clauses (SCCs) | EU to third countries | Controller-to-controller and controller-to-processor templates |
| UK International Data Transfer Agreement (IDTA) | UK to third countries | UK-specific transfer mechanism |
| Binding Corporate Rules (BCRs) | EU, UK (intra-group) | DPA-approved intra-group transfer framework |
| EU-US Data Privacy Framework (DPF) | EU/UK to US | Self-certification mechanism for US companies |
| Adequacy Decisions | EU to approved countries | Countries deemed to have adequate data protection |
| APEC CBPR | APEC economies | Cross-border privacy rules certification |
| PIPL Security Assessment | China outbound | CAC security assessment for certain data transfers |
| LGPD Adequacy | Brazil to third countries | ANPD determination of adequate protection |

---

## Regulatory Trend Monitoring

VISA recommends tracking these emerging regulatory trends:

| Trend | Regions | Impact |
|---|---|---|
| AI regulation | EU (AI Act), US (state-level), Canada, others | New compliance obligations for AI/ML systems |
| Children's data protection enhancement | US (COPPA 2.0), EU, UK | Stricter requirements for minors' data |
| Comprehensive US federal privacy law | US | Potential harmonization of state patchwork |
| Digital sovereignty and data localization | India, China, Russia, Indonesia, Vietnam | Data residency requirements |
| Cybersecurity incident reporting mandates | US (CIRCIA), EU (NIS2, DORA), AU (SOCI) | Shortened notification timelines |
| Supply chain security regulation | US (CMMC, EO 14028), EU (CRA, NIS2) | Third-party security requirements |
| IoT security standards | EU (CRA), UK (PSTI Act), US (IoT Cybersecurity Act) | Minimum security for connected devices |

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
