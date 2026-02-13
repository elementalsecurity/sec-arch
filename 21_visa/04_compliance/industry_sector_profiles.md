<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Industry Sector Profiles

## Purpose

Industry Sector Profiles provide pre-built security and compliance context for common industry verticals. Each profile identifies the typical regulatory landscape, priority control domains, sector-specific threats, and unique security considerations that VISA must account for when engaging with projects in that sector.

These profiles accelerate the VISA Plan phase by providing a baseline understanding of what matters most in each industry.

---

## How to Use Sector Profiles

1. Identify the primary and secondary industry sectors for the project
2. Review the applicable profile(s) to understand the regulatory baseline and priority risks
3. Use the profile as input to the Compliance Determination Engine (CDE)
4. Supplement with organization-specific context (the profile is a starting point, not a complete assessment)
5. For cross-sector projects (e.g., a fintech processing healthcare payments), combine relevant profiles

---

## Sector Profile: Healthcare (IND-HC)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| HIPAA (Privacy, Security, Breach Notification Rules) | US covered entities and business associates | Mandatory |
| HITECH Act | Extends HIPAA to business associates, increases penalties | Mandatory |
| FDA 21 CFR Part 11 | Electronic records/signatures for FDA-regulated products | Mandatory (medical devices, pharma) |
| GDPR | EU patient data | Mandatory (EU operations) |
| HITRUST CSF | Market expectation for healthcare SaaS | Recommended |
| SOC 2 | Customer requirement for service providers | Common |
| State health privacy laws | Varies by US state (e.g., CA CMIA, TX HB 300) | Mandatory (state-specific) |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-02: IAM | ePHI access must be strictly controlled per HIPAA |
| Critical | UCF-03: Data Protection | ePHI encryption and integrity requirements |
| Critical | UCF-13: Privacy | Patient rights, consent management, minimum necessary |
| Critical | UCF-10: Incident Response | 60-day breach notification requirement (HIPAA) |
| High | UCF-09: Security Operations | Audit trail requirements under HIPAA |
| High | UCF-12: Third-Party | Business Associate Agreements and monitoring |
| High | UCF-11: BC/DR | Patient safety and care continuity |

### Sector-Specific Threats

- **Ransomware targeting hospitals**: Healthcare is the most targeted sector for ransomware
- **Medical device exploitation**: Legacy devices with unpatched vulnerabilities
- **Insider threats**: Clinician snooping on patient records (curiosity-based access)
- **Supply chain**: Compromised medical device firmware or software updates
- **Data exfiltration**: PHI has high black market value ($250+ per record)
- **Regulatory enforcement**: OCR investigations and settlements (multi-million dollar)

### Unique Considerations

- Medical devices may have long lifecycles (10-15 years) with limited patching capability
- Interoperability requirements (HL7 FHIR, DICOM) introduce integration security challenges
- Clinical workflow cannot be interrupted; security controls must not impede patient care
- Business Associate relationships create a chain of compliance obligations
- Research data may require de-identification (Safe Harbor or Expert Determination methods)

---

## Sector Profile: Financial Services (IND-FS)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| SOX | US public financial companies | Mandatory |
| GLBA / Reg S-P | US financial institutions (customer data) | Mandatory |
| PCI DSS 4.0.1 | Card data processing | Mandatory |
| DORA | EU financial entities | Mandatory (EU) |
| NIS2 | EU banking and financial infrastructure | Mandatory (EU) |
| SEC Cybersecurity Rules | US publicly traded companies | Mandatory |
| FFIEC Guidance | US banks and credit unions | Mandatory |
| SWIFT CSP | SWIFT network users | Mandatory |
| NYDFS 23 NYCRR 500 | Financial entities licensed in New York | Mandatory |
| SOC 2 / SOC 1 | Service providers to financial institutions | Common |
| ISO 27001 | Global operations | Recommended |
| Basel III / IV | Capital and risk management | Mandatory |
| MAS TRM | Singapore financial institutions | Mandatory (SG) |
| APRA CPS 234 | Australian regulated entities | Mandatory (AU) |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-02: IAM | Privileged access to financial systems, segregation of duties |
| Critical | UCF-03: Data Protection | Customer financial data, card data, transaction integrity |
| Critical | UCF-01: Governance | SOX internal controls, board-level risk oversight |
| Critical | UCF-09: Security Operations | Fraud detection, transaction monitoring, real-time alerting |
| Critical | UCF-10: Incident Response | Regulatory notification requirements (24h-72h under DORA) |
| Critical | UCF-11: BC/DR | Financial system availability, operational resilience (DORA) |
| High | UCF-12: Third-Party | Critical ICT provider oversight (DORA), fourth-party risk |
| High | UCF-16: Compliance | Multi-framework compliance, evidence management |

