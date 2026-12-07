---
title: customer query
description: The customer query returns information about the logged-in customer, store credit history and customer's wishlist.
---

# customer query

The `customer` query returns information about the logged-in customer, store credit history and customer's wishlist.

To retrieve information about a customer, we recommend you use customer tokens in the header of your GraphQL calls. However, you also can use [session authentication](/get-started/authentication/gs-authentication-session.md).

## Syntax

`{customer: {Customer}}`

## Reference

The `customer` reference provides detailed information about the types and fields defined in this query.

* [Adobe Commerce as a Cloud Service](/reference/graphql/saas/index.md#customer)

* [On-Premises/Cloud](/reference/graphql/latest/index.md#customer)

## Example usage

### Retrieve basic information about the logged-in customer

The following call returns information about the logged-in customer. Provide the customer's token in the header section of the query.

**Request:**

```graphql
{
  customer {
    firstname
    lastname
    suffix
    email
    addresses {
      firstname
      lastname
      street
      city
      region {
        region_code
        region
      }
      postcode
      country_code
      telephone
    }
  }
}
```

**Response:**

```json
{
  "data": {
    "customer": {
      "firstname": "John",
      "lastname": "Doe",
      "suffix": null,
      "email": "jdoe@example.com",
      "addresses": [
       {
         "firstname": "John",
         "lastname": "Doe",
         "street": [
           "123 Elm Street"
         ],
         "city": "Anytown",
         "region": {
           "region_code": "MI",
           "region": "Michigan"
         },
         "postcode": "78758",
         "country_code": "US",
         "telephone": "512 555-1212"
        }
      ]
    }
  }
}
```

### Retrieve custom attributes metadata from a customer

<Fragment src="/_includes/graphql/examples/custom-attribute-customer.md"/>

### Retrieve custom attributes metadata from a customer address

The following call returns the customer address custom attributes for the logged-in customer. Provide the customer's token in the header section of the query.

**Request:**

```graphql
{
  customer {
    email
    addresses {
      city
      custom_attributesV2 {
        code
        ... on AttributeValue {
            value
        }
        ... on AttributeSelectedOptions {
          selected_options {
            label
            value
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
      "email": "jdoe@example.com",
      "addresses": [
        {
          "city": "Marseille",
          "custom_attributesV2": [
            {
              "code": "neighbourhood",
              "value": "St Barnabé"
            },
            {
              "code": "services",
              "selected_options": [
                {
                  "label": "hospital",
                  "value": "507"
                },
                {
                  "label": "police",
                  "value": "508"
                }
              ]
            }
          ]
        }
      ]
    }
  }
}
```

### Retrieve custom attributes metadata filtered by `code`

The following call returns the customer and customer address custom attributes for the logged-in customer filtered by `code`. Provide the customer's token in the header section of the query.

**Request:**

```graphql
{
  customer {
    email
    custom_attributes(attributeCodes: ["studies"]) {
      code
      ... on AttributeValue {
        value
      }
      ... on AttributeSelectedOptions {
        selected_options {
          label
          value
        }
      }
    }
    addresses {
      city
      custom_attributesV2(attributeCodes: ["services"]) {
        code
        ... on AttributeValue {
            value
        }
        ... on AttributeSelectedOptions {
          selected_options {
            label
            value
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
      "email": "jdoe@example.com",
      "custom_attributes": [
        {
          "code": "studies",
          "selected_options": [
            {
              "label": "BSc",
              "value": "501"
            },
            {
              "label": "MBA",
              "value": "502"
            }
          ]
        }
      ],
      "addresses": [
        {
          "city": "Marseille",
          "custom_attributesV2": [
            {
              "code": "services",
              "selected_options": [
                {
                  "label": "hospital",
                  "value": "507"
                },
                {
                  "label": "police",
                  "value": "508"
                }
              ]
            }
          ]
        }
      ]
    }
  }
}
```

### Retrieve a summary of the customer's order history

The following example returns a summary of the logged-in customer's previous orders.

**Request:**

```graphql
query {
  customer {
    orders(
      pageSize: 20
    ) {
      items {
        id
        order_date
        total {
          grand_total {
            value
            currency
          }
        }
        status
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
      "orders": {
        "items": [
          {
            "id": "MQ==",
            "order_date": "2020-03-18 17:25:20",
            "total": {
              "grand_total": {
                "value": 36.39,
                "currency": "USD"
              }
            },
            "status": "Complete"
          },
          {
            "id": "Mg==",
            "order_date": "2020-03-18 17:25:20",
            "total": {
              "grand_total": {
                "value": 39.64,
                "currency": "USD"
              }
            },
            "status": "Closed"
          },
          {
            "id": "Mw==",
            "order_date": "2020-03-21 22:41:38",
            "total": {
              "grand_total": {
                "value": 205.68,
                "currency": "USD"
              }
            },
            "status": "Pending"
          },
          {
            "id": "NA==",
            "order_date": "2020-08-03 02:35:35",
            "total": {
              "grand_total": {
                "value": 159.13,
                "currency": "USD"
              }
            },
            "status": "Complete"
          },
          {
            "id": "NQ==",
            "order_date": "2020-09-08 03:57:11",
            "total": {
              "grand_total": {
                "value": 132.57,
                "currency": "USD"
              }
            },
            "status": "Complete"
          }
        ]
      }
    }
  }
}
```

### Retrieve orders based on scope argument

The following query returns all customer orders, across all store view codes. The value of GLOBAL in the scope field overrides the store view code specified in the Store header.

**Request:**

```graphql
{
    customer {
        orders(
            pageSize: 20,
            scope: GLOBAL
        ) {
            items {
                id
                order_number
                order_date
                total {
                    grand_total
                    { value currency }
                }
                status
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
            "orders": {
                "items": [
                    {
                        "id": "ODg=",
                        "order_number": "48000000001",
                        "order_date": "2022-07-27 18:01:38",
                        "total": {
                            "grand_total": {
                                "value": 15,
                                "currency": "USD"
                            }
                        },
                        "status": "Pending"
                    }
                ]
            }
        }
    }
}
```

### Retrieve detailed information about a specific order

The following example returns details about one of the customer's previous orders.

These topics contain examples with fragments and provide even more details:

*  [CreditMemoItemInterface attributes and implementations](../../orders/interfaces/credit-memo-item.md)
*  [InvoiceItemInterface attributes and implementations](../../orders/interfaces/invoice-item.md)
*  [OrderItemInterface attributes and implementations](../../orders/interfaces/order-item.md)
*  [ShipmentItemInterface attributes and implementations](../../orders/interfaces/shipment-item.md)

**Request:**

```graphql
{
  customer {
    orders(filter: {number: {eq: "000000001"}}) {
      total_count
      items {
        id
        number
        order_date
        status
        items {
          product_name
          product_sku
          product_url_key
          product_sale_price {
            value
            currency
          }
          quantity_ordered
          quantity_invoiced
          quantity_shipped
          eligible_for_return
        }
        carrier
        shipments {
          id
          number
          items {
            product_name
            quantity_shipped
          }
        }
        total {
          base_grand_total {
            value
            currency
          }
          grand_total {
            value
            currency
          }
          total_tax {
            value
          }
          subtotal {
            value
            currency
          }
          taxes {
            amount {
              value
              currency
            }
            title
            rate
          }
          total_shipping {
            value
          }
          shipping_handling {
            amount_including_tax {
              value
            }
            amount_excluding_tax {
              value
            }
            total_amount {
              value
            }
            taxes {
              amount {
                value
              }
              title
              rate
            }
          }
          discounts {
            amount {
              value
              currency
            }
            label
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
      "orders": {
        "total_count": 1,
        "items": [
          {
            "id": "MQ==",
            "number": "000000001",
            "order_date": "2020-11-14 22:25:48",
            "status": "Processing",
            "items": [
              {
                "product_name": "Iris Workout Top",
                "product_sku": "WS03-XS-Red",
                "product_url_key": "iris-workout-top",
                "product_sale_price": {
                  "value": 29,
                  "currency": "USD"
                },
                "quantity_ordered": 1,
                "quantity_invoiced": 1,
                "quantity_shipped": 1,
                "eligible_for_return": true
              }
            ],
            "carrier": "Flat Rate",
            "shipments": [
              {
                "id": "MDAwMDAwMDAx",
                "number": "000000001",
                "items": [
                  {
                    "product_name": "Iris Workout Top",
                    "quantity_shipped": 1
                  }
                ]
              }
            ],
            "total": {
              "base_grand_total": {
                "value": 36.39,
                "currency": "USD"
              },
              "grand_total": {
                "value": 36.39,
                "currency": "USD"
              },
              "total_tax": {
                "value": 2.39
              },
              "subtotal": {
                "value": 29,
                "currency": "USD"
              },
              "taxes": [
                {
                  "amount": {
                    "value": 2.39,
                    "currency": "USD"
                  },
                  "title": "US-MI-*-Rate 1",
                  "rate": 8.25
                }
              ],
              "total_shipping": {
                "value": 5
              },
              "shipping_handling": {
                "amount_including_tax": {
                  "value": 5
                },
                "amount_excluding_tax": {
                  "value": 5
                },
                "total_amount": {
                  "value": 5
                },
                "taxes": []
              },
              "discounts": []
            }
          }
        ]
      }
    }
  }
}
```

### Search a customer's order history

<Fragment src="/_includes/saas-only.md"/>

The following example uses the `search` filter to return orders matching a term against the order number or an item's product name or SKU. `search` is combined with other filters, such as `status`, using AND logic. The matched item is included in the response to show why the order matched the search term.

**Request:**

```graphql
{
  customer {
    orders(filter: {search: "shirt", status: {eq: "complete"}}) {
      total_count
      items {
        id
        number
        order_date
        status
        items {
          product_name
          product_sku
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
      "orders": {
        "total_count": 1,
        "items": [
          {
            "id": "MQ==",
            "number": "000000001",
            "order_date": "2020-11-14 22:25:48",
            "status": "Complete",
            "items": [
              {
                "product_name": "Aria Flannel Shirt",
                "product_sku": "MS12-M-Blue"
              }
            ]
          }
        ]
      }
    }
  }
}
```

### List the customer's order-edit chains

<Fragment src="/_includes/saas-only.md"/>

When an order is edited, Commerce creates a new order from it, and the original order and every order edited from it form an order-edit chain. The `order_chains` field lists the order-edit chains of the logged-in customer in a single request. An order that was never edited is a chain with one order.

<InlineAlert variant="info" slots="text" />

To enable this feature, contact your Adobe Commerce Customer Success Manager or create a support ticket.

The `order_chains` field has the following behavior:

* **Scope** - Only chains in the current store view are returned. Use the `Store` header to select the store view.
* **Sort order** - Chains with the most recent activity are listed first.
* **Pagination** - `pageSize` defaults to `20` and accepts values from `1` to `100`. `currentPage` defaults to `1`.

Each chain contains the following fields:

| Field | Description |
| --- | --- |
| `anchor_number` | The order number of the original order. You can use this value in the `original_number` filter of the `orders` field to return every order in the chain. |
| `order_count` | The number of orders in the chain. |
| `order_numbers` | The order numbers in the chain, oldest first. |
| `totals` | Sales totals, such as the grand total, subtotal, tax, and amounts invoiced, refunded, and canceled, aggregated across every order in the chain. Returns `null` if the orders in the chain use more than one currency. |
| `items` | The line items of the chain, consolidated across every order. See the following `items` details. |

The `items` field returns one line for each product and price in the chain. Commerce applies the following rules when it consolidates items:

* **Products** - Configurable and bundle products are returned as the parent product. For a configurable product, the SKU is the SKU of the selected variant.
* **Prices** - If the price of a product changed between the original order and an edit, the product appears on two lines, one for each price.
* **Quantities** - `quantity_ordered` is the quantity that the customer effectively ordered. Units that moved to a newer order when the order was edited are counted once. `quantity_invoiced`, `quantity_shipped`, and `quantity_refunded` are totals across every order in the chain.
* **Removed products** - A product that an edit removed, and that was never invoiced, shipped, or refunded, is not returned.

The following example returns the first two order-edit chains of the logged-in customer, including totals and consolidated items. Order `000000062` was edited once, which created order `000000062-1`.

**Request:**

```graphql
{
  customer {
    order_chains(pageSize: 2, currentPage: 1) {
      total_count
      page_info {
        page_size
        current_page
        total_pages
      }
      items {
        anchor_number
        order_count
        order_numbers
        totals {
          order_count
          grand_total {
            value
            currency
          }
        }
        items {
          product_sku
          product_name
          product_sale_price {
            value
            currency
          }
          quantity_ordered
          quantity_invoiced
          quantity_shipped
          quantity_refunded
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
      "order_chains": {
        "total_count": 3,
        "page_info": {
          "page_size": 2,
          "current_page": 1,
          "total_pages": 2
        },
        "items": [
          {
            "anchor_number": "000000063",
            "order_count": 1,
            "order_numbers": [
              "000000063"
            ],
            "totals": {
              "order_count": 1,
              "grand_total": {
                "value": 64,
                "currency": "USD"
              }
            },
            "items": [
              {
                "product_sku": "ADB121",
                "product_name": "Life at Adobe sticker",
                "product_sale_price": {
                  "value": 1,
                  "currency": "USD"
                },
                "quantity_ordered": 4,
                "quantity_invoiced": 2,
                "quantity_shipped": 0,
                "quantity_refunded": 0
              },
              {
                "product_sku": "ADB123",
                "product_name": "Adobe journal: Mid-size",
                "product_sale_price": {
                  "value": 15,
                  "currency": "USD"
                },
                "quantity_ordered": 2,
                "quantity_invoiced": 1,
                "quantity_shipped": 0,
                "quantity_refunded": 0
              }
            ]
          },
          {
            "anchor_number": "000000062",
            "order_count": 2,
            "order_numbers": [
              "000000062",
              "000000062-1"
            ],
            "totals": {
              "order_count": 2,
              "grand_total": {
                "value": 316.6,
                "currency": "USD"
              }
            },
            "items": [
              {
                "product_sku": "ADB114",
                "product_name": "Adobe sticker",
                "product_sale_price": {
                  "value": 1,
                  "currency": "USD"
                },
                "quantity_ordered": 2,
                "quantity_invoiced": 1,
                "quantity_shipped": 0,
                "quantity_refunded": 0
              },
              {
                "product_sku": "ADB127",
                "product_name": "Adobe pattern hoodie",
                "product_sale_price": {
                  "value": 68,
                  "currency": "USD"
                },
                "quantity_ordered": 4,
                "quantity_invoiced": 1,
                "quantity_shipped": 0,
                "quantity_refunded": 0
              }
            ]
          }
        ]
      }
    }
  }
}
```

The `order_chains` field returns the following errors:

| Error | Description |
| --- | --- |
| `"order_chains" is not enabled.` | The feature is not enabled for your project. |
| `The current customer isn't authorized.` | The request does not include a valid customer token. |
| `pageSize value must be between 1 and 100.` | The `pageSize` value is out of range. |
| `currentPage value must be greater than 0.` | The `currentPage` value is less than `1`. |

### Retrieve the store credit history

The following example returns the store credit history for the logged-in user.

**Request:**

```graphql
query {
  customer {
    firstname
    lastname
    store_credit {
      enabled
      balance_history(pageSize: 10) {
        items {
          action
          actual_balance {
            currency
            value
          }
          balance_change {
            currency
            value
          }
          date_time_changed
        }
        page_info {
          page_size
          current_page
          total_pages
        }
        total_count
      }
      current_balance {
        currency
        value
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
      "firstname": "John",
      "lastname": "Doe",
      "store_credit": {
        "enabled": true,
        "balance_history": {
          "items": [
            {
              "action": "Updated",
              "actual_balance": {
                "currency": "USD",
                "value": 10
              },
              "balance_change": {
                "currency": "USD",
                "value": -100
              },
              "date_time_changed": "2019-07-15 21:47:59"
            },
            {
              "action": "Updated",
              "actual_balance": {
                "currency": "USD",
                "value": 110
              },
              "balance_change": {
                "currency": "USD",
                "value": 10
              },
              "date_time_changed": "2019-07-15 21:47:18"
            },
            {
              "action": "Created",
              "actual_balance": {
                "currency": "USD",
                "value": 100
              },
              "balance_change": {
                "currency": "USD",
                "value": 100
              },
              "date_time_changed": "2019-07-15 16:31:05"
            }
          ],
          "page_info": {
            "page_size": 10,
            "current_page": 1,
            "total_pages": 1
          },
          "total_count": 3
        },
        "current_balance": {
          "currency": "USD",
          "value": 10
        }
      }
    }
  }
}
```

### Retrieve the customer's wish list

The following query returns the customer's wish lists. Adobe Commerce allows customers to have multiple wish lists.

**Request:**

```graphql
{
  customer {
    wishlists {
      id
      name
      items_count
      items_v2 {
        items {
          id
          product {
            uid
            name
            sku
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
      "wishlists": [
        {
          "id": "1",
          "name": "Vacation Wants",
          "items_count": 10,
          "items_v2": {
            "items": [
              {
                "id": "1",
                "product": {
                  "uid": "MTM=",
                  "name": "Overnight Duffle",
                  "sku": "24-WB07"
                }
              },
              {
                "id": "2",
                "product": {
                  "uid": "MTA=",
                  "name": "Savvy Shoulder Tote",
                  "sku": "24-WB05"
                }
              },
              {
                "id": "3",
                "product": {
                  "uid": "MTE=",
                  "name": "Endeavor Daytrip Backpack",
                  "sku": "24-WB06"
                }
              },
              {
                "id": "4",
                "product": {
                  "uid": "MTA5OA==",
                  "name": "Miko Pullover Hoodie",
                  "sku": "WH04"
                }
              },
              {
                "id": "5",
                "product": {
                  "uid": "MTIyNg==",
                  "name": "Stellar Solar Jacket",
                  "sku": "WJ01"
                }
              },
              {
                "id": "6",
                "product": {
                  "uid": "MTcyMg==",
                  "name": "Nora Practice Tank",
                  "sku": "WT03"
                }
              },
              {
                "id": "7",
                "product": {
                  "uid": "MTY5MA==",
                  "name": "Bella Tank",
                  "sku": "WT01"
                }
              },
              {
                "id": "17",
                "product": {
                  "uid": "MTg=",
                  "name": "Pursuit Lumaflex&trade; Tone Band",
                  "sku": "24-UG02"
                }
              },
              {
                "id": "18",
                "product": {
                  "uid": "MQ==",
                  "name": "Joust Duffle Bag",
                  "sku": "24-MB01"
                }
              },
              {
                "id": "20",
                "product": {
                  "uid": "NTI=",
                  "name": "Sprite Yoga Companion Kit",
                  "sku": "24-WG080"
                }
              }
            ]
          }
        },
        {
          "id": "2",
          "name": "Lose the Muffintop",
          "items_count": 5,
          "items_v2": {
            "items": [
              {
                "id": "8",
                "product": {
                  "uid": "NDk=",
                  "name": "Advanced Pilates & Yoga (Strength)",
                  "sku": "240-LV08"
                }
              },
              {
                "id": "10",
                "product": {
                  "uid": "MTQ1MA==",
                  "name": "Layla Tee",
                  "sku": "WS04"
                }
              },
              {
                "id": "11",
                "product": {
                  "uid": "MTU2Mg==",
                  "name": "Radiant Tee",
                  "sku": "WS12"
                }
              },
              {
                "id": "12",
                "product": {
                  "uid": "MTYxMA==",
                  "name": "Electra Bra Top",
                  "sku": "WB01"
                }
              },
              {
                "id": "13",
                "product": {
                  "uid": "MTY0Mg==",
                  "name": "Celeste Sports Bra",
                  "sku": "WB03"
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

### List a company user's purchase orders

The following example returns information about all purchase orders the company user has made since January 1, 2023.

The [Purchase orders](../../b2b/purchase-order/index.md) topic contains additional examples that query purchase order functionality.

**Request:**

```graphql
{
    customer {
        purchase_orders(
            currentPage: 1,
            pageSize: 20,
            filter: {
                created_date: {
                  from: "2023-01-21 00:00:00"
            }
      }
        ) {
            total_count
            page_info {
                current_page
                page_size
                total_pages
            }
            items {
                uid
                number
              order {
                id
              }
              created_at
              updated_at
              created_by {
                firstname
                lastname
              }
              status
              order {
                total {
                  grand_total {
                    value
                    currency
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
      "purchase_orders": {
        "total_count": 2,
        "page_info": {
          "current_page": 1,
          "page_size": 20,
          "total_pages": 1
        },
        "items": [
          {
            "uid": "MTE=",
            "number": "000000011",
            "order": null,
            "created_at": "2023-02-01 18:01:40",
            "updated_at": "2023-02-01 18:01:40",
            "created_by": {
              "firstname": "John",
              "lastname": "Doe"
            },
            "status": "PENDING"
          },
          {
            "uid": "MTA=",
            "number": "000000010",
            "order": null,
            "created_at": "2023-01-31 20:46:16",
            "updated_at": "2023-01-31 21:10:38",
            "created_by": {
              "firstname": "John",
              "lastname": "Doe"
            },
            "status": "REJECTED"
          }
        ]
      }
    }
  }
}
```

### List purchase order approval rules

The following example returns the list of purchase order approval rules.

The [Purchase order approval rules](../../b2b/purchase-order-rule/index.md) topic contains additional examples that query approval rule functionality.

**Request:**

```graphql
{
  customer {
    purchase_order_approval_rules {
      items {
        name
        uid
      }
      page_info {
        page_size
        current_page
        total_pages
      }
      total_count
    }
  }
}
```

**Response:**

```json
{
  "data": {
    "customer": {
      "purchase_order_approval_rules": {
        "items": [
          {
            "name": "Autoapprove order",
            "uid": "OQ=="
          },
          {
            "name": "Over 10 SKUs",
            "uid": "Ng=="
          },
          {
            "name": "Purchase order over $1000",
            "uid": "NQ=="
          }
        ],
        "page_info": {
          "page_size": 20,
          "current_page": 1,
          "total_pages": 1
        },
        "total_count": 3
      }
    }
  }
}
```

### Retrieve a file uploaded to Amazon S3

<Fragment src="/_includes/saas-only.md"/>

<Fragment src="/_includes/graphql/examples/customer-s3-download.md"/>

## Related topics

*  [isEmailAvailable query](../../b2b/company/queries/is-company-email-available.md)
*  [generateCustomerToken mutation](../mutations/generate-token.md)
*  [createCustomerV2 mutation](../mutations/create-v2.md)
*  [createCustomerAddress mutation](../mutations/create-address.md)
