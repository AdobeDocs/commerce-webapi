---
title: OrderItemInterface attributes and implementations
description: Query a customer's order items and, in Adobe Commerce as a Cloud Service, their cancellation availability.
---

# OrderItemInterface attributes and implementations

`OrderItemInterface` provides details about items in a customer's order history. It has the following implementations:

*  `OrderItem`
*  `BundleOrderItem`
*  `DownloadableOrderItem`
*  `GiftCardOrderItem`

## Reference

The `OrderItemInterface` reference provides detailed information about the types and fields defined in this interface.

* [Adobe Commerce as a Cloud Service](/reference/graphql/saas/types-k-p.md#orderiteminterface)

* [On-Premises/Cloud](/reference/graphql/latest/types-k-p.md#orderiteminterface)

## Cancellation availability

In **Adobe Commerce as a Cloud Service only**, `OrderItemInterface.cancellation: OrderItemCancellation!` reports whether an authenticated customer can cancel a parent item using [`cancelOrderItems`](../mutations/cancel-order-items.md). It does not enable cancellation for guests or other customers' orders. The order's store must enable `sales/cancellation/enabled`.

| Field | Type | Description |
| --- | --- | --- |
| `is_available` | `Boolean!` | Whether the parent has an eligible native remainder, including omission-only cancellation. |
| `quantity_maximum` | `Float!` | Greatest valid explicit parent delta, not necessarily the full native remainder. |
| `quantity_increment` | `Float` | Smallest valid explicit parent increment; `null` if no explicit delta is available. |
| `unavailable_reason` | `OrderItemCancellationUnavailableReason` | Stable unavailability code; `null` when available. |

Unavailable reasons are `AUTHENTICATION_REQUIRED`, `CANCELLATION_DISABLED`, `ORDER_NOT_CANCELABLE`, `UNSUPPORTED_ITEM`, `ALREADY_CANCELED`, `NO_CANCELABLE_QUANTITY` and `UNREPRESENTABLE_QUANTITY`. An unavailable item reports maximum `0` and increment `null`. `UNSUPPORTED_ITEM` includes dependent children and unsupported split billing/shipping roles.

**Request:**

```graphql
{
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

The following illustrative response shows an omission-only bundle remainder, an item that permits explicit whole-unit deltas, and a previously canceled item:

```json
{
  "data": {
    "customer": {
      "orders": {
        "items": [
          {
            "id": "NDI=",
            "items": [
              {
                "id": "MTIz",
                "cancellation": {
                  "is_available": true,
                  "quantity_maximum": 0,
                  "quantity_increment": null,
                  "unavailable_reason": null
                }
              },
              {
                "id": "NDU2",
                "cancellation": {
                  "is_available": true,
                  "quantity_maximum": 3,
                  "quantity_increment": 1,
                  "unavailable_reason": null
                }
              },
              {
                "id": "Nzg5",
                "cancellation": {
                  "is_available": false,
                  "quantity_maximum": 0,
                  "quantity_increment": null,
                  "unavailable_reason": "ALREADY_CANCELED"
                }
              }
            ]
          }
        ]
      }
    }
  }
}
```

Item `MTIz` is available only for an omitted or null `quantity_to_cancel`; zero is not a valid explicit delta. Native component remainders can be cancelable even when they cannot form another proportional parent increment.

Availability is read-only and reflects the queried snapshot. It can change before the mutation and does not guarantee that a combined batch will succeed. Both uninvoiced and unshipped quantities are required; partially fulfilled lines can retain a remainder. See [fulfillment and composites](../mutations/cancel-order-items.md#fulfillment-and-composite-products).

## Example usage

The following query returns details about order ID `000000005`. The `BundleOrderItem` and `DownloadableOrderItem` fragments return item-specific information.

**Request:**

```graphql
{
  customer {
    firstname
    lastname
    email
    orders(
      filter: {
        number: {
          eq: "000000005"
        }
      }) {
      items {
        id
        items {
          id
          product_name
          product_sku
          product_type
          quantity_ordered
          quantity_invoiced
          quantity_shipped
          quantity_refunded
          ...on BundleOrderItem {
            bundle_options {
              id
              label
              values {
                id
                product_name
                product_sku
                quantity
                price {
                  value
                  currency
                }
              }
            }
          }
          ...on DownloadableOrderItem {
            downloadable_links {
              uid
              title
            }
          }
        }
      }
    }
  }
}
```

**Response:**

```json
{
  "data": {
    "customer": {
      "firstname": "Roni",
      "lastname": "Costello",
      "email": "roni_cost@example.com",
      "orders": {
        "items": [
          {
            "id": "NQ==",
            "items": [
              {
                "id": "MTU=",
                "product_name": "Yoga Adventure",
                "product_sku": "240-LV06",
                "product_type": "downloadable",
                "quantity_ordered": 1,
                "quantity_invoiced": 1,
                "quantity_shipped": 0,
                "quantity_refunded": 0,
                "downloadable_links": [
                  {
                    "uid": "ZG93bmxvYWRhYmxlLzM=",
                    "title": "Yoga Adventure"
                  }
                ]
              },
              {
                "id": "MTY=",
                "product_name": "Sprite Yoga Companion Kit",
                "product_sku": "24-WG080-24-WG082-blue-24-WG084-24-WG087-24-WG088",
                "product_type": "bundle",
                "quantity_ordered": 1,
                "quantity_invoiced": 1,
                "quantity_shipped": 1,
                "quantity_refunded": 0,
                "bundle_options": [
                  {
                    "id": "Mg==",
                    "label": "Sprite Foam Yoga Brick",
                    "values": [
                      {
                        "id": "MTg=",
                        "product_name": "Sprite Foam Yoga Brick",
                        "product_sku": "24-WG084",
                        "quantity": 1,
                        "price": {
                          "value": 5,
                          "currency": "USD"
                        }
                      }
                    ]
                  },
                  {
                    "id": "NA==",
                    "label": "Sprite Foam Roller",
                    "values": [
                      {
                        "id": "MjA=",
                        "product_name": "Sprite Foam Roller",
                        "product_sku": "24-WG088",
                        "quantity": 1,
                        "price": {
                          "value": 19,
                          "currency": "USD"
                        }
                      }
                    ]
                  },
                  {
                    "id": "MQ==",
                    "label": "Sprite Stasis Ball",
                    "values": [
                      {
                        "id": "MTc=",
                        "product_name": "Sprite Stasis Ball 65 cm",
                        "product_sku": "24-WG082-blue",
                        "quantity": 1,
                        "price": {
                          "value": 27,
                          "currency": "USD"
                        }
                      }
                    ]
                  },
                  {
                    "id": "Mw==",
                    "label": "Sprite Yoga Strap",
                    "values": [
                      {
                        "id": "MTk=",
                        "product_name": "Sprite Yoga Strap 10 foot",
                        "product_sku": "24-WG087",
                        "quantity": 1,
                        "price": {
                          "value": 21,
                          "currency": "USD"
                        }
                      }
                    ]
                  }
                ]
              },
              {
                "id": "MjE=",
                "product_name": "Radiant Tee",
                "product_sku": "WS12-XS-Orange",
                "product_type": "configurable",
                "quantity_ordered": 1,
                "quantity_invoiced": 1,
                "quantity_shipped": 1,
                "quantity_refunded": 1
              }
            ]
          }
        ]
      }
    }
  }
}
```
