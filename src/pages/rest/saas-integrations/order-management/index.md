---
title: Order Management REST Endpoints
description: Learn how to manage order chains, edit orders, and cancel selected order items with the order management REST APIs in Adobe Commerce as a Cloud Service.
keywords:
  - REST
  - Integration
---

<Fragment src="/_includes/saas-only.md"/>

# Order management API

Adobe Commerce as a Cloud Service provides REST APIs for advanced order operations that go beyond the standard order endpoints. Use these APIs to manage the full chain of orders produced by order edits, to edit an existing order programmatically, and to cancel selected items in an order.

Order chains and order edits work together: editing an order produces a chain of linked orders, and the order chain endpoints let you continue to act on that order by its original ID.

## Manage the full order chain

When you edit an order, Commerce cancels the original order and creates a new child order that is linked to its predecessor by the original order's increment ID. Across multiple edits, these orders form an order chain. The order chain endpoints let integrations act on an order using its ID and automatically resolve the operation across the full chain of edited orders, so you do not have to track the latest child order yourself.

<InlineAlert variant="warning" slots="text" />

This feature is experimental and is disabled by default. This feature is subject to change based on future development. To request access, contact your Adobe Commerce Customer Success Manager or create a support ticket.

The `orderChain` endpoints extend the standard order management endpoints, so each request and response body matches its standard `/V1/order/{id}/...` counterpart.

| Method | Endpoint | Description | Role resource |
| --- | --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | Create an invoice for the order, resolving the items to invoice across the order chain. | `Magento_Sales::invoice` |
| `POST` | `/V1/orderChain/{id}/cancel` | Cancel the current order in the chain. | `Magento_Sales::cancel` |
| `POST` | `/V1/orderChain/{id}/hold` | Place the order on hold. | `Magento_Sales::hold` |
| `POST` | `/V1/orderChain/{id}/unhold` | Remove the hold from the order. | `Magento_Sales::unhold` |
| `POST` | `/V1/orderChain/{id}/emails` | Send an order email notification. | `Magento_Sales::emails` |
| `POST` | `/V1/orderChain/{id}/comments` | Add a comment to the order. | `Magento_Sales::comment` |
| `GET` | `/V1/orderChain/{id}/comments` | Retrieve the order comments. | `Magento_Sales::actions_view` |
| `GET` | `/V1/orderChain/{id}/statuses` | Retrieve the current order status. | `Magento_Sales::actions_view` |

### Order chain examples

The following examples call each `orderChain` endpoint using order ID `42`. When the specified order is part of a chain, Commerce automatically resolves the request to the latest order in that chain.

#### Example: create an invoice

Request:

```http
POST /rest/V1/orderChain/42/invoice
```

Request body:

```json
{
  "items": [
    {
      "order_item_id": 3,
      "qty": 1
    }
  ],
  "notify": true,
  "comment": {
    "comment": "Invoice created after payment confirmation.",
    "is_visible_on_front": 1
  }
}
```

The response returns the ID of the new invoice:

```json
31
```

#### Example: cancel an order

Request:

```http
POST /rest/V1/orderChain/42/cancel
```

The response confirms the cancellation:

```json
true
```

#### Example: place an order on hold

Request:

```http
POST /rest/V1/orderChain/42/hold
```

The response confirms the hold:

```json
true
```

#### Example: release an order from hold

Request:

```http
POST /rest/V1/orderChain/42/unhold
```

The response confirms the order was released from hold:

```json
true
```

#### Example: send an order email

Request:

```http
POST /rest/V1/orderChain/42/emails
```

The response confirms the notification was sent:

```json
true
```

#### Example: add a comment to an order

Request:

```http
POST /rest/V1/orderChain/42/comments
```

Request body:

```json
{
  "statusHistory": {
    "comment": "Contacted the customer to confirm the delivery window.",
    "is_customer_notified": 1,
    "is_visible_on_front": 1,
    "parent_id": 42,
    "status": "processing"
  }
}
```

The response confirms the comment was added:

```json
true
```

#### Example: retrieve order comments

Request:

```http
GET /rest/V1/orderChain/42/comments
```

The response returns the comments for every order in the chain:

