<!--
Version: 1.0.0
Last Updated: 2026-02-13
Owner: Elemental Security Solutions, LLC
-->

# VISA Compliance Determination Engine

## Purpose

The Compliance Determination Engine (CDE) is the systematic process by which VISA identifies all applicable regulatory, contractual, and standards-based compliance obligations for a given project, system, or business initiative. It eliminates guesswork by using deterministic rules based on objective criteria: industry sector, geographic scope, data types, deployment model, organization type, and contractual context.

---

## How the Engine Works

```
┌───────────────────────────────────────────────────────────────────┐
│                    INPUT: Project Context                         │
│                                                                   │
│  Industry Sector(s)  │  Geographic Scope  │  Data Types          │
│  Deployment Model    │  Organization Type │  Contractual Context │
│  Revenue/Size        │  Customer Base     │  Third Parties       │
└───────────────┬───────────────────────────────────────────────────┘
                │
                ▼
┌───────────────────────────────────────────────────────────────────┐
│              DETERMINATION RULES ENGINE                           │
│                                                                   │
│  Rule Set 1: Industry Triggers ──────────► Framework List        │
│  Rule Set 2: Geographic Triggers ────────► Framework List        │
│  Rule Set 3: Data Type Triggers ─────────► Framework List        │
│  Rule Set 4: Organization Type Triggers ─► Framework List        │
│  Rule Set 5: Contractual Triggers ───────► Framework List        │
│  Rule Set 6: Deployment Model Triggers ──► Framework List        │
└───────────────┬───────────────────────────────────────────────────┘
                │
                ▼
┌───────────────────────────────────────────────────────────────────┐
│              OUTPUT: Compliance Applicability Matrix               │
│                                                                   │
│  Applicable Frameworks  │  Mandatory vs. Recommended             │
│  Key Requirements       │  Reporting Obligations                 │
│  Notification Timelines │  Certification/Attestation Needs       │
└───────────────────────────────────────────────────────────────────┘
```

---

## Input: Project Context Profile

The CDE requires the following inputs to operate. These are collected during the VISA Plan phase.

### 1. Industry Sector(s)

Select all that apply:

| Sector Code | Sector | Sub-Sectors |
|---|---|---|
| IND-HC | Healthcare | Provider, Payer, Pharma, Medical Devices, Health IT, Life Sciences |
| IND-FS | Financial Services | Banking, Insurance, Investment, Payments, Lending, Crypto/Digital Assets |
| IND-GV | Government | Federal, State/Provincial, Local, Defense, Intelligence |
| IND-RT | Retail and E-Commerce | Physical Retail, E-Commerce, Marketplace, Hospitality |
| IND-TC | Technology | SaaS, PaaS, IaaS, Software, Hardware, Telecommunications |
| IND-EN | Energy and Utilities | Electric, Oil/Gas, Water, Nuclear, Renewables |
| IND-MF | Manufacturing | Discrete, Process, Automotive, Aerospace, Industrial IoT |
| IND-ED | Education | Higher Education, K-12, EdTech, Research |
| IND-TR | Transportation | Aviation, Maritime, Rail, Road, Logistics, Pipeline |
| IND-MD | Media and Entertainment | Streaming, Publishing, Gaming, Advertising |
| IND-AG | Agriculture and Food | Agriculture, Food Processing, Food Service |
| IND-RE | Real Estate and Construction | Commercial, Residential, Construction, Smart Buildings |
| IND-LS | Legal and Professional Services | Law Firms, Consulting, Accounting |
| IND-NP | Non-Profit | Charitable, NGO, International Organizations |

### 2. Geographic Scope

Select all jurisdictions where:
- The system operates (infrastructure location)
- Data is stored or processed
- Users or customers are located
- The organization is legally registered

| Region Code | Region | Key Jurisdictions |
|---|---|---|
| GEO-US | United States | Federal, plus state-level (CA, NY, TX, VA, CO, CT, etc.) |
| GEO-EU | European Union | All 27 member states |
| GEO-UK | United Kingdom | England, Scotland, Wales, Northern Ireland |
| GEO-CA | Canada | Federal, plus provincial (QC, BC, AB, ON) |
| GEO-AU | Australia | Federal and state/territory |
| GEO-JP | Japan | National |
| GEO-SG | Singapore | National |
| GEO-IN | India | National and state-level |
| GEO-BR | Brazil | National |
| GEO-ZA | South Africa | National |
| GEO-KR | South Korea | National |
| GEO-CN | China | National and regional |
| GEO-TH | Thailand | National |
| GEO-ME | Middle East | UAE, Saudi Arabia, Israel, Qatar |
| GEO-AF | Africa (other) | Kenya, Nigeria, Ghana, Egypt |
| GEO-LA | Latin America (other) | Mexico, Argentina, Colombia, Chile |
| GEO-AP | Asia-Pacific (other) | New Zealand, Philippines, Indonesia, Malaysia, Vietnam |

