# Manual End-to-End Test

One invoice, followed from AI extraction to the Excel file on 20 December 2026.

| Item | Value |
| --- | --- |
| Invoice | TAG-H-2026, synthetic, software licence |
| Amounts | Net EUR 1,200.00, VAT EUR 228.00, gross EUR 1,428.00 |
| Service period | 1 October 2026 to 30 September 2027 |
| Extraction | Real OpenAI model (`gpt-6.3-astra`), not mock data |
| Environment | Separate test instance |

## Steps

| Step | Carried out by | Result |
| --- | --- | --- |
| Upload and AI extraction | Test script, as part of the [AI extraction test](ai-extraction-test.md) | All 23 compared fields correct, no corrections needed |
| Calculation, daily method | Application | Journal entry proposals created |
| Change to the monthly method, with a reason | Accountant | Proposals recalculated, earlier proposals invalidated |
| Approval of invoice posting and ARAP recognition | Accountant | Both entries approved |
| Excel export for October 2026 | Accountant | Workbook created, export recorded in the audit log |

## Exported entries

| Date | Debit | Credit | Amount in EUR |
| --- | --- | --- | ---: |
| 5 Oct 2026 | 4964 Software expense | 1600 Trade payables | 1,200.00 |
| 5 Oct 2026 | 1576 Input VAT 19 % | 1600 Trade payables | 228.00 |
| 31 Oct 2026 | 0980 Prepaid expenses | 4964 Software expense | 1,100.00 |

Check: EUR 1,200.00 / 12 months = EUR 100.00 per month. One month is expense in October, and eleven months (EUR 1,100.00) are deferred. The release plan in the workbook reduces the balance by EUR 100.00 per month to zero in September 2027.

The workbook was compared with the stored entries. Accounts, dates and amounts match.

## Scope of this test

- It covers one invoice with one line item.
- The eleven monthly releases were calculated but not approved or exported.
- The file was not imported into an accounting system.
