# Runbook: Investigating Failed Payments

## 1. Initial Triage & Customer Communication
**Goal:** Acknowledge the customer quickly and set expectations.

**Customer Reply Template:** 
> Hi [Name], I understand you're concerned about your payment failing. I've pulled up your account and am checking the payment logs now to see exactly what happened on our end. Your data is safe, and I will follow up with you within [X hours] with a clear explanation and next steps.

## 2. Investigation Checklist
When investigating a failed payment, check the following systems in order:

1.  **Invoice Status:** Is the invoice currently marked as `Open`, `Failed`, or `Pending`? 
2.  **Payment Processor Dashboard (e.g., Stripe):** 
    *   Did the processor actually reject the charge, or is it stuck in a `Pending` state?
    *   What is the specific decline code? (e.g., `insufficient_funds`, `card_declined`, `authentication_required`).
3.  **Account Payment Method:** Is the card on file expired? Did the customer recently update their billing portal but the system hasn't synced?
4.  **Webhook/System Logs:** Did our billing system receive the failure webhook from the processor? (If the processor shows a failure, but our system still shows "Pending," this is a bug to escalate to Engineering.

## 3. Resolution Actions
*   **Customer Error (e.g., insufficient funds):** Send a polite email explaining the decline reason and link them to the billing portal to update their payment method.
*   **Authentication Required (3D Secure):** Provide the specific link to re-authenticate the payment.
*   **System/Webhook Bug:** If the processor says "Failed" but our system says "Paid," escalate to Billing Engineering immediately with the Invoice ID, Transaction ID, and timestamps.

## 4. Pattern Spotting
*   If multiple customers report the same specific failure code at the same time, flag it to the Engineering team immediately (it might be an outage with our processor).
*   If customers frequently ask "Why did my card fail?", propose adding that explanation directly to the help center article.
