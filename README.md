# Awesome-Automated-Sales-Tax-Vat-Compliance

# Awesome Automated Sales Tax & VAT Compliance [![Awesome](https://awesome.re)](https://awesome.re)

Top Automated Sales Tax Vat Compliance (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source automated sales tax, VAT & GST compliance software, e-invoicing & global tax document engines (Invopop GOBL / Peppol / Factur-X), open-source ERP & accounting suites with multi-country VAT/GST/sales tax automation (Odoo / ERPNext / Akaunting), open-source e-commerce & subscription billing platforms with tax engines (Medusa / Saleor / Lago / Kill Bill), VAT ID validation & tax rate libraries, and commercial SaaS indirect tax platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [E-Invoicing, Global Tax Engines & Fiscal Compliance Standards (Invopop / Peppol / Factur-X)](#e-invoicing-global-tax-engines--fiscal-compliance-standards-invopop--peppol--factur-x)
  - [Open-Source ERP & Accounting Suites with Automated VAT, GST & Sales Tax](#open-source-erp--accounting-suites-with-automated-vat-gst--sales-tax)
  - [Open-Source Subscription Billing & Invoicing Engines with Tax Calculation (Lago / Kill Bill)](#open-source-subscription-billing--invoicing-engines-with-tax-calculation-lago--kill-bill)
  - [Open-Source E-Commerce & Checkout Platforms with Tax Rules (Medusa / Saleor)](#open-source-e-commerce--checkout-platforms-with-tax-rules-medusa--saleor)
  - [VAT Number Validation, Geolocation & Tax Rate Calculation Libraries](#vat-number-validation-geolocation--tax-rate-calculation-libraries)
  - [Tax Audit Trail, Document Archiving & Regulatory RAG Assistants](#tax-audit-trail-document-archiving--regulatory-rag-assistants)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### E-Invoicing, Global Tax Engines & Fiscal Compliance Standards (Invopop / Peppol / Factur-X)

* [Invopop GOBL (Go Business Language)](https://invopop.com) - Open-source engine and JSON/XML schema framework for calculating taxes and generating compliant electronic invoices (Peppol, Factur-X, ZUGFeRD, CFDI, SDI, Verifactu) across international jurisdictions. ([Source Code](https://github.com))
* [Peppol / Oxalis](https://github.com) - Open-source reference implementation of a Peppol Access Point enabling automated cross-border B2B/B2G electronic invoice and tax document exchange.
* [Factur-X / ZUGFeRD Libraries (`mustangproject`)](https://mustangproject.org) - Open-source Java library and CLI tool for reading, writing, and validating hybrid PDF/A-3 + XML e-invoices compliant with European VAT mandates. ([Source Code](https://github.com))
* [KoSIT Validator (EN 16931)](https://github.com) - Official open-source XML validation engine for European electronic invoicing standards (XRechnung / UBL / CII).

### Open-Source ERP & Accounting Suites with Automated VAT, GST & Sales Tax

* [Odoo Accounting & Tax Localization](https://odoo.com) - Modular open-source ERP and accounting suite featuring localized fiscal positions for 100+ countries, automated EU OSS VAT reporting, India GST e-invoicing, and Avalara/TaxCloud connectors. ([Source Code](https://github.com))
* [ERPNext Accounting](https://erpnext.com) - Comprehensive open-source ERP supporting multi-tier tax templates, automated GST/VAT/Sales Tax calculation, reverse-charge mechanisms, and tax return summaries. ([Source Code](https://github.com))
* [Akaunting](https://akaunting.com) - Free, open-source online accounting software for small businesses supporting compound taxes, tax-inclusive/exclusive pricing, and sales tax liability reports. ([Source Code](https://github.com))
* [Invoice Ninja](https://invoiceninja.com) - Leading open-source invoicing and billing platform supporting multi-rate line-item taxes, inclusive/exclusive tax rules, and detailed tax summary reports. ([Source Code](https://github.com))
* [Dolibarr ERP & CRM](https://dolibarr.org) - All-in-one open-source ERP/CRM suite featuring built-in VAT/sales tax calculation, EU intra-community VAT rules, and periodic VAT declaration reports. ([Source Code](https://github.com))

### Open-Source Subscription Billing & Invoicing Engines with Tax Calculation (Lago / Kill Bill)

* [Lago](https://getlago.com) - Open-source metering and usage-based billing API (open-source Stripe Billing / Chargebee alternative) supporting customer-specific tax rates, VAT/GST reverse charge, and invoice generation. ([Source Code](https://github.com))
* [Kill Bill](https://killbill.io) - Enterprise-grade open-source subscription billing and payments platform featuring extensible tax plugins (Avalara AvaTax, custom tax engines) and multi-currency invoicing. ([Source Code](https://github.com))
* [Flexprice](https://flexprice.io) - Open-source usage-based billing and metering infrastructure for AI and SaaS companies supporting configurable tax rules on metered invoices. ([Source Code](https://github.com))

### Open-Source E-Commerce & Checkout Platforms with Tax Rules (Medusa / Saleor)

* [Medusa](https://medusajs.com) - Leading open-source composable commerce platform featuring a modular Tax Provider architecture for regional VAT/GST rates, tax-inclusive pricing, and custom tax overrides. ([Source Code](https://github.com))
* [Saleor](https://saleor.io) - Open-source, GraphQL-first e-commerce platform offering built-in flat-rate country/state tax rules alongside webhook-driven Tax Apps (Avalara, TaxJar). ([Source Code](https://github.com))
* [WooCommerce](https://woocommerce.com) - Ubiquitous open-source e-commerce platform for WordPress with automated geolocation-based tax calculation, EU VAT plugins, and nexus reporting. ([Source Code](https://github.com))
* [Spree Commerce & Solidus](https://solidus.io) - Mature open-source Ruby on Rails e-commerce frameworks supporting zone-based sales tax, VAT categories, and external tax calculation engines. ([Source Code](https://github.com))

### VAT Number Validation, Geolocation & Tax Rate Calculation Libraries

* [pyvat & vat-validation (VIES / HMRC)](https://github.com) - Open-source Python and Node.js libraries for validating European Union (VIES) and UK VAT registration numbers in real time.
* [SalesTax (Node.js / JavaScript)](https://github.com) - Lightweight, offline-capable open-source Node.js library for querying global sales tax, VAT, and GST rates by country/state and validating EU VAT IDs.
* [MaxMind GeoIP2 / GeoLite2 Readers](https://github.com) - Open-source IP geolocation libraries commonly paired with billing checkouts to capture two non-contradictory pieces of customer location evidence for EU VAT compliance.

### Tax Audit Trail, Document Archiving & Regulatory RAG Assistants

* [Paperless-ngx](https://paperless-ngx.com) - Community-supported open-source document management system with OCR and retention tagging for archiving VAT invoices, exemption certificates, and tax returns. ([Source Code](https://github.com))
* [immudb](https://immudb.io) - Open-source immutable database with cryptographic verification engineered for tamper-evident fiscal transaction logs and tax audit trails. ([Source Code](https://github.com))
* [Open WebUI](https://openwebui.com) - Self-hosted AI interface supporting local Ollama models and RAG knowledge bases for querying global VAT/GST legislation, nexus thresholds, and tax manuals privately. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Stripe Tax](https://stripe.com) - Automated global sales tax, VAT, and GST calculation, nexus threshold monitoring, and one-click filing solution built directly into Stripe payments and billing.
* [Avalara (AvaTax & Returns)](https://avalara.com) - Enterprise cloud tax compliance automation platform covering real-time sales/use tax calculation, VAT/GST, exemption certificate management, e-invoicing, and automated filing.
* [TaxJar (Stripe)](https://taxjar.com) - Cloud sales tax automation platform providing rooftop-accurate rate calculations, economic nexus tracking, and automated state-by-state AutoFile returns.
* [Vertex (Vertex O Series & Cloud)](https://vertexinc.com) - Enterprise indirect tax technology provider delivering global sales tax, VAT, and e-invoicing determination integrated across SAP, Oracle, NetSuite, and Salesforce.
* [Anrok](https://anrok.com) - Global sales tax, VAT, and GST compliance platform purpose-built for SaaS, AI, and digital businesses automating nexus monitoring, calculation, registration, and remittance.
* [Sovos](https://sovos.com) - Global tax compliance and regulatory reporting software automating continuous transaction controls (CTC), e-invoicing, VAT determination, and tax filings worldwide.
* [Quaderno](https://quaderno.io) - Automated tax compliance platform for digital products and SaaS managing sales tax, VAT, and GST calculations, threshold alerts, and localized tax receipts.
* [Sphere](https://getsphere.com) - AI-native global indirect tax engine automating VAT, GST, and sales tax registration, real-time calculation, and local filings across 100+ jurisdictions.
* [Numeral](https://numeralhq.com) - White-glove sales tax compliance platform for e-commerce and SaaS automating nexus monitoring, tax registrations, real-time API calculation, and filings.
