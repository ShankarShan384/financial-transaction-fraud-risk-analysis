# Investigation Methodology

## Purpose
This methodology describes a consistent learning workflow for reviewing the rule-based alerts in `Fraud_Investigation_Analyst_Project.xlsx`. The dataset is synthetic and the workflow is for portfolio practice only.

## 1. Identify and record the alert
Record the transaction ID, alert reason and relevant date/time. Identify which rule generated the flag. Do not assume that an alert indicates fraud.

## 2. Validate the transaction details
Review the fields available in the workbook:
- Transaction ID and reference ID
- Customer ID
- Transaction date and time
- Amount in INR
- Channel and merchant
- City
- Device ID and IP address
- Transaction status

Check for missing, duplicated, malformed or inconsistent values. Confirm that the timestamp and amount are being interpreted correctly.

## 3. Compare related activity
Depending on the alert, compare related transactions by customer, device, reference, amount, time, channel and status. Consider plausible explanations such as customer retries, shared devices, legitimate out-of-hours activity, delayed updates or processing errors.

## 4. Identify corroborating evidence
The synthetic workbook does not provide external supporting documents. In a real review, relevant evidence may include:
- Bank or payment settlement records
- Invoices, receipts or order records
- Approval or authorisation records
- Authentication and access logs
- System logs and transaction failure codes
- Customer or business-owner confirmation

Record which evidence was actually available and reviewed. Do not state that a document or log was checked when it was not provided.

## 5. Separate facts, interpretation and unknowns
For each case, document:
- **Observed facts:** details directly visible in the transaction data.
- **Interpretation:** why the pattern may warrant further review.
- **Unknowns:** information that is not available in the workbook.
- **Next steps:** checks or records needed to clarify the alert.

## 6. Record a provisional disposition
Use the `Investigation_Log` to document a reasoned status:
- **Close:** the alert is adequately explained by validated information.
- **Monitor:** available information is inconclusive and further observation or information is needed.
- **Escalate:** an unexplained issue requires review by an authorised team.

These are practice dispositions only. Do not label a case confirmed fraud based solely on a formula flag.

## 7. Quality and handling principles
- Preserve the original transaction record.
- Keep notes factual, clear and traceable to the fields reviewed.
- Record evidence gaps and limitations.
- Apply consistent checks across similar alerts.
- Use only synthetic or appropriately authorised data in a public portfolio.

**Core principle:** a rule-based alert is a prompt for investigation, not proof of fraud.
