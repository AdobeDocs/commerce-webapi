---
title: cancelOrderItems mutation
description: Cancel selected eligible order-item quantities for an authenticated customer in Adobe Commerce as a Cloud Service.
---

<Fragment src="/_includes/saas-only.md"/>

# cancelOrderItems mutation

[//]: # (Publication gate: Confirm customer release availability, backend/router schema delivery, release-matched introspection, and implementation/documentation owner review of funding and hooks before publishing. Do not fabricate generated references from the local SDL.)

The `cancelOrderItems` mutation cancels eligible quantities of selected parent items on an authenticated customer's own order. It applies only to Adobe Commerce as a Cloud Service, not Adobe Commerce on-premises or on cloud infrastructure.

The merchant must set **Order cancellation through GraphQL** to **Yes** under **Stores** > Settings > **Configuration** > **Sales** > **Sales** > **Order cancellation** in the Admin (`sales/cancellation/enabled`) for the **order's store**. Guests, email-based ownership and another customer's orders are not supported. Use the encoded `CustomerOrder.id` and parent `OrderItemInterface.id` returned by GraphQL, not an order increment number or REST numeric entity IDs.

This mutation is separate from the existing whole-order [`cancelOrder`](cancel-order.md) cancellation/refund workflow. It does not orchestrate refunds, create credit memos, adjust partial payment authorizations, or add storefront controls or drop-ins. Merchant integrations use the [selected-item REST endpoint](/rest/saas-integrations/order-management/index.md#cancel-selected-order-items), which has different identifiers, null handling, response fields and terminal behavior.

## Syntax

```graphql
mutation CancelSelectedItems($input: CancelOrderItemsInput!) {
  cancelOrderItems(input: $input) {
    order {
      id
      status
    }
    results {
      order_item_id
      outcome
      order_state
      items {
        order_item_id
        quantity_canceled_delta
        quantity_canceled_total
        quantity_available_to_cancel
      }
    }
  }
}
```

The mutation accepts a non-null input and returns a nullable `CancelOrderItemsOutput`. An accepted output contains non-null `order: CustomerOrder!` and `results: [CancelOrderItemResult!]!`. Rejections use GraphQL errors, not per-item success/error results or the whole-order mutation's `errorV2` payload.

## Input fields

| Field | Type | Description |
| --- | --- | --- |
| `order_id` | `ID!` | The encoded `CustomerOrder.id` of the owned order. |
| `items` | `[CancelOrderItemInput!]!` | A non-empty list of distinct parent selections. Commerce validates the complete batch before changing the order. |
| `items[].order_item_id` | `ID!` | The encoded parent `OrderItemInterface.id`. Direct child selection is not supported. |
| `items[].quantity_to_cancel` | `Float` | An optional additional positive delta in parent units, not a cumulative target. Omission or explicit `null` cancels the eligible native remainder of each selected row. |
| `items[].reason` | `String` | An optional configured cancellation description for this parent. Omission or `null` records no reason. |

Explicit quantities support up to four decimal places, from `0.0001` through `99999999.9999`, within the eligible remainder and stored row constraints. Use GraphQL numbers, not REST numeric strings. Each fractional parent or component share requires decimal capability on that stored order row. Whole-unit rows must receive whole units; today's catalog settings do not replace the original order constraints.

### Optional reasons

Query the store's [cancellation configuration](../../store/queries/store-config.md#query-a-stores-order-cancellation-configuration) for configured descriptions. A supplied reason must match a description configured for the order's store after trimming. Empty, unknown, control-character or over-255-byte values are rejected. Reasons are optional even when the merchant has configured descriptions.

Commerce records an accepted reason in private order history against the selected parent and the actual affected row IDs and newly canceled quantities. Uneven components are not attributed to an invented common parent-equivalent quantity. No-op selections and failures before persistence add no reason entry. A terminal after-hook failure can leave committed cancellation and reason history intact.

## Check cancellation availability

Read [`OrderItemInterface.cancellation`](../interfaces/order-item.md#cancellation-availability) before constructing a selection:

```graphql
query CancellationAvailability {
  customer {
    orders {
      items {
        id
        items {
          id
          cancellation {
            is_available
            quantity_maximum
            quantity_increment
            unavailable_reason
          }
        }
      }
    }
  }
}
```

`quantity_maximum` is the greatest valid **explicit parent delta**, not necessarily the native remainder. An uneven composite can be available only for omission or null:

```json
{
  "is_available": true,
  "quantity_maximum": 0,
  "quantity_increment": null,
  "unavailable_reason": null
}
```

Omit `quantity_to_cancel` or set it to `null` for that selection. Do not send zero. Availability is read-only, can change before mutation, and does not guarantee that a combined batch will succeed.

## Example: cancel a single quantity

The following examples use illustrative order/item IDs and quantities. Use IDs returned from your own order query.

For the mutation in [Syntax](#syntax), these variables request one additional unit of parent item `NDU2` on order `NDI=`:

```json
{
  "input": {
    "order_id": "NDI=",
    "items": [
      {
        "order_item_id": "NDU2",
        "quantity_to_cancel": 1
      }
    ]
  }
}
```

Assume the item has 3 eligible units and no previous cancellation, and other fulfillment obligations keep the order processing.

**Response:**

```json
{
  "data": {
    "cancelOrderItems": {
      "order": {
        "id": "NDI=",
        "status": "Processing"
      },
      "results": [
        {
          "order_item_id": "NDU2",
          "outcome": "CANCELED",
          "order_state": "processing",
          "items": [
            {
              "order_item_id": "NDU2",
              "quantity_canceled_delta": 1,
              "quantity_canceled_total": 1,
              "quantity_available_to_cancel": 2
            }
          ]
        }
      ]
    }
  }
}
```

### Batch and mixed quantities

As an alternative to the single-item example, send multiple entries in `items`. These variables omit the quantity for one parent and supply a delta for another:

```json
{
  "input": {
    "order_id": "NDI=",
    "items": [
      {
        "order_item_id": "MTIz"
      },
      {
        "order_item_id": "NDU2",
        "quantity_to_cancel": 1
      }
    ]
  }
}
```

If `MTIz` has 2 eligible units, omission cancels both. If `NDU2` has 3 eligible units, the explicit delta cancels 1 and leaves 2. The response has one result per selected parent, in selection order, with the same final native `order_state`. A composite result includes its dependent rows.

To explicitly select the full eligible remainder and supply a reason, an entry can instead be:

```json
{
  "order_item_id": "MTIz",
  "quantity_to_cancel": null,
  "reason": "The item(s) are no longer needed"
}
```

Use this reason only if it is configured for the order's store. This is a selection entry, not a complete mutation input. Unlike GraphQL, the REST `qty` field rejects explicit null.

## Result fields

| Field | Type | Description |
| --- | --- | --- |
| `order` | `CustomerOrder!` | The current customer order after the operation. The configurable `status` label is not the native state returned in results. |
| `results` | `[CancelOrderItemResult!]!` | One accepted outcome per selected parent. There are no partial-success batch errors. |
| `results[].order_item_id` | `ID!` | The encoded selected-parent ID. |
| `results[].outcome` | `OrderItemCancellationOutcome!` | `CANCELED` for newly canceled quantities, or `ALREADY_CANCELED` for an exhausted, previously canceled omission/null selection. |
| `results[].order_state` | `String!` | The final native order state, such as `processing`, `complete` or `canceled`. |
| `results[].items` | `[CanceledOrderItemQuantity!]!` | Actual parent and dependent row counter changes. Native dummy counters remain zero. |
| `results[].items[].order_item_id` | `ID!` | The encoded affected-row ID. |
| `results[].items[].quantity_canceled_delta` | `Float!` | The quantity newly canceled by this invocation. |
| `results[].items[].quantity_canceled_total` | `Float!` | The cumulative canceled quantity, including earlier cancellations. |
| `results[].items[].quantity_available_to_cancel` | `Float!` | The row's native eligible remainder. Parent selection must still satisfy eligibility and component constraints. |

REST instead returns an array with lowercase outcomes and `newly_canceled_qty`, `total_canceled_qty` and `remaining_cancellable_qty`. Do not reuse those names or numeric IDs in this mutation.

## Fulfillment and composite products

Eligible quantities must be both uninvoiced **and** unshipped. Partially fulfilled lines can retain eligible quantities; there is no order-wide shipment ban. For example, with 5 units ordered, 2 invoiced and none shipped or previously canceled, omission cancels 3; an explicit delta of 1 instead leaves 2 eligible units. Subsequent invoices exclude canceled allocations. Invoiced but unshipped survivors can still ship, and shipped but uninvoiced survivors can still be invoiced.

Select configurable and bundle **parents**, not dependent children. Supported bundles are fixed-price/shipped-together and dynamic-price/shipped-separately. Fixed-price/shipped-separately and dynamic-price/shipped-together split billing and shipping ownership and are rejected atomically.

Explicit parent deltas use original order-row component ratios, each component's available remainder and its decimal/whole-unit constraints. Native dummy rows keep zero cancellation counters; stock release follows the concrete inventory owners, not an assumed parent counter.

Omission and null use native remainders even when no common proportional parent remainder exists. For a whole-unit parent ordered as 3 units with a 6-unit component, the ratio is 1:2. If 3 component units are invoiced, an explicit parent delta of 1 cancels 2 component units. Omission instead cancels all 3 eligible component units. After the explicit delta, the remaining component unit can be canceled only by omission or null; availability can be `true` with maximum `0` and increment `null`.

See the shared guide's [composite rules](/rest/saas-integrations/order-management/index.md#configurable-and-bundle-products) and [independent salable-stock reconciliation examples](/rest/saas-integrations/order-management/index.md#inventory-reconciliation). Cancellation releases only eligible owner/component quantities, never already fulfilled or previously canceled units again. Rejections and no-ops leave stock unchanged. Salable-stock checks are not raw reservation-row inspection or evidence of external delivery; decimal-order behavior was not exercised in those checks.

## Terminal cancellation and hooks

Nonterminal selections use the selective cancellation engine. A genuinely terminal selection uses the native order-management cancellation lifecycle, including its payment handling and configured before/after cancellation hooks. Partial selections and no-ops do not invoke whole-order service hooks. This is not the REST endpoint's selected-only terminal policy.

Before hooks run before the native transaction and row lock. Commerce rechecks ownership, configuration and selection against fresh locked state before mutation. If concurrency changes whether the selection is terminal, the request is rejected rather than silently canceling a different selection or falling back to another workflow. Reread before deciding on a new action.

A before-hook failure prevents native cancellation. Failures during native validation or persistence roll back local order, history and reservation writes, not external effects already performed by an integration.

After hooks run **after commit**. An after-hook exception or failure can return a GraphQL error even though the cancellation and reason history have committed. A response reload can also fail after commit. Do not interpret every error as proof that no cancellation occurred.

A genuine full cancellation before fulfillment can produce `canceled`. Canceling the last eligible remainder is not necessarily terminal: surviving invoice or shipment obligations keep the order active. `complete` is possible only when the native lifecycle permits, not simply because eligibility has reached zero.

## Validation and retries

The complete parent selection is validated against fresh state under the mutation's order lock. Invalid input does not produce partial batch success.

| Failure | Handling |
| --- | --- |
| Unauthenticated customer or non-owner | Authorization error. Guests and email ownership are not supported. |
| Cancellation disabled for the order's store | Rejected by the store-scoped cancellation policy. |
| Empty selections; malformed, duplicate, unknown, foreign-order or child IDs | Input error; refresh and select distinct parent IDs from the owned order. |
| Nonpositive, overprecision, over-limit, excessive or unrepresentable deltas; fractional shares on whole-unit rows | Input error; use current eligibility and original row/component constraints. |
| Empty, unknown, control-character or oversized reason | Input error; omit the reason or use a configured description. |
| Unsupported split-role bundle or native noncancelable order | Input error; do not retry an unchanged selection blindly. |
| Exhausted explicit delta | Input error, even if an earlier cancellation exhausted the row. |
| Exhausted omission/null with recorded cancellation | `ALREADY_CANCELED` with current counters; no new cancellation for that selection. |
| Infrastructure or mandatory-hook failure | Error, not a success-shaped result. Terminal after-hook failures can follow commit; reread and reconcile. |

If every selection is a no-op, Commerce adds no cancellation save, history, reason or reservation writes and invokes no whole-order hooks. A remainder exhausted solely by fulfillment, without recorded cancellation, is not a successful no-op.

Each accepted explicit delta is a **new action**. Repeating the same request can cancel another delta. Neither this mutation nor the REST endpoint provides an action key, idempotency-header contract, replay ledger or exactly-once guarantee.

Omitted/null quantities are evaluated against current state, not replayed. After a lost response, network error or hook failure, query the order's canceled quantities and availability, reconcile the intended remaining action, and only then decide whether to submit another request.

For example, after all 3 units of a simple item have been canceled, a new omission/null selection can return the following result. Other fulfillment obligations keep this illustrative order processing:

```json
{
  "order_item_id": "NDU2",
  "outcome": "ALREADY_CANCELED",
  "order_state": "processing",
  "items": [
    {
      "order_item_id": "NDU2",
      "quantity_canceled_delta": 0,
      "quantity_canceled_total": 3,
      "quantity_available_to_cancel": 0
    }
  ]
}
```

This is one entry in `results`, not a replay of the original response. Sending an explicit delta of `1` for the same exhausted item instead fails validation.

## Accounting, funding and events

Selective cancellation uses original order/base-currency allocations and native rounding, without repricing, tax re-quoting, promotion/free-shipping reevaluation or shipping-rate recalculation. It does not change posted invoices. See [order totals](/rest/saas-integrations/order-management/index.md#order-totals) for the shared selective allocation, rounding and physical-shipping rules, not a promise of REST/GraphQL payment parity.

Nonterminal selections use the shared selective funding behavior: unused applied store credit is restored only when the cancellation leaves no invoiceable remainder. Shipped but uninvoiced survivors can retain it, and there is no new later invoice-triggered settlement. Do not assume gift-card or reward balances are restored. Genuine terminal GraphQL selections instead run native payment cancellation; actual funding restoration and external authorization release depend on the installed native handlers and provider integration. Neither branch promises a refund, credit memo or partial authorization adjustment.

[//]: # (Publication gate: Implementation owners must verify nonterminal and native-terminal store-credit, gift-card, reward and provider behavior independently against the final deployed implementation. QA checkmo/salable-stock evidence does not establish those funding paths.)

Normal order-save signals occur when an order changes. External consumers must configure the relevant event subscriptions/webhooks; this mutation introduces no partial-cancellation event or webhook contract. Distinguish those save signals from the configured native-terminal hooks. Local database rollback cannot undo external payment effects or delivered hooks/webhooks. External delivery, timing, rollback and cross-system exactly-once execution are not guaranteed.
