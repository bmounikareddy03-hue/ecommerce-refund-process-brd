# As-Is vs. To-Be Process Flows

## Current State (As-Is): Manual & Fragmented
```mermaid
flowchart TD
    A[Customer Emails Support for Return] --> B[Agent Manually Checks Order & Return Policy]
    B --> C{Eligible?}
    C -- No --> D[Agent Sends Manual Rejection Email]
    C -- Yes --> E[Agent Emails Static Return Address]
    E --> F[Customer Ships Item]
    F --> G[Warehouse Receives & Quarantines Unlabeled Box]
    G --> H[Manual Inspection & Spreadsheet Log]
    H --> I[Finance Uploads Daily CSV Batch to Gateway]
    I --> J[Refund Credited in 5-7 Days]
```

---

## Future State (To-Be): Automated & Event-Driven
```mermaid
flowchart TD
    A[Customer Selects Items in Self-Service Portal] --> B{Auto-Check: Within 30 Days & Returnable?}
    B -- No --> C[Display Instant Policy Reason]
    B -- Yes --> D[Auto-Generate QR Return Label & RMA ID]
    D --> E[Customer Drops Off Package]
    E --> F[Warehouse Scans QR Code Upon Arrival]
    F --> G{QA Inspection Passed?}
    G -- No --> H[Route to Exception Queue & Notify Customer]
    G -- Yes --> I[Webhook Triggers Instant Payment Gateway API]
    I --> J[Real-Time Status Updated to 'Credited' in <24 Hours]
```
