---
title: Deferred Invoice Payment
description: Learn how to create a pending invoice and later capture payment or record an external payment receipt using REST in Adobe Commerce as a Cloud Service.
keywords:
  - REST
  - Integration
---

<Fragment src="/_includes/saas-only.md"/>

# Deferred invoice payment

Deferred invoice payment separates invoicing from payment collection. For example, an integration can issue an invoice for a bank transfer and record the payment after the funds arrive. Use the existing invoice REST endpoints to create an unpaid invoice, inspect it, and later capture payment or record receipt of money collected outside Commerce.

Deferral itself does not require a separate tenant opt-in. The enablement and regional restrictions for [custom capture amounts](#combine-deferral-with-a-custom-capture-amount) apply only when you also supply `custom_capture_amount`.

## Authentication and request URLs

Authenticate using an [IMS bearer token](../../authentication/index.md) with permission to perform the corresponding invoice operations.

The endpoint paths below are relative to your environment's base URL:

```text
https://<server>.api.commerce.adobe.com/<tenant-id>
```

Include these headers with your requests:

```http
Authorization: Bearer <token>
Content-Type: application/json
Store: <store_view_code>
```

Cloud Service URLs do not include `/rest` or a store view code. See the [REST API overview](../../index.md).

## Create an unpaid invoice

Use the order ID in the following endpoint:

```http
POST /V1/order/{orderId}/invoice
```

Set the optional Boolean `arguments.extension_attributes.deferred_payment` to `true`. The following request body defers payment even though `capture` is `true`:

```json
{
  "capture": true,
  "notify": false,
  "arguments": {
    "extension_attributes": {
      "deferred_payment": true
    }
  }
}
```

The response is the numeric invoice ID, not an invoice object. For example:

```json
31
```

For an invoice with a positive outstanding balance, Commerce registers the invoiced quantities and totals but does not record payment or capture funds. The invoice remains `Pending` (`state: 1`, the internal `OPEN` state). Zero-value invoices and invoices whose payment is already covered retain their existing payment behavior.

Setting `deferred_payment` to `true` takes precedence over `capture`. Omitting `deferred_payment` or setting it to `false` preserves ordinary invoice creation. Existing invoice comments and notification options still apply; `notify` is optional.

Out-of-process payment (OOPE) methods support deferred creation whether their method-level `can_capture` capability is absent, `false`, or `true`. The method's capture capability determines the behavior of a later capture request, not whether creation can be deferred.

### Invoice part of an order

Optionally include `items` in the creation request. For example, this body defers payment for two units of order item `154`:

```json
{
  "capture": true,
  "notify": false,
  "items": [
    {
      "order_item_id": 154,
      "qty": 2
    }
  ],
  "arguments": {
    "extension_attributes": {
      "deferred_payment": true
    }
  }
}
```

Replace `154` with an eligible order item ID, not an invoice item ID. Omitting `items` invoices the remaining invoiceable quantities. Creating a partial invoice is different from recording a partial payment: external receipt recording settles the entire invoice.

### Combine deferral with a custom capture amount

You can include `custom_capture_amount` alongside `deferred_payment` in `arguments.extension_attributes`. Contact your support representative to enable custom capture amounts. Due to legal restrictions, custom capture amounts are available only in North America and other regions where payment overcapture is permitted.

The custom amount replaces the invoice grand total and base grand total; it does not change item quantities or the subtotal. Subsequent invoices use the ordinary remaining-item calculation and do not automatically reconcile a difference introduced by a custom total. Supplying a custom capture amount with deferral when the custom capture feature is disabled is rejected.

## Inspect the invoice

Use the numeric invoice ID returned at creation:

```http
GET /V1/invoices/{invoiceId}
```

Inspect the invoice's `state` and totals before settlement. Use the same invoice ID for the subsequent capture request.

## Capture payment or record an external receipt

Call the existing capture endpoint with no request body and no amount:

```http
POST /V1/invoices/{invoiceId}/capture
```

The behavior depends on the order's payment method:

| Payment method | Behavior |
| --- | --- |
| Capture-capable methods, including capture-capable OOPE methods | Commerce uses the existing provider capture flow. |
| Registered OOPE methods with absent or `false` method-level `can_capture` | Commerce records receipt of money already collected outside Commerce. It does not contact a payment provider. |
| Noncapturable built-in offline methods: Check / Money Order (`checkmo`), Bank Transfer (`banktransfer`), Cash on Delivery (`cashondelivery`), and Purchase Order (`purchaseorder`) | Commerce records receipt of money already collected outside Commerce. It does not contact a payment provider. |

### External receipt recording

<InlineAlert variant="warning" slots="text" />

External receipt recording does not collect money. Confirm that you have collected the entire invoice amount outside Commerce before making the request. Partial payment within one invoice is not supported.

A successful external receipt request returns:

```json
true
```

Commerce changes the invoice from `Pending` to `Paid` (`state: 2`) and updates invoice, order, and payment accounting and history. It does not contact a payment provider, create a capture transaction, or increase online-capture totals.

Equivalent existing `Pending` invoices can also qualify for external receipt recording; they do not have to have been created with `deferred_payment`. This behavior does not repair historical totals.

External receipt recording rejects duplicate settlement and ineligible invoices, including paid, canceled, zero-value, and over-balance invoices. This protection does not make the capture endpoint universally idempotent or change the existing behavior of repeated provider capture requests. A failed provider capture never falls back to external receipt recording.

The order must be in the `new` or `processing` state; orders on hold or in payment review cannot record external receipts. Receipt recording also rejects payments flagged as transaction pending or fraud detected, and invoices that already have a transaction ID. Resolve these order or payment conditions before attempting receipt recording; the other invoice and balance eligibility checks still apply.

### Verify settlement

After settlement, retrieve the invoice again with `GET /V1/invoices/{invoiceId}` and confirm that its `state` is `2` (`Paid`). Retrieve the order using the original order ID:

```http
GET /V1/orders/{orderId}
```

Check the order's `total_paid` and `total_due` to confirm that the settled invoice amount is reflected in the paid total and remaining balance. Check `base_total_paid` and `base_total_due` for the corresponding amounts in the base currency. If other amounts remain unpaid, the order can still have a positive balance even though this invoice is `Paid`.

For orders split into multiple invoices, record each external receipt separately after collecting that invoice's full amount. A `Paid` invoice does not imply that the order is `Complete`; for example, an unshipped physical order remains `Processing`.

## Admin workflow boundaries

This REST workflow does not add deferred-payment or receipt-recording Admin controls for offline or noncapturable OOPE methods. For eligible online methods, the Admin already supports **Not Capture** when creating an invoice and **Capture** later.

An eligible unpaid `Pending` invoice can be canceled using the existing **Cancel** action in the Admin. Canceling reverses the invoice's registered quantities and totals so that you can invoice those quantities again; it does not record payment. There is no REST invoice cancellation endpoint. Do not confuse invoice cancellation with canceling an order or voiding a payment, and use the appropriate refund workflow for a `Paid` invoice.

For general invoice concepts and Admin tasks, see [Invoices](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/invoices).
