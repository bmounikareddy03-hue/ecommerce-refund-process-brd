# Agile Product Backlog & User Stories

## US-01: Self-Service Return Eligibility Check
**As a** customer,  
**I want** to select delivered items in my order history and see immediately if they qualify for return,  
**So that** I don't have to contact customer support to start a refund.

### Acceptance Criteria (Gherkin)
* **Given** an order was delivered ≤ 30 days ago and the item is not tagged `Final Sale`,  
  **When** the customer clicks "Request Return",  
  **Then** the system approves the request and proceeds to label generation.
* **Given** an order was delivered > 30 days ago,  
  **When** the customer views the order details,  
  **Then** the "Request Return" button is disabled with the message *"Return window closed on [Date]"*.

---

## US-02: Automated QR Return Label Generation
**As a** customer with an approved return,  
**I want** to receive a scannable QR code immediately,  
**So that** I can drop off my package without printing a paper label and the warehouse can identify it instantly.

### Acceptance Criteria
* **Given** a return request passes eligibility rules (BR-01, BR-02),  
  **When** the customer confirms their return reason,  
  **Then** the system generates a unique RMA ID and QR label within 5 seconds and emails a copy to the user.

---

## US-03: Warehouse Scan-to-Refund Trigger
**As a** warehouse associate,  
**I want** scanning an approved return's QR code to automatically trigger the customer's refund,  
**So that** Finance doesn't have to upload manual CSV batches at the end of the day.

### Acceptance Criteria
* **Given** a returned package is scanned at the inspection station,  
  **When** the associate selects `QA Passed`,  
  **Then** the system sends an idempotent refund API request to the payment gateway for the exact calculated amount (BR-04) and updates the order status to `Credited`.
* **Given** the payment gateway API times out or returns a `5xx` error,  
  **When** the refund trigger fails,  
  **Then** the system retries up to 3 times with exponential backoff before alerting Finance Reconciliation.