### 3. Data Types

Select all data types the system will process, store, or transmit:

| Data Code | Data Type | Description |
|---|---|---|
| DAT-PII | Personally Identifiable Information | Names, email addresses, phone numbers, addresses |
| DAT-SPI | Sensitive Personal Information | SSN, biometric, genetic, precise geolocation, racial/ethnic |
| DAT-PHI | Protected Health Information | Health records, diagnoses, treatment, insurance under HIPAA |
| DAT-PCI | Payment Card Data | Card numbers, CVVs, PINs, cardholder data |
| DAT-FIN | Financial Data | Bank accounts, financial statements, transaction records |
| DAT-EMP | Employee Data | HR records, payroll, performance reviews, benefits |
| DAT-CHD | Children's Data | Data from individuals under 13 (or 16 in EU) |
| DAT-GOV | Government Classified | CUI, Secret, Top Secret, Official Sensitive |
| DAT-IPR | Intellectual Property | Trade secrets, patents, proprietary algorithms, source code |
| DAT-LEG | Legal Data | Attorney-client privileged, litigation holds, contracts |
| DAT-PUB | Public Data | Publicly available information, marketing materials |
| DAT-INT | Internal Data | Internal communications, processes, non-sensitive operations |
| DAT-IOT | IoT/Device Data | Sensor data, telemetry, device identifiers |
| DAT-BIO | Biometric Data | Fingerprints, facial recognition, voice patterns |

### 4. Deployment Model

| Model Code | Model | Description |
|---|---|---|
| DEP-PUB | Public Cloud | AWS, Azure, GCP, or other public cloud provider |
| DEP-PRI | Private Cloud | Organization-owned or dedicated cloud infrastructure |
| DEP-HYB | Hybrid Cloud | Combination of public and private cloud |
| DEP-MUL | Multi-Cloud | Multiple public cloud providers |
| DEP-ONP | On-Premises | Organization-owned data center |
| DEP-COL | Colocation | Third-party data center with organization-owned equipment |
| DEP-SAA | SaaS | Software as a Service (third-party hosted application) |
| DEP-EDG | Edge | Edge computing or IoT deployments |

### 5. Organization Type

| Type Code | Type | Description |
|---|---|---|
| ORG-PUB | Public Company | Publicly traded on any stock exchange |
| ORG-PRI | Private Company | Privately held |
| ORG-GOV | Government Entity | Federal, state, or local government |
| ORG-NPO | Non-Profit | Tax-exempt, charitable, or NGO |
| ORG-EDU | Educational Institution | K-12, higher education, research |
| ORG-CRI | Critical Infrastructure | Designated critical infrastructure operator |
| ORG-DIB | Defense Industrial Base | Defense contractor or subcontractor |
| ORG-SML | Small Business | Under applicable size thresholds for regulatory exemptions |

### 6. Contractual Context

| Context Code | Context | Description |
|---|---|---|
| CON-DPA | Data Processing Agreements | DPAs with customers or partners specifying security requirements |
| CON-SLA | Service Level Agreements | SLAs with availability, security, or compliance commitments |
| CON-INS | Cyber Insurance | Insurance policy with security prerequisites |
| CON-GOV | Government Contract | Contract with government entity imposing security requirements |
| CON-SUP | Supply Chain Requirements | Customer or partner supply chain security requirements |
| CON-CER | Certification Commitments | Commitments to maintain specific certifications (ISO, SOC) |
| CON-BAA | Business Associate Agreement | HIPAA BAA with covered entity |
| CON-SCH | Security Schedule/Exhibit | Contract exhibit specifying security controls |

---

## Determination Rules

### Rule Set 1: Industry Sector Triggers