```json
{
  "items": [
    {
      "comment": "Contacted the customer to confirm the delivery window.",
      "created_at": "2026-07-20 14:32:10",
      "entity_id": 12,
      "entity_name": "order",
      "is_customer_notified": 1,
      "is_visible_on_front": 1,
      "parent_id": 42,
      "status": "processing"
    }
  ],
  "search_criteria": {},
  "total_count": 1
}
```

#### Example: retrieve the order status

Request:

```http
GET /rest/V1/orderChain/42/statuses
```

The response returns the status of the latest order in the chain:

```json
"processing"
```

### Filter order documents by original order ID

The following `GET` endpoints support an `order_original_id` search filter:

*  `GET /V1/invoices`
*  `GET /V1/shipments`
*  `GET /V1/creditmemo`
*  `GET /V1/returns`

Filtering by `order_original_id` returns documents for the entire order chain, not just a single order. The following example returns every invoice in the chain for the original order ID `100000042`:

```http
GET /V1/invoices?searchCriteria[filterGroups][0][filters][0][field]=order_original_id&searchCriteria[filterGroups][0][filters][0][value]=100000042
```

## Edit orders

The following REST endpoints replicate the Commerce Admin **Edit Order** feature, allowing integrations to edit an existing order programmatically. Editing an order copies it into a new cart, then submits the modified cart as a new order that replaces the original.

<InlineAlert variant="warning" slots="text" />

This feature is experimental and is disabled by default. This feature is subject to change based on future development. To request access, contact your Adobe Commerce Customer Success Manager or create a support ticket.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | Copy the order into a new editable cart and return the cart ID. |
| `POST` | `/V1/orders/{orderId}/edit/submit` | Submit the modified cart as a new order and cancel the original order. |

Both endpoints require the `Magento_Sales::actions_edit` role resource.

### Edit an order

To edit an existing order:

1. Call `POST /V1/orders/{orderId}/edit/start`.

   Commerce copies the order's items, addresses, shipping method, coupon code, and payment method into a new cart and returns the cart ID.

1. Modify the cart using the standard cart REST endpoints, such as adding or removing items, updating addresses, or changing the payment method.

1. Call `POST /V1/orders/{orderId}/edit/submit` with the cart ID in the `quoteId` field.

The new order inherits the original order's payment method unless you override it through the cart. Commerce creates the new order as a linked replacement for the canceled original and assigns it an increment ID of the form `{original}-1`, `{original}-2`, and so on.

#### Example: start an edit

Request:

```http
POST /rest/V1/orders/42/edit/start
```

The response returns the cart ID to modify and submit:

```json
17
```

#### Example: submit an edit

Request:

```http
POST /rest/V1/orders/42/edit/submit
```

Request body:

```json
{
  "quoteId": 17
}
```

The response returns the ID of the new order:

```json
55
```

## Cancel selected order items

