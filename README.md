# AccrualFlow AI

**AI-assisted prepaid expense accounting under German commercial law (HGB)**

![Status: functional MVP](https://img.shields.io/badge/status-functional%20MVP-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-React%20%2B%20Express-3178c6)
![Test data: synthetic only](https://img.shields.io/badge/test%20data-synthetic%20only-green)

AccrualFlow AI turns supplier invoices into reviewed journal entry proposals for prepaid expenses. AI reads the invoice. Fixed accounting rules calculate the amounts. An accountant decides what gets approved.

![AccrualFlow AI dashboard with open tasks and prepaid expense balances](screenshots/01-dashboard.png)

> **Status:** Functional MVP under active development. It runs locally, uses synthetic data only, and is not production-ready. See [Current Development Status](#current-development-status).

## Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Core Features](#core-features)
4. [Application Workflow](#application-workflow)
5. [Architecture and Design Principles](#architecture-and-design-principles)
6. [Technology Stack](#technology-stack)
7. [Accounting Logic](#accounting-logic)
8. [Testing and Quality Assurance](#testing-and-quality-assurance)
9. [Current Development Status](#current-development-status)
10. [Roadmap](#roadmap)
11. [Screenshots](#screenshots)
12. [About This Repository](#about-this-repository)
13. [About the Project Creator](#about-the-project-creator)

## Project Overview

When a company pays in advance for a service that extends beyond the balance sheet date, German commercial law (§ 250 (1) HGB) requires the future part to be shown as a prepaid expense. In German this is called *aktive Rechnungsabgrenzung*, or **ARAP**.

AccrualFlow AI supports this process from the PDF invoice to the Excel export:

- It extracts invoice data into a structured format.
- It checks amounts, dates and service periods.
- It calculates how much expense belongs to each month.
- It proposes the journal entries: invoice posting, ARAP recognition and monthly release.
- It exports only entries that a person has approved.

The application supports the accountant. The final professional judgement stays with the user. The user interface is in German, because it is designed for German accounting practice.

## Business Problem

Annual software licences, hosting contracts and maintenance agreements are often invoiced once but used over many months. For each invoice, an accountant typically has to:

| Manual task | How AccrualFlow AI supports it |
| --- | --- |
| Find amounts, dates and service periods in the PDF | Extracts the data and shows it next to the original document |
| Check that net, VAT and gross amounts agree | Validates totals per line item and per tax rate |
| Split the expense across months and financial years | Calculates a monthly schedule that always adds up to the invoice amount |
| Prepare recognition and release entries | Generates balanced journal entry proposals |
| Remember to release the prepaid expense every month | Creates the complete release plan up to a balance of zero |
| Document corrections and decisions | Keeps versions, reasons and the original values |
| Avoid posting the same entry twice | Recognises entries that were already exported |

The practical benefit is a consistent, traceable process in place of individual spreadsheets. Time savings have not been measured, so none are claimed here.

## Core Features

| Feature | What is implemented |
| --- | --- |
| **PDF invoice upload** | Upload of one or several PDFs, with file validation, size limit and duplicate detection by file hash |
| **AI-powered data extraction** | Provider interface with a mock provider (default) and an OpenAI provider, both returning the same structured format |
| **Structured data validation** | Schema validation plus checks on totals, VAT, service periods, missing fields and possible duplicate invoices |
| **Manual data correction** | Header data, amounts, tax data, service periods and line items can be corrected or added. Every correction requires a reason |
| **Rule-based accounting engine** | Deterministic calculation with decimal arithmetic. No AI is involved |
| **Daily and monthly allocation** | Company-wide default method, with a documented override per invoice |
| **Configurable charts of accounts** | SKR03 (default), SKR04 and an individual chart with editable account mappings |
| **Individual expense accounts** | A separate expense account per line item, without changing the global mapping |
| **Input VAT treatment** | Deductible, provisionally not deductible, or permanently not deductible. The choice determines the VAT posting and the cost basis |
| **Journal entry proposals** | Invoice posting, ARAP recognition, monthly release and input VAT reclassification |
| **Human review and approval** | Individual or bulk approval. Open issues block approval, tax hints are shown separately |
| **Versioning and export protection** | Corrections create a new invoice version. Exported entries are protected against silent changes and duplicate export |
| **Excel export** | Workbook with invoice overview, journal entries, accruals and release plan, selected by posting month |

## Application Workflow

```mermaid
flowchart TD
    A["PDF Upload"] --> B["AI Extraction"]
    B --> C["Structured Data"]
    C --> D["Validation"]
    D --> E["Human Review"]
    E --> F["Accounting Engine"]
    F --> G["Journal Entry Proposals"]
    G --> H["Approval"]
    H --> I["Excel Export"]

    E -. "correct data, new version" .-> C
    G -. "open issue" .-> E

    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#1f2937
    classDef rules fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef human fill:#dcfce7,stroke:#16a34a,color:#1f2937
    class B ai
    class C,D,F,G rules
    class E,H human
```

**Purple:** AI. **Blue:** fixed rules. **Green:** human decision.

Invoices without open issues can go straight to calculation. Every journal entry still needs explicit approval before it can be exported.

## Architecture and Design Principles

```mermaid
flowchart LR
    user(["Accountant"]) --> ui

    subgraph FE["Frontend"]
        ui["React application"]
    end

    subgraph BE["Backend: Express API"]
        ingest["Ingestion<br/>file checks, duplicates"]
        extract["Extraction<br/>provider interface"]
        validate["Normalisation<br/>and validation"]
        engine["Accounting engine<br/>deterministic rules"]
        review["Review<br/>corrections, approval"]
        export["Excel export<br/>duplicate protection"]
    end

    subgraph AI["AI providers"]
        mock["Mock provider<br/>default"]
        openai["OpenAI<br/>optional"]
    end

    subgraph DB["Databases"]
        mongo[("MongoDB + GridFS<br/>original PDFs,<br/>raw AI responses")]
        pg[("PostgreSQL<br/>invoices, calculations,<br/>entries, audit log")]
    end

    ui -->|"REST / JSON"| ingest
    ui --> review
    ui --> export
    ingest --> mongo
    ingest --> extract
    extract --> mock
    extract -.-> openai
    extract --> mongo
    extract --> validate
    validate --> pg
    pg <--> engine
    pg <--> review
    pg <--> export
```

**AI extracts, rules calculate.** The AI provider only returns invoice data. Its instructions explicitly exclude creating journal entries, choosing account numbers, calculating prepaid expenses and approving invoices. It may suggest one of three expense categories, which the user can change.

**Deterministic calculations.** The same input always gives the same result. Amounts are handled as decimals, not floating-point numbers. The engine can be tested without any AI call.

**Human in the loop.** Nothing is approved automatically. Missing or contradictory data is flagged for review and never filled in silently.

**Validation and traceability.** The original PDF and the raw AI response remain unchanged. Corrections, approvals, account changes and exports are recorded. Each calculation stores the accounts and the method it used, so later changes in the settings do not alter existing results.

**Separated layers.** The browser never accesses a database or an AI provider directly. API keys stay in the backend. Raw documents and accounting data are held in separate databases.

## Technology Stack

| Area | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite, plain CSS |
| **Backend** | Node.js 22, Express 5, TypeScript, Zod, Multer, ExcelJS |
| **Databases** | PostgreSQL 16 with Prisma 7, MongoDB 7 with GridFS |
| **AI integration** | OpenAI Responses API with PDF input and structured JSON output, mock provider for local use |
| **Testing** | Vitest, Testing Library, jsdom, Supertest |
| **Development tools** | npm workspaces, Docker Compose, tsx, Git |

## Accounting Logic

### Example

A company receives an invoice for a 12-month software subscription. The data is synthetic.

| Invoice data | Value |
| --- | ---: |
| Invoice date | 2 October 2026 |
| Service period | 1 October 2026 to 30 September 2027 |
| Net amount | EUR 12,000.00 |
| VAT 19 % | EUR 2,280.00 |
| Gross amount | EUR 14,280.00 |

The invoice covers 365 days, of which 92 fall in 2026 and 273 in 2027.

More examples: [Calculation examples](examples/calculation-examples.md).

### Daily and monthly allocation

- **Daily:** each month is weighted by its number of service days. This is the default.
- **Monthly:** each full calendar month has the same weight. A partial month counts proportionally.

| Result | Daily | Monthly |
| --- | ---: | ---: |
| Expense October 2026 | 1,019.18 | 1,000.00 |
| ARAP recognised on 31 October 2026 | 10,980.82 | 11,000.00 |
| Release November 2026 | 986.30 | 1,000.00 |
| Release December 2026 | 1,019.18 | 1,000.00 |
| **Expense 2026** | **3,024.66** | **3,000.00** |
| **ARAP balance on 31 December 2026** | **8,975.34** | **9,000.00** |
| ARAP balance on 30 September 2027 | 0.00 | 0.00 |

*Amounts in EUR.* Daily calculation of the year-end balance: 12,000.00 × 273 / 365 = 8,975.34.

### Journal entries

Daily method, SKR03 accounts, input VAT deductible:

| Date | Entry | Debit | Credit | Amount in EUR |
| --- | --- | --- | --- | ---: |
| 2 Oct 2026 | Invoice posting | 4964 Software expense | 1600 Trade payables | 12,000.00 |
| | | 1576 Input VAT 19 % | 1600 Trade payables | 2,280.00 |
| 31 Oct 2026 | ARAP recognition | 0980 Prepaid expenses | 4964 Software expense | 10,980.82 |
| 30 Nov 2026 | Monthly release | 4964 Software expense | 0980 Prepaid expenses | 986.30 |
| 31 Dec 2026 | Monthly release | 4964 Software expense | 0980 Prepaid expenses | 1,019.18 |
| Jan to Sep 2027 | Nine monthly releases | 4964 Software expense | 0980 Prepaid expenses | 8,975.34 in total |

The full invoice is posted first. The part that relates to later months is then moved to prepaid expenses at the end of the posting month and released month by month. Cumulative rounding ensures that the schedule matches the invoice amount to the cent.

If input VAT is classified as permanently not deductible, it becomes part of the cost and the gross amount is allocated instead.

## Testing and Quality Assurance

**Automated tests.** Last full run on 20 December 2026, with temporary databases:

| Suite | Result | Scope |
| --- | --- | --- |
| Backend | 240 of 240 passed | Upload, normalisation, validation, accounting engine, corrections, approval, account mappings, period control, recovery, export |
| Frontend | 72 of 72 passed | Page behaviour, correction form, status logic |

The tests use the mock provider and make no OpenAI calls. They confirm the programmed rules, not the extraction quality of a real AI model.

**Real AI extraction test.** On 20 December 2026, 22 synthetic invoices were processed with a real OpenAI model in a separate environment:

| Measure | Result |
| --- | ---: |
| Field values compared | 541 |
| Correct, including correctly empty | 540 |
| Missing / wrong / invented | 1 / 0 / 0 |
| Average time per document | 13.1 seconds |
| Calculated cost per document | approx. USD 0.046 |
| Ready for approval without further input | 7 of 22 invoices |

These were short, clean, digitally created invoices. The result cannot be transferred to real invoices. See the [full test report](docs/ai-extraction-test.md).

**Manual end-to-end test.** On the same day, I took invoice TAG-H-2026 from the AI-extracted data through review, a change of allocation method, approval and Excel export. The exported accounts, dates and amounts match the stored entries: EUR 100.00 expense in October 2026 and EUR 1,100.00 deferred. See the [test record](docs/manual-end-to-end-test.md).

**Synthetic invoices.** The project uses 22 generated PDF invoices. They cover cases such as multi-year contracts, partial months, leap years, rounding, several line items, incorrect totals, missing or contradictory service periods and an image without readable text. Because the mock provider returns predefined data for known invoices only, not every file is extracted in mock mode.

**Manual functional validation.** I test the application as an accountant in the browser, using synthetic invoices. My findings become documented requirements and, where possible, automated tests. Functional acceptance of the latest features is still in progress.

## Current Development Status

**Functional MVP under active development.**

| Area | Status |
| --- | --- |
| Upload, validation, correction, calculation, approval, Excel export | Implemented and covered by automated tests |
| Charts of accounts, both allocation methods, three input VAT treatments | Implemented, functional acceptance in progress |
| OpenAI integration | Implemented. First systematic test with 22 synthetic invoices completed. **Validation with realistic invoices is pending** |
| Current test environment | Runs in **mock mode**. The AI test used a separate instance |

**Not production-ready**

- If an invoice shows VAT only in total, missing VAT amounts per line item must be added manually before calculation.
- No user accounts, roles or access control. The application is intended for local, single-user use.
- No deployment, monitoring or backup concept
- No data protection assessment for real invoices
- No claim of GoBD or GDPR compliance
- The Excel file contains posting proposals. It is not a certified DATEV import file, and there is no ERP integration.
- Known vulnerabilities in development and installation dependencies still have to be resolved.

**Outside the current MVP scope**

- Partial input VAT deduction
- 7 % VAT, tax-exempt and reverse charge transactions
- Foreign invoices and foreign currencies
- Credit notes

These cases are not calculated automatically and require manual handling outside the application. The tool does not provide tax advice and does not determine whether input VAT is legally deductible.

## Roadmap

1. **Real AI validation:** extend the first test to varied layouts, real scans, multi-page documents and anonymised invoices.
2. **Extraction accuracy:** measure each field over repeated runs and improve the handling of VAT per line item.
3. **End-to-end testing:** automate the full browser workflow from upload to Excel export.
4. **Deployment:** add authentication, secure configuration, backups and monitoring.
5. **Pilot testing:** evaluate the workflow with accountants, after data protection questions are resolved.

The roadmap describes planned work, not existing functionality.

Details: [Roadmap](docs/roadmap.md).

## Screenshots

The user interface is in German. All companies, invoices and amounts are fictional.

### Invoice review with PDF preview

The original document stays next to the extracted data. Here, approval is blocked until the hosting account has been confirmed.

![Invoice review with original PDF, extracted data and a blocking issue](screenshots/02-invoice-review.png)

### Prepaid expense calculation

Daily allocation of a 12-month licence starting on 15 December 2026, with the monthly release plan.

![Prepaid expense calculation with monthly release plan](screenshots/03-prepaid-expense-calculation.png)

### Journal entry proposals

Balanced entries for invoice posting, ARAP recognition and monthly release, each with posting date and accounts.

![Journal entry proposals with accounts, debit and credit](screenshots/04-journal-entry-proposals.png)

### Excel export

Approved entries are selected by type and posting month. Their approval is checked again before the export.

![Excel export with selection and summary](screenshots/05-excel-export.png)

## About This Repository

This is a portfolio repository. It documents the product, the accounting logic and the test results. It does not contain the source code.

| Document | Content |
| --- | --- |
| [Architecture](docs/architecture.md) | Components, data flow and design decisions |
| [Accounting rules](docs/accounting-rules.md) | Allocation, journal entries, input VAT and approval rules |
| [Calculation examples](examples/calculation-examples.md) | Three worked examples with amounts and entries |
| [AI extraction test](docs/ai-extraction-test.md) | Method, results per field group, time, cost and limitations |
| [Manual end-to-end test](docs/manual-end-to-end-test.md) | One invoice from AI extraction to the Excel file |
| [Roadmap](docs/roadmap.md) | Next steps and deferred topics |

I am happy to demonstrate the running application on request.

## About the Project Creator

**Tatsiana Udavichenka**<br>
Certified Financial Accountant (IHK) & AI Product Builder<br>
GitHub: [TatsianaU](https://github.com/TatsianaU)

I am a *Geprüfte Bilanzbuchhalterin (IHK)* and build AI-assisted products for accounting. AccrualFlow AI is based on a recurring problem from accounting practice.

My role in this project:

- Identification of real accounting problems
- Product conception
- Definition of accounting business rules
- Requirements engineering
- AI-assisted software development
- Functional testing and accounting validation

**How it was built:** The code was developed with substantial support from the AI-assisted development tools Claude Code and OpenAI Codex. I define the accounting rules and requirements, decide on the product behaviour and validate the results from a professional perspective.

---

*Portfolio project using synthetic data. Not affiliated with DATEV or OpenAI. No licence for reuse has been granted yet.*
