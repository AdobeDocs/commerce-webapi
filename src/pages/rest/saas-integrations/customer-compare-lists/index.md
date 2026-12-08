---
title: Customer Comparison Lists
description: Learn how to retrieve a customer's compared and recently compared products with admin REST endpoints to add them to a cart in Adobe Commerce as a Cloud Service.
keywords:
  - REST
  - Integration
---

<Fragment src="/_includes/saas-only.md"/>

# Customer comparison lists

The customer comparison list endpoints let admins and integrations read the products that a customer compared, without customer credentials or impersonation, in Adobe Commerce as a Cloud Service.

These endpoints are designed for:

*  Custom Create Order pages built with the [Admin UI SDK](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/) that show the **Products in Comparison List** and **Recently Compared Products** panels to customer service representatives
*  Integrations that add compared products to a cart on behalf of a customer

The endpoints are read-only. Adding a returned product to a cart does not remove it from the comparison list or record new comparison activity.

## Authentication

All endpoints require an admin or integration [bearer token](../../authentication/index.md). The admin user role or integration must have the `Magento_Cart::manage` resource. Requests with a customer token are rejected, even for the customer's own products.

## Website and store context

The website comes from the store view of the request. Send the store view code in the `Store` header, for example `Store: default`. If you omit the header, Commerce uses the default store view. A request with `Store: all` is rejected because it has no website. Store code URL prefixes, such as `/rest/<store_code>/V1/...`, are not supported.

The store view scopes the results:

*  **Customers** - When customer accounts are shared per website, a customer of another website is reported as not found.
*  **Products** - The product name, status, and website assignment are evaluated in the store view.
*  **Admin role scope** - The store view must be within the scope of the admin user role.

## REST API reference

| Method | URL | Description | Role resource |
|--------|-----|-------------|---------------|
| GET | `/V1/customers/:customerId/compare-list/items` | Retrieve the products in the customer's comparison list | `Magento_Cart::manage` |
| GET | `/V1/customers/:customerId/recently-compared/items` | Retrieve the customer's recently compared products | `Magento_Cart::manage` |

Both endpoints accept the following query parameters:

| Parameter | Type | Description | Required |
|---|---|---|---|
| `searchCriteria[pageSize]` | int | The number of items per page, from 1 to 100. Defaults to `20`. | No |
| `searchCriteria[currentPage]` | int | The page number, starting from 1. Defaults to `1`. A page past the last one returns no items. | No |

Filters and sort orders are not supported and are rejected.

### Retrieve the comparison list

`GET /V1/customers/:customerId/compare-list/items` returns a page of products in the customer's current comparison list, in the order that they were added.

The endpoint returns every product in the customer's comparison list, regardless of the store view where the product was added. The `added_in_store_id` field of each item identifies that store view. Comparison lists of guests and other customers are never returned.

Commerce removes deleted products from comparison lists, so they are not returned or counted.

The following example returns the first 20 products in the comparison list of customer `12`:

```text
GET /V1/customers/12/compare-list/items?searchCriteria[pageSize]=20&searchCriteria[currentPage]=1
```

**Response (200):**

```json
{
  "customer_id": 12,
  "website_id": 1,
  "store_id": 1,
  "list_id": 7,
  "total_count": 2,
  "search_criteria": {
    "filter_groups": [],
    "page_size": 20,
    "current_page": 1
  },
  "items": [
    {
      "item_id": 31,
      "product_id": 1402,
      "sku": "MS-TEE-01",
      "name": "Tee",
      "type_id": "configurable",
      "added_in_store_id": 1,
      "is_available": true,
      "requires_configuration": true
    },
    {
      "item_id": 32,
      "product_id": 1500,
      "sku": "BAG-01",
      "name": "Bag",
      "type_id": "simple",
      "added_in_store_id": 1,
      "is_available": false,
      "unavailable_reason": "PRODUCT_DISABLED",
      "requires_configuration": false
    }
  ]
}
```

