# Discovery Interview Notes & Key Pain Points

## 1. Customer Support Team (Tier 1 & Tier 2 Leads)
* **Finding:** Agents manually check order delivery dates, item categories, and return history in three separate tabs before issuing an RMA (Return Merchandise Authorization).
* **Metric:** Average handling time (AHT) per return request is **11 minutes**; 38% of inbound chat volume is customers asking for refund status updates.
* **Requirement Implication:** Need an automated self-service eligibility engine and customer-facing status tracker.

## 2. Warehouse Receiving Team
* **Finding:** Returned packages arrive without scannable RMA barcodes 25% of the time, forcing clerks to set boxes aside for manual lookup.
* **Metric:** Unidentified returns sit in quarantine for an average of **3.5 days** before inspection.
* **Requirement Implication:** System must auto-generate a printable/digital QR return label tied directly to the Order ID.

## 3. Finance & Accounting Team
* **Finding:** Refunds are currently exported via CSV at the end of the day and uploaded manually to the payment gateway portal.
* **Metric:** Manual batch uploads cause a **24–48 hour lag** and occasional duplicate refund errors on partial returns.
* **Requirement Implication:** Automate single-transaction refund API calls upon warehouse QA pass, with automated ledger logging.