### Sector-Specific Threats

- **Advanced Persistent Threats (APTs)**: Nation-state targeting of financial infrastructure
- **Business logic attacks**: Transaction manipulation, wire transfer fraud
- **Account takeover**: Credential stuffing, SIM swapping, social engineering
- **Insider trading facilitation**: Insider access to material non-public information
- **DDoS**: Disruption of trading platforms and banking services
- **Supply chain**: Compromised fintech integrations, API exploitation
- **Regulatory arbitrage**: Attacks targeting jurisdictional gaps

### Unique Considerations

- Real-time transaction processing requires security that does not introduce latency
- Segregation of duties is both a security and regulatory requirement (SOX)
- Third-party ICT provider concentration risk is a DORA focus area
- Digital operational resilience testing (TLPT) every 3 years under DORA
- Crypto/digital asset operations introduce additional regulatory uncertainty
- Cross-border transactions involve multiple jurisdictional requirements simultaneously

---

## Sector Profile: Government (IND-GV)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| FISMA | US federal agencies and systems | Mandatory |
| NIST 800-53 | Federal information systems | Mandatory |
| FedRAMP | Cloud services for federal use | Mandatory |
| CMMC | Defense Industrial Base | Mandatory |
| NIST 800-171 | CUI in non-federal systems | Mandatory |
| CJIS Security Policy | Criminal justice information | Mandatory |
| ITAR / EAR | Defense articles and dual-use technology | Mandatory |
| NIS2 | EU public administration | Mandatory (EU) |
| IRAP | Australian government systems | Mandatory (AU) |
| UK Cyber Essentials | UK government suppliers | Mandatory (UK) |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-02: IAM | PIV/CAC, clearance-based access, need-to-know |
| Critical | UCF-03: Data Protection | Classified and CUI data handling |
| Critical | UCF-04: Network Security | Network segmentation, cross-domain solutions |
| Critical | UCF-14: Physical Security | Facility clearance, SCIF requirements |
| Critical | UCF-15: Human Security | Background investigations, clearance management |
| High | UCF-07: Cloud Security | FedRAMP authorization, IL4/IL5 requirements |
| High | UCF-12: Third-Party | Supply chain risk management (SCRM) |
| High | UCF-06: Infrastructure | System hardening per STIGs |

### Sector-Specific Threats

- **Nation-state espionage**: Targeted campaigns against government networks
- **Insider threats**: Cleared personnel with access to classified information
- **Supply chain compromise**: Hardware and software supply chain targeting
- **Critical infrastructure attacks**: Disruption of government services
- **Social engineering**: Spear phishing of government officials
- **Advanced malware**: Custom malware targeting government environments

### Unique Considerations

- Information classification levels (Unclassified, CUI, Secret, Top Secret) drive control selection
- FedRAMP authorization is a lengthy process (12-18 months) requiring early planning
- Cross-domain solutions require specialized architectures for different classification levels
- Government cloud deployments must use specific impact levels (IL2-IL6)
- Continuous Diagnostics and Mitigation (CDM) program requirements
- Zero trust architecture mandated by Executive Order 14028

---

## Sector Profile: Technology / SaaS (IND-TC)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| SOC 2 | Market expectation for B2B SaaS | Recommended (effectively mandatory) |
| ISO 27001 | Global customer requirements | Recommended |
| GDPR | EU customer data | Mandatory (EU customers) |
| CCPA/CPRA | California customer data | Mandatory (if thresholds met) |
| NIS2 | Digital infrastructure providers in EU | Mandatory (EU) |
| FedRAMP | Selling to US federal agencies | Mandatory (government market) |
| CSA CCM / STAR | Cloud security governance | Recommended |
| PCI DSS | If processing payments | Mandatory |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-05: Application Security | Software is the product; vulnerabilities are business risk |
| Critical | UCF-07: Cloud Security | Cloud-native deployment model |
| Critical | UCF-02: IAM | Multi-tenant isolation, customer access management |
| Critical | UCF-03: Data Protection | Customer data segregation and encryption |
| High | UCF-12: Third-Party | Open source dependencies, SaaS supply chain |
| High | UCF-10: Incident Response | Customer notification obligations, SLA commitments |
| High | UCF-09: Security Operations | Continuous monitoring of production environments |
| High | UCF-06: Infrastructure | CI/CD pipeline security, container security |