See [Response fields](#response-fields) for descriptions of the fields.

### Retrieve recently compared products

`GET /V1/customers/:customerId/recently-compared/items` returns a page of products that the customer compared recently in the request store view, most recently compared first.

Recently compared products are separate from the current comparison list:

*  **Current list** - Products that are still in the customer's comparison list are not returned. Use the [comparison list endpoint](#retrieve-the-comparison-list) to retrieve them.
*  **Removed products** - When the customer removes a product from the comparison list, the product is returned as a recently compared product.
*  **Repeated comparisons** - Each product is returned once. Comparing a product again moves it to the top of the list.
*  **Deleted products** - Products remain after they are deleted from the catalog, with the `PRODUCT_NOT_FOUND` reason.

Commerce records recently compared products when a logged-in customer uses the following GraphQL mutations:

*  [`createCompareList`](../../../graphql/schema/products/mutations/create-compare-list.md)
*  [`addProductsToCompareList`](../../../graphql/schema/products/mutations/add-products-to-compare-list.md)
*  [`assignCompareListToCustomer`](../../../graphql/schema/customer/mutations/assign-compare-list.md)

Comparisons by guests are not recorded.

#### Enable recently compared products

Recording recently compared products requires enabling reports. In the Admin, go to **Stores** > **Configuration** > **General** > **Reports** > **General Options** and check the following settings:

1. Set **Enable Reports** to **Yes**.

   This setting is disabled by default.

1. Set **Enable "Add Product To Compare List" Report** to **Yes**.

   This setting is enabled by default.

You can also set the `reports/options/enabled` and `reports/options/product_compare_enabled` paths with the [system configuration API](../system-config/index.md).

When either setting is disabled, the endpoint returns `reporting_enabled: false` and any products that were recorded previously. Comparisons that occur while reports are disabled are not recorded and cannot be recovered.

#### Example request

The following example returns the first 20 recently compared products of customer `12`:

```text
GET /V1/customers/12/recently-compared/items?searchCriteria[pageSize]=20&searchCriteria[currentPage]=1
```

**Response (200):**

```json
{
  "customer_id": 12,
  "website_id": 1,
  "store_id": 1,
  "reporting_enabled": true,
  "total_count": 2,
  "search_criteria": {
    "filter_groups": [],
    "page_size": 20,
    "current_page": 1
  },
  "items": [
    {
      "event_id": 108,
      "product_id": 1402,
      "sku": "MS-TEE-01",
      "name": "Tee",
      "type_id": "configurable",
      "compared_at": "2026-11-24 10:15:30",
      "is_available": true,
      "requires_configuration": true
    },
    {
      "event_id": 94,
      "product_id": 1999,
      "compared_at": "2026-11-23 16:40:00",
      "is_available": false,
      "unavailable_reason": "PRODUCT_NOT_FOUND",
      "requires_configuration": false
    }
  ]
}
```

See [Response fields](#response-fields) for descriptions of the fields.

## Response fields

Both endpoints return a page of products with a similar structure. The **Returned by** column identifies the fields that only one endpoint returns.

<InlineAlert variant="info" slots="text" />

Commerce omits a field from the REST response when its value is `null`.

| Field | Type | Returned by | Description |
|---|---|---|---|
| `customer_id` | int | Both | The ID of the customer. |
| `website_id` | int | Both | The ID of the website of the request store view. |
| `store_id` | int | Both | The ID of the request store view. |
| `list_id` | int | Comparison list | The ID of the comparison list. Omitted when the customer has no comparison list record. A comparison list can exist without items, so use `total_count` to check whether the list is empty. |
| `reporting_enabled` | boolean | Recently compared | Whether Commerce is currently recording recently compared products. See [Enable recently compared products](#enable-recently-compared-products). |
| `total_count` | int | Both | The total number of products. |
| `search_criteria` | object | Both | The pagination values of the request. |
| `items` | array | Both | The products on the current page. |

Each item in the `items` array contains the following fields:

| Field | Type | Returned by | Description |
|---|---|---|---|
| `item_id` | int | Comparison list | The ID of the comparison list item. |
| `event_id` | int | Recently compared | The ID of the most recent comparison event for the product. |
| `product_id` | int | Both | The ID of the product. |
| `sku` | string | Both | The product SKU. Omitted when the product cannot be loaded. |
| `name` | string | Both | The product name in the request store view. Omitted when the product cannot be loaded. |
| `type_id` | string | Both | The product type ID. Omitted when the product cannot be loaded. |
| `added_in_store_id` | int | Comparison list | The ID of the store view where the product was added. |
| `compared_at` | string | Recently compared | The time of the most recent comparison, in UTC (`Y-m-d H:i:s`). |
| `is_available` | boolean | Both | Whether the product can be added to a cart. See [Product availability](#product-availability). |
| `unavailable_reason` | string | Both | The reason that the product is not available. Omitted when `is_available` is `true`. |
| `requires_configuration` | boolean | Both | Whether options must be selected before the product can be added to a cart. |

## Product availability

The `is_available` field is `true` when the product exists, is enabled in the request store view, and is assigned to its website. Commerce does not check stock. Check stock with the inventory endpoints, or when you add the product to a cart.

When `is_available` is `false`, the `unavailable_reason` field returns one of the following values:

| Reason | Description |
|---|---|
| `PRODUCT_DISABLED` | The product is disabled in the request store view. |
| `NOT_IN_WEBSITE` | The product is not assigned to the website of the request store view. |
| `PRODUCT_NOT_FOUND` | The product was deleted or can no longer be loaded. The `sku`, `name`, and `type_id` fields are omitted. |

Unavailable products are still returned and counted, so that the results match what the customer compared.

## Add a compared product to a cart

Comparison lists and recently compared products do not store quantities or product options. Before you add a product to a cart with `POST /V1/carts/:cartId/items`, collect the quantity in your application. When `requires_configuration` is `true`, also collect the product options. This applies to the following products:

*  Configurable, bundle, and grouped products
*  Gift cards
*  Downloadable products with links that are purchased separately
*  Products with required custom options

To add a product that does not require configuration, pass its `sku` and the quantity:

**Request body:**

```json
{
  "cartItem": {
    "quote_id": 26,
    "sku": "BAG-01",
    "qty": 1
  }
}
```

## Error handling

| Status code | Condition | Error message |
|---|---|---|
| `401` | The caller is not an admin user or integration, or lacks the `Magento_Cart::manage` resource | `The consumer isn't authorized to access Magento_Cart::manage.` |
| `401` | The request store view is outside the scope of the admin user role, or the customer's website is outside it when customer accounts are shared globally | `More permissions are needed to access this item.` |
| `400` | The request uses the `Store: all` header. `<source>` is `the comparison list` or `recently compared products`, depending on the endpoint. | `A store view is required to read <source>. Send a store view code in the "Store" header, e.g. "Store: default".` |
| `400` | `searchCriteria[pageSize]` is not from 1 to 100 | `"pageSize" must be between 1 and 100.` |
| `400` | `searchCriteria[currentPage]` is less than 1 | `"currentPage" must be 1 or greater.` |
| `400` | The request includes filters or sort orders | `Only pagination is supported. Remove filter groups and sort orders from "searchCriteria".` |
| `404` | The customer does not exist, or belongs to another website | `No such entity with customerId = <customerId>` |
