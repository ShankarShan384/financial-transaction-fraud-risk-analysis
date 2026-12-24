# Sample Investigation Cases

The following are **illustrative review scenarios**, not actual incidents from a bank or confirmed fraud cases. They show how an analyst could document follow-up for the alert types in the workbook. No external evidence is supplied in these examples.

## Case 1 — High-value transaction

**Alert trigger:** Transaction amount is above the workbook's illustrative ₹50,000 threshold.

**Initial checks:** Confirm the transaction ID, amount, currency, date/time, status and customer identifier. Compare the transaction with related activity where available.

**Evidence to request:** Invoice or order, business purpose, approval/authorisation record and settlement confirmation.

**Evidence gap:** The workbook contains transaction fields only; it does not include an invoice, approval or customer explanation.

**Provisional next step:** Request and validate supporting records before deciding whether the activity is expected. A high amount alone is not evidence of fraud.

## Case 2 — Duplicate transaction reference

**Alert trigger:** The same reference ID appears on more than one transaction record.

**Initial checks:** Compare transaction IDs, amounts, timestamps, customer IDs and statuses. Check whether both records represent completed transactions or whether one is a retry, reversal or duplicate entry.

**Evidence to request:** Settlement records, payment processor response and relevant account statement entries.

**Evidence gap:** No settlement or processor records are included in the workbook.

**Provisional next step:** Monitor pending reconciliation. Do not conclude that a customer was charged twice until settlement evidence is checked.

## Case 3 — Unusual transaction hour

**Alert trigger:** Transaction time is before 05:00 or from 23:00 onward.

**Initial checks:** Confirm the recorded timestamp and time-zone assumptions. Review channel, status and other available activity for the customer.

**Evidence to request:** Authentication logs, relevant access records and customer confirmation where appropriate.

**Evidence gap:** The workbook does not contain authentication logs or a verified customer activity profile.

**Provisional next step:** Seek context and supporting records. Out-of-hours transactions can be legitimate.

## Case 4 — Repeated customer/device activity

**Alert trigger:** Three or more transactions for the same customer and device occur within a 15-minute window.

**Initial checks:** Compare timestamps, amounts, merchants, channels and statuses. Determine whether the activity could reflect retries, multiple legitimate purchases or repeated attempts.

**Evidence to request:** System logs, payment processor responses and customer/business confirmation if required.

**Evidence gap:** The workbook does not include detailed processor responses or customer confirmation.

**Provisional next step:** Document the pattern and request additional context before escalating an unexplained pattern.

## Case 5 — Multiple failed transactions

**Alert trigger:** Three or more failed transactions are associated with the same customer.

**Initial checks:** Review the failure statuses, timestamps, channels and device details available in the workbook. Consider whether repeated failures may result from a technical issue or user error.

**Evidence to request:** Failure codes, authentication logs, system logs and payment processor responses.

**Evidence gap:** Detailed failure codes and authentication records are not supplied.

**Provisional next step:** Refer for appropriate technical or security review if the activity remains unexplained after validation.

## Case documentation reminder
For each case, distinguish observed facts from interpretation, record missing evidence, and state the next action. These examples are templates for practice; they must not be represented as completed real-world investigations or confirmed fraud findings.