| Sector | Triggers Framework | Condition |
|---|---|---|
| IND-HC | HIPAA | Processing PHI in the US (covered entity or business associate) |
| IND-HC | HITRUST CSF | Customer or market expectation (healthcare SaaS) |
| IND-HC | FDA 21 CFR Part 11 | Electronic records/signatures for FDA-regulated products |
| IND-FS | SOX | Public company (ORG-PUB) with financial systems |
| IND-FS | GLBA | US financial institution |
| IND-FS | PCI DSS | Processing payment card data (DAT-PCI) |
| IND-FS | DORA | Financial entity operating in EU |
| IND-FS | SWIFT CSP | Using SWIFT messaging network |
| IND-FS | FFIEC Guidance | US banking institution |
| IND-GV + GEO-US | FedRAMP | Cloud service for US federal agencies |
| IND-GV + GEO-US | FISMA/NIST 800-53 | Federal information system |
| IND-GV + GEO-US | CMMC | Defense Industrial Base (ORG-DIB) |
| IND-GV + GEO-US | ITAR/EAR | Defense articles or dual-use technology |
| IND-GV + GEO-US | CJIS | Criminal justice information |
| IND-EN | NERC CIP | Bulk electric system operators |
| IND-EN | TSA Security Directives | Pipeline operators |
| IND-EN | NIS2 | Energy sector in EU (essential entity) |
| IND-TR | TSA Security Directives | Surface transportation and aviation |
| IND-TR | NIS2 | Transport sector in EU |
| IND-MF + GEO-EU | TISAX | Automotive suppliers handling sensitive information |
| IND-ED + GEO-US | FERPA | Educational institutions receiving federal funds |
| IND-TC | SOC 2 | SaaS or service provider (market expectation) |
| IND-RT | PCI DSS | Payment card processing |

### Rule Set 2: Geographic Triggers

| Geography | Triggers Framework | Condition |
|---|---|---|
| GEO-EU | GDPR | Processing personal data of EU data subjects |
| GEO-EU | NIS2 | Essential or important entity in covered sector, meets size threshold |
| GEO-EU | DORA | Financial entity in EU |
| GEO-EU | EU Data Act | Connected product manufacturer or data holder |
| GEO-EU | ePrivacy Directive | Electronic communications, cookies, tracking |
| GEO-UK | UK GDPR / DPA 2018 | Processing personal data under UK jurisdiction |
| GEO-UK | NIS Regulations | Essential service operators in UK |
| GEO-US (CA) | CCPA/CPRA | $25M+ revenue OR 100K+ CA consumer records |
| GEO-US (NY) | NY SHIELD Act | Private data of NY residents |
| GEO-US (VA) | VCDPA | 100K+ VA consumer records |
| GEO-US (CO) | CPA | 100K+ CO consumer records |
| GEO-US (CT) | CTDPA | 100K+ CT consumer records |
| GEO-US (Federal) | FTC Act Sec 5 | All US commercial entities (unfair/deceptive practices) |
| GEO-CA | PIPEDA | Private-sector organizations in Canada |
| GEO-CA (QC) | Law 25 | Personal information in Quebec |
| GEO-BR | LGPD | Processing personal data in Brazil |
| GEO-AU | Privacy Act / APPs | Organizations >$3M AUD turnover |
| GEO-AU | CPS 234 | APRA-regulated financial entities |
| GEO-JP | APPI | Business operators handling personal information |
| GEO-SG | PDPA | Organizations collecting personal data in Singapore |
| GEO-IN | DPDP Act | Processing digital personal data in India |
| GEO-ZA | POPIA | Processing personal information in South Africa |
| GEO-KR | PIPA | Processing personal information in South Korea |
| GEO-CN | PIPL | Processing personal information in China |
| GEO-CN | CSL | Network operators in China |
| GEO-CN | DSL | Data processing activities in China |
| GEO-TH | PDPA | Processing personal data in Thailand |
| GEO-ME (UAE) | PDPL | Processing personal data in UAE |
| GEO-ME (SA) | PDPL | Processing personal data in Saudi Arabia |

### Rule Set 3: Data Type Triggers

| Data Type | Triggers Framework | Condition |
|---|---|---|
| DAT-PCI | PCI DSS 4.0.1 | Any processing, storage, or transmission of cardholder data |
| DAT-PHI + GEO-US | HIPAA | PHI in the US context |
| DAT-PII + GEO-EU | GDPR | PII of EU data subjects |
| DAT-PII + GEO-US (CA) | CCPA/CPRA | If size thresholds met |
| DAT-SPI | Enhanced controls | Under GDPR Art. 9 (special categories), CCPA/CPRA (SPI) |
| DAT-CHD | COPPA (US) | Online services for children under 13 |
| DAT-CHD + GEO-EU | GDPR Art. 8 | Consent for children (varies 13-16 by member state) |
| DAT-GOV + GEO-US | NIST 800-171/CMMC | CUI in non-federal systems |
| DAT-GOV + GEO-US | FISMA | Federal information |
| DAT-BIO + GEO-US (IL) | BIPA | Biometric data in Illinois |
| DAT-BIO + GEO-EU | GDPR Art. 9 | Special category data |
| DAT-FIN + ORG-PUB | SOX | Financial data in public company |
| DAT-EMP + GEO-EU | GDPR | Employee data is personal data under GDPR |

### Rule Set 4: Organization Type Triggers

