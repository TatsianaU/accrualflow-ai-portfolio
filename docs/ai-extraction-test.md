# AI Extraction Test

First systematic test of the OpenAI integration, 20 December 2026. The results apply only to this test set.

## Setup

| Item | Value |
| --- | --- |
| Documents | 22 synthetic PDF invoices, fictional companies, one page each |
| Model | `gpt-6.3-astra`, PDF sent as original file |
| Runs | One run per document, processed one after another, no retries |
| Environment | Separate instance with an empty database |
| Comparison | Expected values written down before the first AI call, then compared automatically |

Eleven invoices contain simple text lines. Ten have a basic table layout. One document is an image without readable text, to check whether the model invents data.

## Results

541 field values were compared.

| Result | Count | Meaning |
| --- | ---: | --- |
| Correct value | 361 | Value is on the invoice and was read correctly |
| Correctly empty | 179 | Value is not on the invoice and was left empty |
| Missing | 1 | Value is on the invoice but was not assigned |
| Wrong | 0 | |
| Invented | 0 | |

Of the 362 values printed on the invoices, 361 were read correctly.

The missing value is the net amount of the line item on an invoice without a description or item table. The total net amount was read correctly, and the model reported the assignment as ambiguous.

| Field group | Values compared | Deviations |
| --- | ---: | ---: |
| Invoice number, date, due date, currency | 88 | 0 |
| Supplier and customer, including addresses and VAT IDs | 154 | 0 |
| Net, VAT, gross, discount, VAT rate | 110 | 0 |
| Line items: description and net amount | 54 | 1 missing |
| Line items: service period and service date | 81 | 0 |
| Line items: quantity and unit price (not printed on any invoice) | 54 | 0 |

**Special cases**

- The invoice with incorrect totals was not silently corrected. The printed gross amount was kept and the difference was reported.
- Missing service periods stayed empty.
- The document without readable text returned no invoice data.
- The suggested expense category matched the expected one for 23 of 24 rated line items. The remaining item was returned as "unknown".

## Time and cost

| Measure | Result |
| --- | ---: |
| Average time per document | 13.1 seconds |
| Range | 4.7 to 17.3 seconds |
| Total tokens | 24,647 input, 20,261 output |
| Total cost | approx. USD 1.01 |
| Average cost per document | approx. USD 0.046 |

Cost is calculated from the token counts and the list price on the test date (USD 8 per million input tokens, USD 40 per million output tokens). It is not taken from an invoice.

## What happened after extraction

Correct extraction does not mean that an invoice can be posted without review:

- **7 of 22 invoices** were ready for approval without further input.
- **7 invoices** were blocked because VAT and gross amounts per line item were empty. The invoices show these amounts only in total, so leaving them empty is correct. The accounting engine, however, currently requires them for each line. They have to be added manually.
- **8 invoices** need a professional decision or have other open issues, for example a missing service period, an unconfirmed account or an open input VAT decision.

The second point is the most important finding. The model also behaved inconsistently here: it filled in these amounts for some single-item invoices but not for others.

## Limitations

- The invoices are short, clean and digitally created. Real invoices are more varied.
- No real scan, no photo and no multi-page invoice was tested.
- Each document was processed once, so repeatability is unknown.
- Line VAT amounts, document type, service type and source references were not part of the field comparison.
- The results are not evidence of accuracy on real invoices or of production readiness.

## Next steps

1. Decide how missing VAT amounts per line item should be handled.
2. Repeat the test with varied layouts, real scans and multi-page documents.
3. Run each document several times to measure consistency.
