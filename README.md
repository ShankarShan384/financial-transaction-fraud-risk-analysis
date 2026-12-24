# Financial Transaction Fraud-Risk Analysis

**Personal portfolio project | Microsoft Excel | Synthetic transaction data**

## Overview
This project demonstrates a beginner-level workflow for reviewing financial transaction records, identifying rule-based alerts, and documenting evidence-based follow-up. The workbook contains **500 synthetic transaction records**. It does not contain real customer or payment data.

The project is a learning simulation, not a production fraud-detection system. An alert is an indicator for review, not proof of fraud.

## Workbook contents
- `Read_Me` — purpose and instructions for using the workbook.
- `Transactions` — 500 synthetic records with transaction, customer, timestamp, amount, channel, merchant, city, device, IP, status, reference, alert and review fields.
- `Investigation_Log` — structured fields for documenting checks, evidence, findings, disposition, escalation and analyst notes.
- `Rules_Guide` — alert definitions, rationale, suggested checks and cautions.

## Illustrative alert rules
The workbook includes formula-based flags for:
1. **High value:** amount above ₹50,000.
2. **Duplicate reference:** the same reference ID appears more than once.
3. **Unusual hour:** transaction before 05:00 or from 23:00 onward.
4. **Repeated activity:** three or more transactions for the same customer and device within a 15-minute window.
5. **Multiple failed transactions:** three or more failed transactions associated with the same customer.

These are illustrative practice thresholds, not official bank rules or validated fraud thresholds. The repeated-activity formula uses the customer/device/time window; the multiple-failed-transactions formula groups by customer and status.

## How to use
1. Download and open `Fraud_Investigation_Analyst_Project.xlsx` in Microsoft Excel or a compatible spreadsheet application.
2. Allow formulas to calculate. The `Investigation_Flag` field uses Excel formulas.
3. In `Transactions`, filter `Investigation_Flag` for non-blank values.
4. Select an alert and document the review in `Investigation_Log`.
5. Use `Rules_Guide` to understand the alert and suggested checks.
6. Record what is known, what remains unknown, what evidence was reviewed, and the next action. Use a cautious disposition such as Close, Monitor or Escalate only when supported by the review.

## Review approach
- Validate transaction ID, reference, amount, timestamp, channel and status.
- Compare related activity to identify inconsistencies and possible legitimate explanations, such as retries or processing delays.
- Where available, check corroborating material such as settlement records, invoices/receipts, approval records, authentication logs, failure codes or customer confirmation.
- Document evidence gaps and avoid unsupported conclusions.

## Repository structure
- `README.md` — project overview and usage instructions.
- `investigation_methodology.md` — review method and documentation principles.
- `sample_investigation_cases.md` — five illustrative case-review examples.
- `Fraud_Investigation_Analyst_Project.xlsx` — practice workbook.

## Limitations
- All transaction records are synthetic.
- Simple rules can produce false positives and may miss suspicious activity.
- The workbook does not establish whether any transaction is fraudulent.
- The examples are educational and are not intended for operational, regulatory or customer decisions.

## Skills demonstrated
Excel formula-based checks, transaction review, duplicate detection, data validation, discrepancy analysis, risk-indicator review, evidence-gap identification and structured investigation documentation.
