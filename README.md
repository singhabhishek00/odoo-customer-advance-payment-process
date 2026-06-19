# Customer Advance Payment & Settlement Management

## Overview

This module extends Odoo Accounting to support customer advance deposits, advance application against invoices, automatic settlement tracking, and advance recovery during invoice lifecycle changes.

The solution was developed to solve common accounting challenges where customers pay deposits before invoices are generated and those deposits must be properly tracked, applied, refunded, and restored when invoices are modified or cancelled.

---

## Business Problem

Standard Odoo accounting does not provide a complete workflow for:

* Recording customer advance deposits.
* Applying advances across multiple invoices.
* Tracking remaining available advance balances.
* Refunding unused advances through credit notes.
* Restoring advances when invoices are cancelled.
* Maintaining proper reconciliation when invoices are reset to draft and reposted.

This can result in inaccurate customer deposit balances and manual accounting adjustments.

---

## Solution

The module introduces a complete Customer Advance Management workflow built around settlement journal entries and automatic reconciliation.

### Advance Collection

When a customer makes a deposit before invoicing:

* Payment is marked as an Advance Payment.
* Funds are posted to the Customer Deposit liability account.
* Available advance balance is tracked on the payment.

Example:

Customer Deposit = $623.38

Available Advance = $623.38

---

## Applying Advance to Invoices

Users can apply one or multiple advance payments to an invoice using the **Apply Advance** wizard.

The system automatically:

* Retrieves available customer advances.
* Allows partial or full application.
* Supports multiple advance payments.
* Creates settlement journal entries.
* Reconciles the settlement with the invoice receivable.

### Settlement Entry

When an advance is applied:

DR Customer Deposit Account

CR Accounts Receivable

This reduces the customer's liability balance and settles the invoice.

### Example

Advance Payment: $623.38

Invoice Amount: $451.40

Result:

Advance Applied = $451.40

Advance Available = $171.98

Invoice Status = Paid

---

## Advance Settlement Tracking

Each settlement entry maintains references to:

### Source Advance Payment

```python
advance_payment_id
```

Links the settlement entry back to the original advance payment.

### Applied Invoice

```python
advance_invoice_id
```

Links the settlement entry to the invoice against which the advance was applied.

This relationship enables automatic reconciliation recovery and settlement management.

---

## Automatic Reconciliation Recovery

### Problem

When an invoice is:

1. Paid using an advance.
2. Reset to Draft.
3. Posted again.

Odoo removes the original reconciliation.

As a result:

* Invoice becomes unpaid.
* Settlement entry still exists.
* Advance remains consumed.
* User must manually reconcile again.

### Solution

The module tracks invoices with advance settlements using:

```python
has_advance_settlement
```

When an invoice is reposted:

* Linked settlement entries are located.
* Receivable lines are identified.
* Reconciliation is automatically restored.

Result:

Invoice Status = Paid

Advance Application = Preserved

No manual intervention required.

---

## Invoice Cancellation Handling

### Problem

If an invoice is cancelled after an advance has been applied:

* Customer advance remains consumed.
* Available advance balance becomes incorrect.

### Solution

Settlement entries are linked directly to invoices.

When an invoice is cancelled:

* Related settlement entries are cancelled.
* Advance application is reversed.
* Available advance balance is restored.

### Example

Before Cancellation

Advance Payment = $623.38

Applied = $451.40

Available = $171.98

After Cancellation

Advance Payment = $623.38

Applied = $0.00

Available = $623.38

---

## Credit Note & Advance Refund Workflow

The module supports customer refund scenarios where unused advances must be returned.

### Business Scenario

Customer Deposit = $623.38

Invoice Applied = $451.40

Remaining Advance = $171.98

Instead of issuing a cash refund, the system can consume the remaining customer deposit balance.

### Settlement Entry

DR Customer Deposit Account

CR Accounts Receivable

The credit note is reconciled against the available advance, reducing the customer deposit liability while keeping accounting balances accurate.

---

## Technical Features

### Models Extended

* account.move
* account.payment
* sale.advance.payment.apply
* sale.advance.payment.apply.line

### Custom Fields

#### account.move

```python
advance_payment_id
advance_invoice_id
has_available_advances
has_advance_settlement
```

#### account.payment

```python
is_advance_payment
advance_amount_applied
advance_amount_available
advance_settlement_status
advance_settlement_move_ids
advance_settled_invoice_ids
```

---

## Accounting Impact

### Advance Received

DR Bank

CR Customer Deposits

### Advance Applied

DR Customer Deposits

CR Accounts Receivable

### Credit Note Refunded From Advance

DR Customer Deposits

CR Accounts Receivable

### Invoice Cancellation

Settlement Reversed

Advance Restored

---

## Business Benefits

* Accurate customer deposit tracking.
* Automatic advance application.
* Multi-payment advance support.
* Automatic reconciliation recovery.
* Proper advance restoration on invoice cancellation.
* Reduced manual accounting adjustments.
* Improved audit trail through settlement references.
* Complete visibility of advance usage across invoices and credit notes.
