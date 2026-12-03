# Runbook: Handling Invoice Disputes

## 1. Initial Triage & Customer Communication
**Goal:** De-escalate the situation, acknowledge the frustration, and assure the customer you will investigate.
**Customer Reply Template:** 
> Hi [Name], I completely understand why this charge is concerning, and I'm sorry for the confusion. I'm pulling up your account and invoice history right now to see exactly what happened. I'll break down the charges for you within [X hours] with a clear explanation and next steps.

## 2. Investigation Checklist
When investigating a disputed invoice, check the following:

1.  **Billing History Comparison:** Pull the current invoice and the previous month's invoice. Compare the line items to identify exactly what changed (e.g., proration, new add-ons, usage overage).
2.  **Usage Metrics / Metering:** If the dispute is about usage fees, pull the usage logs. Did the customer have a spike in data/API calls? Is the usage tied to a specific project or account?
3.  **Contract & Plan Details:** Check the customer's subscription. Did they upgrade mid-cycle? (This often causes confusing proration charges). Are they on a fixed plan but being billed for overages?
4.  **Duplicate Charges:** Check the payment processor (e.g., Stripe) to see if they were actually charged twice, or if one is just a temporary authorization hold.

## 3. Resolution Actions
*   **Show the Math:** If the invoice is accurate, explain the charges in plain English. Break down the bill using bullet points and clear math (e.g., "Base Plan: $25 + Usage Overage: $10 = $35").
*   **Authorization Holds:** If it's a duplicate charge, confirm if one is a pending authorization hold. Explain that it will drop off automatically in 3-5 business days.
*   **If a Mistake Occurred:** If the system charged them incorrectly (e.g., applied the wrong plan tier), issue a credit or refund according to company policy, document the root cause, and apologize.
*   **Usage Optimization:** If the bill was caused by a spike in usage, offer resources or documentation on how they can monitor their usage or set up billing alerts to prevent it from happening again.

## 4. Process Improvement
*   If a specific line item (e.g., "Proration Adjustment") frequently confuses customers, propose an update to the invoice PDF template to make the wording clearer.
