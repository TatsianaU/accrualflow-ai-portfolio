# Calculation Examples

All invoices, companies and amounts are fictional. The results were calculated by the application. Account numbers follow SKR03.

## Example 1: Contract across two financial years

**Invoice:** 2 October 2026, net EUR 12,000.00, VAT EUR 2,280.00, gross EUR 14,280.00
**Service period:** 1 October 2026 to 30 September 2027 (365 days)

| Month | Daily: expense | Daily: ARAP balance | Monthly: expense | Monthly: ARAP balance |
| --- | ---: | ---: | ---: | ---: |
| Oct 2026 | 1,019.18 | 10,980.82 | 1,000.00 | 11,000.00 |
| Nov 2026 | 986.30 | 9,994.52 | 1,000.00 | 10,000.00 |
| **Dec 2026** | 1,019.18 | **8,975.34** | 1,000.00 | **9,000.00** |
| Jan 2027 | 1,019.18 | 7,956.16 | 1,000.00 | 8,000.00 |
| Feb 2027 | 920.54 | 7,035.62 | 1,000.00 | 7,000.00 |
| Mar 2027 | 1,019.18 | 6,016.44 | 1,000.00 | 6,000.00 |
| Apr 2027 | 986.30 | 5,030.14 | 1,000.00 | 5,000.00 |
| May 2027 | 1,019.18 | 4,010.96 | 1,000.00 | 4,000.00 |
| Jun 2027 | 986.30 | 3,024.66 | 1,000.00 | 3,000.00 |
| Jul 2027 | 1,019.18 | 2,005.48 | 1,000.00 | 2,000.00 |
| Aug 2027 | 1,019.18 | 986.30 | 1,000.00 | 1,000.00 |
| Sep 2027 | 986.30 | 0.00 | 1,000.00 | 0.00 |
| **Total** | **12,000.00** | | **12,000.00** | |

Check for the daily method: 12,000.00 × 273 / 365 = 8,975.34.

## Example 2: Start in the middle of a month

**Invoice:** 15 December 2026, net EUR 12,000.00
**Service period:** 15 December 2026 to 14 December 2027 (365 days)

Daily method: 17 days fall in December 2026.

| Result | Calculation | Amount in EUR |
| --- | --- | ---: |
| Expense 2026 | 12,000.00 × 17 / 365 | 558.90 |
| ARAP on 31 December 2026 | 12,000.00 × 348 / 365 | 11,441.10 |

This invoice is shown in the [calculation screenshot](../screenshots/03-prepaid-expense-calculation.png).

## Example 3: Service starts after the balance sheet date

**Invoice:** 15 December 2026, net EUR 6,000.00, VAT EUR 1,140.00
**Service period:** 1 January 2027 to 30 June 2027

| Date | Debit | Credit | Amount in EUR |
| --- | --- | --- | ---: |
| 15 Dec 2026 | 4964 Software expense | 1600 Trade payables | 6,000.00 |
| 15 Dec 2026 | 1576 Input VAT 19 % | 1600 Trade payables | 1,140.00 |
| 31 Dec 2026 | 0980 Prepaid expenses | 4964 Software expense | 6,000.00 |
| 31 Jan 2027 | 4964 Software expense | 0980 Prepaid expenses | 1,027.62 |

The full net amount is deferred. No expense remains in 2026. Five further releases follow until June 2027.