### Sector-Specific Threats

- **Software supply chain attacks**: Compromised dependencies, build pipeline injection
- **API exploitation**: Business logic flaws, authentication bypass, rate limiting abuse
- **Multi-tenant data leakage**: Tenant isolation failures, data crossover
- **Credential stuffing**: Automated account takeover attacks
- **Zero-day exploitation**: Targeting of SaaS platforms for mass impact
- **Data breaches**: Customer data exfiltration for sale or extortion

### Unique Considerations

- Multi-tenancy architecture requires strict tenant isolation at every layer
- Continuous deployment means security must be automated in CI/CD pipelines
- Customer security questionnaires drive many compliance investments
- Open source dependency management is a critical security function
- Product security is directly tied to revenue and customer trust
- SOC 2 Type II reports are a sales requirement, not just a compliance exercise

---

## Sector Profile: Retail and E-Commerce (IND-RT)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| PCI DSS 4.0.1 | Card payment processing | Mandatory |
| GDPR | EU customer data | Mandatory (EU) |
| CCPA/CPRA | California consumer data | Mandatory (if thresholds met) |
| State consumer privacy laws | Various US states | Mandatory (state-specific) |
| FTC Act Section 5 | Unfair or deceptive practices | Mandatory (US) |
| ePrivacy Directive | Cookie/tracking in EU | Mandatory (EU) |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-03: Data Protection | Cardholder data, customer PII |
| Critical | UCF-05: Application Security | E-commerce platform security |
| Critical | UCF-02: IAM | Customer accounts, employee POS access |
| Critical | UCF-13: Privacy | Consumer privacy rights, consent management |
| High | UCF-04: Network Security | POS network segmentation, CDE isolation |
| High | UCF-08: Endpoint Security | POS terminal security, kiosk hardening |
| High | UCF-09: Security Operations | Fraud detection, transaction monitoring |

### Sector-Specific Threats

- **Magecart/web skimming**: JavaScript injection to steal payment data
- **Point-of-sale malware**: Memory-scraping malware on POS systems
- **Account takeover**: Credential stuffing against customer accounts
- **Gift card fraud**: Balance theft and fraudulent redemption
- **Supply chain**: Compromised e-commerce plugins and third-party scripts
- **Inventory manipulation**: Bot-driven inventory hoarding and price scraping

### Unique Considerations

- PCI DSS scope reduction through tokenization and P2PE is a priority
- Seasonal traffic spikes (holidays) require resilient security architecture
- Omnichannel environments (online, mobile, in-store) expand the attack surface
- Third-party JavaScript on e-commerce sites requires subresource integrity and CSP
- Customer loyalty programs contain PII that may trigger privacy regulations
- Returns fraud and refund abuse require business logic security

---

## Sector Profile: Energy and Utilities (IND-EN)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| NERC CIP | Bulk Electric System operators | Mandatory (US/CA) |
| NIS2 | Energy sector in EU | Mandatory (EU) |
| TSA Security Directives | Pipeline operators | Mandatory (US) |
| IEC 62443 | Industrial automation and control systems | Recommended |
| NIST CSF | Critical infrastructure | Recommended |
| Nuclear regulations (NRC 10 CFR 73.54) | Nuclear facilities | Mandatory |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-04: Network Security | IT/OT segmentation, SCADA protection |
| Critical | UCF-06: Infrastructure | ICS/SCADA hardening, legacy system protection |
| Critical | UCF-02: IAM | Physical and logical access to critical systems |
| Critical | UCF-11: BC/DR | Grid reliability, service continuity |
| Critical | UCF-10: Incident Response | NERC CIP incident reporting, TSA reporting |
| High | UCF-14: Physical Security | Substation access, generation facility security |
| High | UCF-12: Third-Party | Supply chain for OT components |

### Sector-Specific Threats

- **Nation-state attacks on critical infrastructure**: Targeted disruption of energy systems
- **ICS/SCADA exploitation**: Attacks on industrial control systems
- **Ransomware**: Disruption of operations (Colonial Pipeline-style attacks)
- **Supply chain**: Compromised OT vendor firmware or software
- **Physical-cyber convergence**: Combined physical and cyber attacks
- **Insider threats**: Privileged access to safety-critical systems

### Unique Considerations

