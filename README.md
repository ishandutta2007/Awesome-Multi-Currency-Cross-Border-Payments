# Awesome-Multi-Currency-Cross-Border-Payments

# Top Multi-Currency Cross-Border Payments Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on International B2B/B2C Payouts, ISO 20022 & SWIFT/SEPA/ACH Messaging, Interledger Rails & Multi-Currency Orchestration*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multi-Currency Cross-Border Payments**. These systems execute international money transfers, global contractor and vendor mass payouts, multi-currency collections, real-time FX conversion, and automated reconciliation across local clearing rails (ACH, SEPA, Faster Payments, FedNow, UPI, PIX) and international networks (SWIFT, Interledger, stablecoin settlement rails).

**Examples** include Deel Multi-Currency Payments, Wise Business, Airwallex, Payoneer, Revolut Business, Tipalti, OFX, Convera, Papaya Global, and Stripe (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted payment orchestration switches, ISO 20022 (`pain.001` / `pacs.008` / `camt.053`) and SWIFT MT generators/parsers, Interledger Protocol (ILP) nodes, unified banking rail adapters, and cross-border remittance engines — ideal for fintech architects, payment engineers, and global treasury teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Deel Multi-Currency Payments](https://deel.com)**  
  Global payroll and contractor payment platform enabling bulk payouts in 120+ currencies across 150+ countries with localized withdrawal methods.

- **[Wise Business](https://wise.com)**  
  International business account and payout API offering mid-market FX rates, local receiving accounts, and batch cross-border transfers in 40+ currencies.

- **[Airwallex](https://airwallex.com)**  
  End-to-end global payments and financial infrastructure delivering local clearing rails, multi-currency wallets, and programmatic international payouts.

- **[Payoneer](https://payoneer.com)**  
  Cross-border B2B payment and global mass payout platform designed for international marketplaces, exporters, and remote suppliers.

- **[Revolut Business](https://revolut.com)**  
  Multi-currency corporate account and global transfer platform supporting international wires, local currency accounts, and automated FX rules.

- **[Tipalti](https://tipalti.com)**  
  Global payables automation platform streamlining international supplier onboarding, tax compliance, and multi-currency mass payouts across 196 countries.

- **[OFX](https://ofx.com)**  
  Global money transfer and corporate FX solution supporting cross-border supplier payments, marketplace collections, and currency risk management.

- **[Convera](https://convera.com)**  
  Commercial cross-border B2B payments network processing international wires, local currency disbursements, and FX hedging in 140+ currencies.

- **[Papaya Global](https://papayaglobal.com)**  
  Workforce payments and cross-border payroll settlement platform delivering localized compliance and rapid international bank disbursements.

- **[Stripe (Connect & Global Payouts)](https://stripe.com)**  
  Global payments infrastructure supporting multi-currency acceptance across 135+ currencies and cross-border platform payouts to connected accounts.

## Open-Source GitHub Projects

- **[Hyperswitch](https://github.com/juspay/hyperswitch)**  
  Apache 2.0 open-source composable payments switch written in Rust supporting intelligent multi-PSP routing, cross-border connectors, and automated reconciliation.

- **[Mojaloop](https://github.com)**  
  Linux Foundation open-source real-time clearing and settlement switch engineered for interoperable cross-border and multi-currency instant payment networks.

- **[Rafiki (Interledger)](https://github.com)**  
  Open-source Interledger Protocol (ILP) node and Open Payments server enabling packetized cross-currency transfers across disparate banks and digital wallets.

- **[moov-io/iso20022](https://github.com/topics/iso20022)**  
  Pure Go library and HTTP server for creating, validating, and converting ISO 20022 financial messages across `pacs`, `camt`, and `pain` cross-border schemas.

- **[iso20022.js](https://github.com/topics/sepa)**  
  TypeScript library for generating ACH, SEPA, FedNow, SWIFT, and RTP payment initiations and parsing bank statements in production workflows.

- **[pain001](https://github.com/topics/pain001)**  
  Python library, CLI, and REST/MCP server for generating and XSD-validating ISO 20022 `pain.001` credit transfer initiation files from CSV, SQLite, or JSON.

- **[prowide-iso20022](https://github.com/topics/iso20022)**  
  Comprehensive Java business model and parser for ISO 20022 MX and SWIFT cross-border payment messages (`pacs`, `camt`, `pain`).

- **[SwiftParser-OSS](https://github.com/raosunjoy/swiftparser-oss)**  
  Apache 2.0 open-source parser and validator for SWIFT MT (`MT103`, `MT202`, `MT950`), ISO 20022 XML (`pacs.008`), SEPA SCT, and NACHA ACH formats.

- **[vgi-iso20022](https://github.com/Query-farm/vgi-iso20022)**  
  MIT-licensed DuckDB VGI worker parsing SWIFT MT103/MT202 and ISO 20022 (`pacs`/`camt`/`pain`) messages directly into queryable SQL rows.

- **[Firefly Library Rails](https://github.com/fireflysoftwaresolutions/library-rails)**  
  Java/Spring Boot hexagonal abstraction library providing a unified API across SWIFT, SEPA, ACH, Faster Payments, and RTP rails with bulk payout support.

- **[Moov ACH Gateway](https://github.com/topics/ach-payments)**  
  Distributed, fault-tolerant Go payment gateway automating NACHA ACH batch origination, returns, and settlement operations.

- **[OpenACH](https://github.com/openach/openach)**  
  Free, self-hosted PHP/PostgreSQL ACH origination and payment processing platform for automating batch vendor and payroll disbursements.

- **[Apache Fineract](https://github.com)**  
  Enterprise open-source core banking engine supporting multi-currency accounts, FX rate tables, international remittance workflows, and double-entry ledgers.

- **[Blnk](https://github.com)**  
  Open-source Go double-entry ledger core built for fintech platforms managing multi-currency balances, inflight escrow, and cross-border reconciliation.

- **[Formance Ledger](https://github.com)**  
  Programmable open-source financial ledger and Numscript engine orchestrating multi-currency split payouts, FX conversions, and complex money movement.

- **[Mastercard Cross-Border Services Reference App](https://github.com/Mastercard/crossborder-services-reference-app)**  
  Open-source Java/Spring reference implementation for cross-border B2B, P2B, and P2P quotes, IBAN validation, and international payout workflows.

- **[Multi-Currency-Payment-Processing-API (PayFlow)](https://github.com/puneetdixit200/Multi-Currency-Payment-Processing-API)**  
  Next.js, TypeScript, and PostgreSQL sandbox implementing merchant transfers, FX conversions, settlements, and compliance audit trails.

### Additional Strong Open-Source Options

- **[ibantools](https://github.com/topics/sepa)** for TypeScript/JavaScript validation, formatting, and extraction of international IBAN, BBAN, and BIC/SWIFT codes.
- **[php-swift-sepa-xml](https://github.com/pepperbay/php-swift-sepa-xml)** for generating ISO 20022 SEPA and SWIFT credit transfer and direct debit XML files in PHP.
- **[bankstatementparser](https://github.com/topics/pain001)** for high-throughput Python parsing and two-way reconciliation of `CAMT.053`, `PAIN.001`, `MT940`, and `BAI2` statements.
- **[Stellar Anchor Platform](https://github.com)** for self-hosted fiat-to-stablecoin cross-border remittance anchors and off-ramp payout rails.
- **[CrossBorderPaymentSystem](https://github.com/Mervespm/CrossBorderPaymentSystem)** for Hyperledger Fabric permissioned interbank cross-border settlement workflows.

**Frameworks for building custom systems**: Combine **Hyperswitch** (for multi-PSP routing) with **moov-io/iso20022** or **Firefly Library Rails** (for SWIFT/SEPA/ACH initiation), **Blnk / Formance Ledger**, and **Frankfurter** FX rates for a complete cross-border payout stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-currency cross-border payment systems must comply with international AML/CFT/KYC regulations, OFAC/sanctions screening, FinCEN/EMI licensing, and local central bank FX controls (such as FEMA/LRS in India).
- Self-hosted open-source payout engines require strict idempotency controls, decimal-safe monetary arithmetic, HSM key management, and audited reconciliation pipelines.

---

**Made for fintech architects, global payment engineers, treasury teams, and open-source builders.**  
Let's make multi-currency cross-border payments more open, transparent, and interoperable.
