# Accounting Rules

This document summarises the rules implemented in the accounting engine. It describes the MVP and does not replace professional judgement or a company's own accounting policy.

## Legal basis

Payments or liabilities before the balance sheet date that represent expense for a specific period after that date are recognised as prepaid expenses: § 250 (1) HGB, *aktive Rechnungsabgrenzung* (ARAP).

## Division of responsibility

| Decision | Made by |
| --- | --- |
| Reading amounts, dates and service periods from the PDF | AI, checked by rules and by the user |
| Suggesting an expense category | AI, can be changed by the user |
| Choosing the account | Configured account mapping or the user |
| Calculating expense, prepaid expense and release | Fixed rules |
| Input VAT treatment | User |
| Approving journal entries | User |

## Allocation

1. The service period is divided into calendar months. The first and last day both count.
2. Each month receives a weight.
   - **Daily method (default):** number of service days in the month.
   - **Monthly method:** 1 for a full month, or service days divided by calendar days for a partial month.
3. The line item amount is distributed by weight. Rounding is cumulative, so the monthly amounts always add up to the original amount.
4. Everything up to the end of the posting month remains expense. Everything later becomes prepaid expense.

The default method applies to new invoices. A different method can be chosen for a single invoice. This requires a reason and a new approval, and it is blocked once entries have been exported.

## Journal entries

| Entry | Debit | Credit | Date |
| --- | --- | --- | --- |
| Invoice posting | Expense, input VAT | Trade payables | Posting date of the invoice |
| ARAP recognition | Prepaid expenses | Expense | End of the posting month |
| Monthly release | Expense | Prepaid expenses | End of each later month |
| Input VAT reclassification | Deductible input VAT | Provisional input VAT | Date chosen by the user |

## Input VAT

The user decides how input VAT is treated.

| Classification | VAT posting | Basis for expense and ARAP |
| --- | --- | --- |
| Deductible | Deductible input VAT account | Net amount |
| Provisionally not deductible | Separate account, reclassified later | Net amount |
| Permanently not deductible | No VAT line, part of the cost | Gross amount |

If the supplier's tax number and VAT ID are both missing, the application shows a warning and asks for an explicit decision. Invoices up to EUR 250 gross are exempt from this request. The decision and the warning are recorded. This is not a determination that input VAT is legally deductible.

## When approval is blocked

- The service period is missing or contradictory (blocks the accrual entries).
- Net, VAT and gross amounts do not agree.
- The expense account is missing or has not been confirmed.
- The tax case is not supported.
- An installation service has not been confirmed as immediate expense.
- The posting period is closed, or the closed-period date has not been set.

Tax hints are displayed separately and do not block approval.

## Corrections and exports

- A correction creates a new invoice version and requires a reason. The PDF and the raw AI response stay unchanged.
- Changes to settings do not alter invoices that were already calculated.
- Exported entries are recorded. An unchanged entry can only be exported again after explicit confirmation. A changed entry is blocked and needs a manual correcting entry.
- A monthly release can only be exported after the related ARAP recognition has been exported.

## Outside the MVP scope

Partial input VAT deduction, 7 % VAT, reverse charge, tax-exempt and foreign transactions, foreign currencies and credit notes.