- OT environments have different security requirements than IT (availability over confidentiality)
- Legacy systems may be 15-30 years old with no vendor support
- Safety-critical systems require fail-safe behavior, not fail-secure
- IT/OT convergence creates new attack paths from corporate networks to operational systems
- Real-time control requirements preclude many traditional security controls (scanning, patching)
- NERC CIP compliance has specific evidence and documentation requirements

---

## Sector Profile: Manufacturing (IND-MF)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| NIS2 | Manufacturing in EU (important entity) | Mandatory (EU) |
| TISAX | Automotive suppliers | Mandatory (automotive) |
| IEC 62443 | Industrial automation security | Recommended |
| CMMC | Defense manufacturing | Mandatory (defense supply chain) |
| GDPR | EU employee/customer data | Mandatory (EU) |
| Export controls (ITAR/EAR) | Defense and dual-use manufacturing | Mandatory |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-06: Infrastructure | OT/ICS security, factory floor systems |
| Critical | UCF-04: Network Security | IT/OT segmentation, factory network isolation |
| Critical | UCF-03: Data Protection | IP protection, trade secrets, design data |
| High | UCF-12: Third-Party | Supply chain integrity, vendor access |
| High | UCF-02: IAM | Physical access, remote maintenance access |
| High | UCF-08: Endpoint Security | Industrial endpoints, HMIs, PLCs |

### Sector-Specific Threats

- **Industrial espionage**: Theft of manufacturing processes and designs
- **Ransomware**: Production line disruption
- **Supply chain compromise**: Counterfeit components, compromised firmware
- **Remote access exploitation**: Vendor maintenance access as attack vector
- **IoT/IIoT exploitation**: Connected factory sensors and devices
- **Sabotage**: Manipulation of production parameters

### Unique Considerations

- Production uptime is often measured in millions of dollars per hour of downtime
- Smart manufacturing (Industry 4.0) increases the connected attack surface
- Automotive sector has specific requirements (TISAX) for information security
- Defense manufacturing must comply with CMMC and ITAR controls
- Legacy equipment integration requires compensating controls
- Safety systems (SIS) must maintain integrity independent of cybersecurity systems

---

## Sector Profile: Education (IND-ED)

### Regulatory Landscape

| Framework | Applicability | Binding Level |
|---|---|---|
| FERPA | US educational institutions receiving federal funds | Mandatory |
| COPPA | Services directed at children under 13 | Mandatory |
| GDPR | EU student/staff data | Mandatory (EU) |
| State student privacy laws | Various US states | Mandatory (state-specific) |
| GLBA (limited) | Student financial aid data | Mandatory |
| HIPAA | Campus health centers | Mandatory |
| NIST 800-171 | Federally funded research with CUI | Mandatory |

### Priority Control Domains

| Priority | UCF Domain | Rationale |
|---|---|---|
| Critical | UCF-13: Privacy | Student data privacy (FERPA), children's data (COPPA) |
| Critical | UCF-02: IAM | Large user populations, varying access levels |
| High | UCF-03: Data Protection | Research data, student records, financial aid data |
| High | UCF-05: Application Security | Learning management systems, student portals |
| High | UCF-04: Network Security | Open network culture vs. security requirements |
| High | UCF-15: Human Security | Security awareness across diverse populations |

### Sector-Specific Threats

- **Ransomware**: Educational institutions are heavily targeted
- **Research data theft**: Nation-state targeting of research institutions
- **FERPA violations**: Unauthorized access to student records
- **Phishing**: High susceptibility in large, diverse user populations
- **Shadow IT**: Faculty and students using unauthorized cloud services
- **Data breaches**: Large repositories of student PII

### Unique Considerations

- Open network culture conflicts with security requirements
- Diverse user population (students, faculty, staff, researchers, guests)
- Federated research collaborations span institutions and countries
- Limited security budgets relative to the scope of the environment
- BYOD is the norm, not the exception
- Research data may be subject to export controls or classified handling requirements

---

## Cross-Sector Considerations

Organizations operating across multiple sectors must address:

1. **Composite compliance**: The union of all applicable frameworks from all sectors
2. **Data boundary management**: Ensuring sector-specific data handling requirements are maintained
3. **Unified control implementation**: A single control can satisfy requirements from multiple sectors
4. **Conflicting requirements**: Rare but possible; resolve using the CDE conflict resolution hierarchy
5. **Sector-specific incident notification**: Different timelines and authorities for each sector

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