| Org Type | Triggers Framework | Condition |
|---|---|---|
| ORG-PUB | SOX | All US public companies |
| ORG-PUB | SEC Cybersecurity Rules | Material incident disclosure |
| ORG-GOV + GEO-US | FISMA | Federal agencies |
| ORG-GOV + GEO-US | FedRAMP | Cloud services for federal use |
| ORG-CRI + GEO-EU | NIS2 | Essential entity designation |
| ORG-CRI + GEO-US | CIRCIA | Critical infrastructure incident reporting |
| ORG-DIB | CMMC | Defense contractor with CUI |
| ORG-DIB | DFARS 252.204-7012 | Adequate security for CUI |
| ORG-EDU + GEO-US | FERPA | Student education records |
| ORG-NPO | Varies | Subject to same data protection laws based on data processed |

### Rule Set 5: Contractual Triggers

| Contract Type | Triggers Framework | Condition |
|---|---|---|
| CON-BAA | HIPAA | Business associate relationship |
| CON-GOV + GEO-US | FedRAMP/FISMA | Government cloud contract |
| CON-GOV + ORG-DIB | CMMC | DoD contract with CUI |
| CON-CER (ISO) | ISO/IEC 27001 | Commitment to maintain certification |
| CON-CER (SOC) | SOC 2 | Commitment to provide SOC 2 report |
| CON-DPA + GEO-EU | GDPR Art. 28 | Data processor obligations |
| CON-INS | Insurance prerequisites | MFA, EDR, backup, etc. per policy |
| CON-SCH | Contract-specific | Security controls per contract exhibit |
| CON-SUP | Customer requirements | Supply chain security per customer mandate |

### Rule Set 6: Deployment Model Triggers

| Model | Triggers Framework | Condition |
|---|---|---|
| DEP-PUB | CSA CCM | Cloud security baseline (recommended) |
| DEP-PUB + GEO-US + ORG-GOV | FedRAMP | Federal cloud deployment |
| DEP-PUB / DEP-MUL | Cloud Provider Shared Responsibility | Validate shared responsibility delineation |
| DEP-SAA | SOC 2 | Service organization controls (market expectation) |
| DEP-EDG | IoT Security Standards | Device security, update management |
| Any | NIST CSF 2.0 | Recommended for all deployment models |
| Any | CIS Controls v8 | Recommended for operational security baseline |

---

## Output: Compliance Applicability Matrix

The CDE produces a Compliance Applicability Matrix (CAM) that lists:

| Field | Description |
|---|---|
| Framework Name | Full name and version of the applicable framework |
| Framework Type | Regulatory, Industry Standard, Voluntary, Contractual |
| Trigger Rule(s) | Which CDE rule(s) determined applicability |
| Binding Level | Mandatory, Conditionally Mandatory, Recommended, Voluntary |
| Key Requirements Summary | Top requirements relevant to this project |
| Certification/Attestation Required | Whether formal certification or audit is needed |
| Reporting Obligations | Incident notification timelines, periodic reporting |
| Enforcement Body | Regulatory body or contractual counterparty |
| Non-Compliance Consequences | Penalties, fines, contract breach, market access loss |
| UCF Domain Impact | Which UCF control domains are affected |
| Review Frequency | How often applicability should be re-assessed |

### Example CAM Output

For a healthcare SaaS company (IND-HC, IND-TC) operating in the US and EU (GEO-US, GEO-EU), processing PHI and PII (DAT-PHI, DAT-PII), deployed on public cloud (DEP-PUB), privately held (ORG-PRI), with customer BAAs (CON-BAA) and SOC 2 commitment (CON-CER):

| Framework | Type | Binding | Trigger |
|---|---|---|---|
| HIPAA | Regulatory | Mandatory | IND-HC + DAT-PHI + GEO-US |
| GDPR | Regulatory | Mandatory | DAT-PII + GEO-EU |
| CCPA/CPRA | Regulatory | Conditional | GEO-US (CA) + size threshold |
| HITRUST CSF | Industry | Recommended | IND-HC + IND-TC |
| SOC 2 | Contractual | Mandatory | CON-CER |
| NIST CSF 2.0 | Voluntary | Recommended | Best practice |
| CSA CCM | Voluntary | Recommended | DEP-PUB |
| NIS2 | Regulatory | Conditional | GEO-EU + sector/size threshold |

---

## Maintenance

The CDE must be maintained to reflect:

- New regulations and amendments
- Changed organizational circumstances (new markets, new data types, new contracts)
- Updated framework versions
- New contractual obligations
- Jurisdictional changes (new operations, new customer bases)

VISA recommends re-running the CDE:
- At project inception
- Annually for ongoing systems
- When material changes occur (new geography, new data type, M&A activity)
- When new regulations are enacted that may apply

---

© 2026 Elemental Security Solutions, LLC
Part of the Security Architecture Knowledge Base.
Licensed under the MIT License.