[//]: # (Publication gate: Confirm ACCS release availability and implementation/documentation owner approval, including funding and event claims, before publishing this update.)

The `POST /V1/orders/{orderId}/cancel-items` endpoint cancels selected order items without affecting the rest of the order. The items that you do not select continue through fulfillment. To cancel an entire order, use the `POST /V1/orders/{id}/cancel` endpoint.

This endpoint applies only to Adobe Commerce as a Cloud Service, not Adobe Commerce on-premises or on cloud infrastructure. It uses merchant/Admin authentication and requires the `Magento_Sales::cancel` role resource. Use the numeric order entity ID, not the order increment number, and numeric parent order-item IDs.

For authenticated customers, use the separate GraphQL [`cancelOrderItems` mutation](/graphql/schema/orders/mutations/cancel-order-items.md). That mutation uses encoded IDs, different field names and null handling, and a different terminal cancellation lifecycle. Neither API adds Admin or storefront controls.

Only quantities that are both uninvoiced **and** unshipped can be canceled. Existing invoices and shipments are not changed; there is no order-wide shipment ban. For example, if an item has 5 units ordered, 2 invoiced, and none shipped or previously canceled, omitting `qty` cancels 3 units. An explicit `qty` of `1` instead leaves 2 eligible units. Invoiced but unshipped units can still be shipped, and shipped but uninvoiced units can still be invoiced.

Cancelling selected items differs from cancelling the whole order in the following ways:

*  **Payments** - Commerce does not void or refund payments, or create credit memos.
*  **Webhooks and events** - This REST endpoint does not invoke whole-order cancellation service hooks, including `order_management.cancel` webhooks. Standard order-save signals still occur when the order changes. To consume them externally, configure the applicable event subscriptions or webhooks for your integration; calling this endpoint does not subscribe a consumer. There is no new partial-cancellation event or webhook contract, or guarantee of external delivery, timing, rollback, or exactly-once execution.
*  **Pricing** - Commerce removes the cost and tax for the canceled item but does not reprice items, recalculate tax, re-evaluate promotions or free shipping, or recalculate shipping rates. Canceled amounts use the original price, tax, and discount allocations of each item.
   *  If you need to recalculate totals for the remaining items, for example when an order no longer qualifies for a promotion or free shipping, [edit the order](#edit-orders) instead.
*  **Order state** - Canceling all quantities before fulfillment can result in `canceled`. Canceling the last eligible remainder is not necessarily terminal cancellation. Outstanding invoice or shipment obligations keep the order active, for example in `processing`; `complete` is possible only when the native lifecycle permits. `order_state` is not a configurable status label.

Commerce adds a comment to the order history that lists the canceled items.

### Request body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | array | Yes | The items to cancel. Must contain at least one item. |
| `items[].order_item_id` | integer | Yes | The ID of the order item to cancel. For configurable and bundle products, use the ID of the parent item. |
| `items[].qty` | number | No | An additional positive cancellation delta, not a cumulative target. Use at most four decimal places and do not exceed any required row's eligible remainder. Omit this field to cancel the full eligible native remainder. Explicit `null` is invalid. |

You can combine items with and without `qty` in the same request.

For a single-item request, send one entry:

```json
{
  "items": [
    {
      "order_item_id": 456,
      "qty": 1
    }
  ]
}
```

### Example: cancel selected order items

The following illustrative batch cancels the 2 eligible units of order item `123` and 1 of the 3 eligible units of order item `456` in order `42`. Neither item has a previous cancellation. Other fulfillment obligations keep the order in `processing`.

Public ACCS request URL:

```http
POST https://<region>.api.commerce.adobe.com/<tenant-id>/V1/orders/42/cancel-items
```

The public URL does not include `/rest` or a store-view code. Set store scope with the `Store` HTTP header. A backend or local-instance path such as `/rest/V1/orders/42/cancel-items` is not the public ACCS URL. See [REST overview](/rest/index.md) for authentication and URL conventions.

Request body:

```json
{
  "items": [
    {
      "order_item_id": 123
    },
    {
      "order_item_id": 456,
      "qty": 1
    }
  ]
}
```

The response returns one result for each selected item:

```json
[
  {
    "order_item_id": 123,
    "outcome": "canceled",
    "order_state": "processing",
    "items": [
      {
        "order_item_id": 123,
        "newly_canceled_qty": 2,
        "total_canceled_qty": 2,
        "remaining_cancellable_qty": 0
      }
    ]
  },
  {
    "order_item_id": 456,
    "outcome": "canceled",
    "order_state": "processing",
    "items": [
      {
        "order_item_id": 456,
        "newly_canceled_qty": 1,
        "total_canceled_qty": 1,
        "remaining_cancellable_qty": 2
      }
    ]
  }
]
```

### Response fields

| Field | Type | Description |
| --- | --- | --- |
| `order_item_id` | integer | The ID of the selected order item. |
| `outcome` | string | `canceled` if the request canceled a quantity of the item, or `already_canceled` if the item had no remaining quantity to cancel and was canceled previously. |
| `order_state` | string | The order state after the request, such as `processing`, `complete`, or `canceled`. This value is the order state, not the order status. |
| `items` | array | The results for the selected item and its child items, such as the simple product of a configurable product. |
| `items[].order_item_id` | integer | The ID of the order item. |
| `items[].newly_canceled_qty` | number | The quantity canceled by this request. |
| `items[].total_canceled_qty` | number | The total quantity canceled for the item, including previous cancellations. |
| `items[].remaining_cancellable_qty` | number | The quantity that can still be canceled. |

### Validation

Commerce validates every selected item against fresh order state under the order lock before it cancels anything. If any item is invalid, Commerce rejects the entire batch and does not change the order.

Use a non-empty list of distinct parent IDs belonging to the order. Malformed, duplicate, unknown, wrong-order or dependent-child IDs are rejected, as are unsupported bundle roles. An exhausted item without a previous cancellation cannot be canceled; an exhausted explicit delta is an error even if the item was previously canceled.

The REST validator accepts positive quantities from `0.0001` through `99999999.9999`, with at most four decimal places. It also accepts numeric strings in plain decimal notation, such as `"1.25"`; examples use JSON numbers. It rejects explicit `null`, booleans, arrays, nonfinite values, out-of-range quantities, excessive precision and exponent-form strings such as `"1e2"`. IDs must be positive integers or valid integer strings, not floats or booleans.

Each stored order row must support the requested quantity. A fractional parent or component share requires decimal capability on that row; whole-unit rows must receive whole units. Changing current catalog settings does not change the original order's quantity constraints.

### Retry a request

Retries behave differently depending on whether the request includes `qty`:

*  **Without `qty`** - Commerce evaluates the current eligible remainder again; it does not replay the original response. If an item has no remaining quantity and was canceled previously, the response returns `already_canceled` with the current quantities and does not change that item. If every selection is a no-op, Commerce does not save the order, add cancellation history or write inventory reservations.
*  **With `qty`** - Each request is a new cancellation. Sending the same request again cancels the quantity again if enough quantity remains. After a timeout or other uncertain result, retrieve the order with `GET /V1/orders/{id}` and check the canceled quantities before you retry.

Neither API provides an action key, replay ledger, `Idempotency-Key` contract or exactly-once guarantee. After any uncertain outcome, reread and reconcile before deciding on another action. Later invoicing, shipment or cancellation can change the result of an omitted-quantity retry. All results in one accepted batch share the same final native order-state snapshot; that snapshot does not prevent subsequent changes.

### Configurable and bundle products

Select the parent item of a configurable or bundle product. Commerce cancels the related child items with the parent. Requests that select a child item directly are rejected.

Supported bundle roles are fixed-price bundles shipped together and dynamic-price bundles shipped separately. Native dummy rows retain zero cancellation counters; affected quantities and inventory release belong to the concrete billing and shipping rows. Do not expect every parent and child counter to increase by the selected parent quantity.

When you specify `qty` for a parent item, the value is the number of parent units to cancel. Commerce calculates the child quantities from the ratios in the original order. The request is rejected if a child item does not have enough remaining quantity, or if a child item requires whole units and the calculated quantity is a fraction.

The endpoint does not support bundle products that track invoicing and shipping on different items, such as fixed-price bundles that ship items separately, or dynamic-price bundles that ship items together. Use the `POST /V1/orders/{id}/cancel` endpoint to cancel these orders.

Omitting `qty` cancels each selected tree's native eligible remainders, even when uneven fulfillment leaves no common proportional parent remainder. For example, a whole-unit parent ordered as 3 units with a 6-unit component has a ratio of 1:2. If 3 component units are invoiced, an explicit parent delta of 1 cancels 2 component units; omission instead cancels all 3 eligible component units. After the explicit delta, omission can cancel the last component unit even though another whole parent delta cannot be formed. Split-role exclusions still apply.

### Inventory reconciliation

Cancellation releases only eligible inventory using native owner/component quantities. It does not release previously canceled, invoiced or shipped quantities again. For a configurable product, reconcile stock against its selected simple SKU. For bundles, use the original component ratios and actual component remainders, not dummy parent counters.

The following independent salable-stock observations came from a sequence of customer GraphQL cancellation deltas and final omitted-remainder requests using the shared selective engine. They illustrate stock reconciliation, not verification of REST payment or funding paths:

| Stock-bearing item | Salable quantity before | Salable quantity after | Eligible units released |
| --- | --- | --- | --- |
| Configurable product's simple SKU | 996 | 999 | 3 |
| Bundle vest component | 91 | 94 | 3 |
| Bundle patch component | 74 | 79 | 5 |

An invoiced sixth patch was not released. Rejected batches and exhausted omission no-ops left salable stock unchanged. These observations compare salable quantities; they are not inspection of raw reservation rows or proof of external event delivery. Decimal-order behavior was not exercised in these checks.

### Payment authorizations

Commerce rejects a request that would cancel the entire order while the order has an open payment authorization that can be voided. Use the `POST /V1/orders/{id}/cancel` endpoint to cancel the whole order instead. Requests that leave part of the order active are not affected.

The safeguard inspects the recorded authorization using native payment eligibility; it does not contact the payment provider. Unknown external holds are not detected. REST never automatically promotes a selection to whole-order cancellation or promises release of an external payment hold. This differs from GraphQL's [native terminal routing](/graphql/schema/orders/mutations/cancel-order-items.md#terminal-cancellation-and-hooks).

Choose one operation for each cancellation. Do not cancel the last items of an order with `cancel-items` and then call `POST /V1/orders/{id}/cancel`. After the order is canceled, the standard cancellation endpoint can no longer process it.

### Order totals

Canceled amounts are recorded in both the order currency and the base currency:

*  **Amount due** - The order `total_due` and `base_total_due` values account for canceled amounts and recorded payments without hiding unpaid invoiced amounts. The original grand total does not change.
*  **Invoices** - Subsequent invoices exclude canceled amounts.
*  **Shipping** - Commerce cancels only the original uninvoiced shipping allocation when all physical shipping quantities were canceled before shipment. An invoiced but unshipped physical survivor retains shipping. Virtual survivors do not prevent shipping cancellation. Historical shipments retain their charges, including after a return or refund. This does not refund billed shipping, prorate a new rate or re-evaluate free shipping.
*  **Store credit** - When cancellation leaves no quantity to invoice, Commerce restores unused applied store credit after accounting for invoiced credit. Shipped but uninvoiced survivors can still consume credit, so restoration is deferred. There is no new later invoice-triggered settlement; unused credit can remain if a subsequent invoice consumes less than the remaining applied credit.
*  **Gift cards and reward points** - Selected REST cancellation does not restore applied gift-card or reward-point balances. Their native restoration listeners are Admin-only; unused applied funds can remain. Do not assume the same funding outcome for GraphQL native-terminal cancellation.

Currency rounding applies to cumulative original allocations separately in each currency, not to a newly quoted price. For example, with 3 units originally allocated a USD 100 subtotal and USD 10 tax, canceling 1 unit leaves USD 66.67 subtotal and USD 6.67 tax to invoice. The net canceled amount is USD 36.66, not USD 36.67. Earlier invoices are unchanged, and the final remainder uses its available original allocation. A no-op retry does not reconcile or save historical totals.

### Error handling

| Status code | Error message |
| --- | --- |
| `400` | `Cancellation input is invalid. Supply an order ID and a non-empty items list.` |
| `400` | `An item is invalid. Supply a positive integer order_item_id and an optional positive qty.` |
| `400` | `An item ID is invalid. Supply positive numeric order_item_id values.` |
| `400` | `Item IDs are duplicated. Select each order item only once.` |
| `400` | `An item does not belong to this order. Check the selected order_item_id.` |
| `400` | `A child item was selected. Select its parent order item instead.` |
| `400` | `A selected item has no cancellable remainder. Select an uninvoiced and unshipped remainder.` |
| `400` | `Quantity is invalid. Supply a positive quantity with at most four decimals, or omit qty.` |
| `400` | `Quantity exceeds a selected component remainder. Refresh the order and select a smaller qty.` |
| `400` | `A selected component requires whole units. Select a qty whose original parent and component shares are whole numbers.` |
| `400` | `A component quantity is not representable. Select a quantity matching the original order ratios.` |
| `400` | `Split-role bundles are not supported. Use the existing whole-order cancellation workflow.` |
| `400` | `The order cannot be canceled in its current state. Check its order status.` |
| `400` | `This selection would cancel the order while its payment authorization remains open. Use the whole-order cancellation workflow instead.` |
| `401` | `The consumer isn't authorized to access Magento_Sales::cancel.` |
| `404` | `The order does not exist. Check the order ID and try again.` |

## Shipping address requirement for new orders

Adobe Commerce as a Cloud Service requires a shipping address for new non-virtual orders that you create through the `POST /V1/orders` and `PUT /V1/orders/create` endpoints. This requirement prevents orders without shipping information from causing order email failures.

Commerce rejects requests when an order is not virtual and does not include a shipping address. This rule applies to digital orders that explicitly set `is_virtual` to `0`. If a new order does not set `is_virtual`, Commerce infers the value from its items. Orders that contain both physical and digital items require a shipping address.

Use one of the following methods to create an order without a shipping address:

*  Set `is_virtual` to `1` when the order contains only digital products.
*  Place the order from a cart using the `PUT /V1/carts/:cartId/order` endpoint.

The requirement does not apply to updates of existing orders.

To resend a failed order email, add the correct shipping address through REST, then retry the email.
