# Awesome-Financial-Tax-Compliance

# Top Financial & Tax Compliance Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Indirect Tax & Sales/VAT/GST Calculation Engines, E-Invoicing (Peppol/UBL/IRN) & Digital Tax Reporting, Continuous SOC 2 / ISO 27001 / SOX Compliance Automation, Privacy & Data Governance, Statutory XBRL Filings & WORM Tax Archiving*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial & Tax Compliance**. These tax calculation engines, e-invoicing validators, continuous compliance platforms, and statutory reporting suites help finance, tax, and security teams automate indirect tax determination (US Sales Tax, EU VAT, India GST/e-Invoicing/TDS), validate electronic invoices, monitor SOC 2 / ISO 27001 / SOX controls, enforce data privacy (GDPR/DPDP), and archive audit-ready statutory records.

**Examples** include Sage Compliance Management (Sage Intacct & X3 Tax/Compliance), Avalara, Sovos, Vertex, TaxJar (Stripe), Vanta, Drata, OneTrust, AuditBoard, and Workiva (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, open-source indirect tax & ERP compliance engines (ERPNext India/Global Tax & E-Invoicing, Odoo Community Fiscal Localization, SalesTax.js/Tax-Engine, Lago/Kill Bill Tax), e-invoicing & Peppol/UBL/Factur-X validators (Phive, Mustangproject, ZUGFeRD/UBL Toolkits, Invopop GOBL), continuous SOC 2 / SOX / ITGC compliance platforms (CISO Assistant, Eramba, Prowler, Powerpipe/Steampipe), privacy compliance (Fides), and XBRL/WORM archiving tools (Arelle, Paperless-ngx, MinIO Object Lock) — ideal for tax technologists, financial controllers, chartered accountants, compliance engineers, and FinTech architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Sage Compliance Management (Sage Intacct & Sage X3 Tax/Compliance)](https://sage.com)**  
  Built-in multi-jurisdiction tax compliance, automated VAT/GST/Sales Tax reporting, audit trail logging, and regulatory filing suite across Sage financial platforms.

- **[Avalara (AvaTax & E-Invoicing)](https://avalara.com)**  
  Global tax compliance automation cloud calculating real-time Sales Tax, VAT, GST, customs duties, exemption certificates, and mandatory global e-invoicing mandates across 190+ countries.

- **[Sovos](https://sovos.com)**  
  Global continuous transaction controls (CTC), e-invoicing, VAT/Sales Tax determination, and statutory tax information reporting (1099/1042-S) platform for regulated enterprises.

- **[Vertex](https://vertexinc.com)**  
  Enterprise indirect tax determination, compliance reporting, and e-invoicing suite integrating deeply with SAP, Oracle, NetSuite, and Microsoft Dynamics ERPs.

- **[TaxJar (by Stripe)](https://taxjar.com)**  
  Cloud sales tax calculation, nexus tracking, economic threshold alerting, and automated state-by-state return filing platform built for e-commerce and SaaS businesses.

- **[Vanta](https://vanta.com)**  
  Automated trust and compliance management platform continuously monitoring cloud, identity, and financial access controls for SOC 2, ISO 27001, PCI-DSS, HIPAA, and SOX readiness.

- **[Drata](https://drata.com)**  
  Continuous security and compliance automation platform collecting real-time control evidence across cloud infrastructure, HRIS, and code repositories to keep organizations audit-ready year-round.

- **[OneTrust](https://onetrust.com)**  
  Enterprise trust intelligence platform uniting privacy & consent governance (GDPR, CCPA, India DPDP Act), third-party risk, AI governance, and regulatory compliance workflows.

- **[AuditBoard](https://auditboard.com)**  
  Cloud-native audit, risk, and SOX compliance management platform streamlining internal audit workpapers, automated control testing, Segregation of Duties (SoD), and issue remediation.

- **[Workiva](https://workiva.com)**  
  Connected statutory reporting, SEC/ESEF XBRL filing, global tax provisioning, and ESG disclosure platform linking consolidated ERP numbers directly into regulatory filings.

## Open-Source GitHub Projects

- **[Invopop GOBL (`invopop/gobl` - Go Business Language)](https://github.com)**  
  Flagship open-source schema, calculation, and digital-signature engine written in Go for international e-invoicing and tax compliance—supporting VAT/GST tax calculations, Peppol BIS, Factur-X, ZUGFeRD, CFDI, and SDI formats.

- **[ERPNext (`frappe/erpnext` - Global Tax Engine & India GST Compliance)](https://github.com)**  
  Comprehensive 100% open-source enterprise ERP featuring rule-based multi-tier tax templates, HSN/SAC tax categorization, withholding tax (TDS/TCS), e-Invoicing (IRN/QR generation), e-Way Bills, and GSTR-1/2B/3B reconciliation reports.

- **[Odoo Community Edition (`odoo/odoo` - Fiscal Localization & Tax Reporting)](https://github.com)**  
  Modular open-source business suite providing 100+ country-specific fiscal localizations, automated tax-mapping positions, Peppol/UBL electronic invoicing, and cryptographic accounting audit trails.

- **[Phive (`phax/phive` - Peppol & UBL Validation Engine)](https://github.com)**  
  Industry-standard open-source Java validation engine verifying XML electronic invoices against Peppol BIS Billing 3.0, EN 16931, OASIS UBL, and CII Schematron compliance rules.

- **[Mustangproject (`ZUGFeRD/mustangproject`)](https://github.com)**  
  Leading open-source Java library and CLI for generating, parsing, and validating hybrid PDF/A-3 + XML electronic invoices compliant with European **Factur-X / ZUGFeRD** and EN 16931 standards.

- **[CISO Assistant (`intuitem/ciso-assistant-community`) & Eramba (`eramba/eramba`)](https://github.com)**  
  Full-featured open-source Governance, Risk, and Compliance (GRC) platforms (Vanta/Drata/AuditBoard alternatives) managing SOX, SOC 2, ISO 27001, PCI-DSS, and DORA controls, risk registers, and internal audits.

- **[Prowler (`prowler-cloud/prowler`) & Powerpipe + Steampipe (`turbot/powerpipe`)](https://github.com)**  
  Comprehensive open-source continuous compliance scanners automatically collecting point-in-time cryptographic evidence across AWS, Azure, GCP, GitHub, and Okta for SOC 2, PCI-DSS, and ITGC audits.

- **[Fides (`ethyca/fides`)](https://github.com)**  
  Premier open-source data privacy engineering platform (OneTrust alternative) automating data mapping, GDPR/CCPA/DPDP data-subject requests (DSRs), and consent governance across databases and SaaS tools.

- **[Arelle (`Arelle/Arelle`)](https://github.com)**  
  Leading open-source XBRL and iXBRL validation and reporting engine written in Python (Workiva filing core) used by tax authorities, regulators, and enterprises to validate SEC, ESEF, and statutory tax disclosures.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  
  Ultra-fast open-source business rules engine written in Rust empowering tax technologists to author and execute multi-jurisdiction nexus thresholds, product taxability matrices, and withholding tax decision tables in sub-milliseconds.

- **[SalesTax (`valeriansaliou/node-sales-tax`) & VAT Check Libraries (`vatlayer` / VIES Validators)](https://github.com)**  
  Lightweight open-source libraries for validating EU VAT numbers against VIES, checking reverse-charge eligibility, and applying up-to-date global digital-services VAT/GST rates.

- **[Lago (`getlago/lago`) & Kill Bill (`killbill/killbill`)](https://github.com)**  
  Open-source metered billing and subscription platforms supporting multi-jurisdiction tax rates, customer tax-exemption IDs, credit notes, and webhook integration with tax compliance engines.

- **[Medusa (`medusajs/medusa`)](https://github.com)**  
  Modular open-source commerce engine featuring a pluggable `TaxProvider` interface for calculating region-specific VAT/Sales Tax/GST line items across global checkout carts.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  
  Self-hosted open-source document management system with Tesseract OCR, SHA-256 checksums, and Archive Serial Numbers (ASN)—ideal for organizing tax invoices, TDS/1099 certificates, and VAT returns.

- **[MinIO (`minio/minio` - S3 Object Lock WORM Compliance)](https://github.com)**  
  High-performance, Kubernetes-native open-source S3-compatible object storage supporting SEC Rule 17a-4(f), FINRA, and statutory **Write-Once-Read-Many (WORM)** Object Lock immutability for tax and audit archives.

- **[OCRmyPDF (`ocrmypdf/OCRmyPDF`) & Stirling-PDF (`Stirling-Tools/Stirling-PDF`)](https://github.com)**  
  Essential open-source PDF utilities converting scanned tax receipts and signed invoices into searchable, long-term archival **PDF/A** (`ISO 19005`) format required by tax authorities.

- **[ImmuDB (`codenotary/immudb`) & pgAudit (`pgaudit/pgaudit`)](https://github.com)**  
  Cryptographic Merkle-tree immutable database and PostgreSQL audit-logging extension ensuring tax calculation logs, e-invoice payloads, and General Ledger entries remain tamper-evident.

- **[Open Policy Agent (`open-policy-agent/opa`) & Keycloak (`keycloak/keycloak`)](https://github.com)**
