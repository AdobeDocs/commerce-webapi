---
title: subscribeProductAlertStock mutation
description: The subscribeProductAlertStock mutation subscribes the logged-in customer to a stock availability alert for the specified product. When the product comes b...

---

# subscribeProductAlertStock mutation

<Fragment src="/_includes/scp-mutation.md" />

The `subscribeProductAlertStock` mutation subscribes the logged-in customer to a stock availability alert for the specified product. When the product comes back in stock, the customer receives an email notification.

This mutation requires a valid [customer authentication token](../../customer/mutations/generate-token.md).

Stock alerts must be enabled for the store (**Stores** > **Configuration** > **Catalog** > **Catalog** > **Product Alerts** > **Allow Alert When Product Comes Back in Stock**). If they are disabled, the mutation returns an error and no subscription is created. Customers can still check and cancel their existing subscriptions.

## Syntax

```graphql
mutation {
  subscribeProductAlertStock(
    input: ProductAlertStockInput!
  ): ProductAlertSubscriptionResult
}
```

## Reference

The [`subscribeProductAlertStock`](/reference/graphql/saas/mutations.md#subscribeproductalertstock) reference provides detailed information about the types and fields defined in this mutation.

## Example usage

The following example subscribes the logged-in customer to a stock alert for the product with SKU `ADB111`.

**Request:**

```graphql
mutation {
  subscribeProductAlertStock(
    input: { sku: "ADB111" }
  ) {
    success
    message
  }
}
```

**Response:**

```json
{
  "data": {
    "subscribeProductAlertStock": {
      "success": true,
      "message": "You saved the alert subscription."
    }
  }
}
```

## Errors

| Error | Description |
| --- | --- |
| `Customer is not logged in.` | The request does not include a valid customer authentication token. |
| `Required parameter "sku" is missing.` | The `sku` field was not provided in the input. |
| `Unable to subscribe to price alert. No such entity.` | No product exists with the specified SKU. |
| `Stock alerts are currently disabled.` | Stock alerts are disabled for the current store. |
| `Unable to subscribe to stock alert` | An internal error occurred while creating the subscription. |

## Related topics

*  [`isSubscribedProductAlertStock` query](../queries/is-subscribed-product-alert-stock.md)
*  [`customerProductAlertStockSubscriptions` query](../queries/customer-product-alert-stock-subscriptions.md)
*  [`unsubscribeProductAlertStock` mutation](unsubscribe-product-alert-stock.md)
*  [`unsubscribeProductAlertStockAll` mutation](unsubscribe-product-alert-stock-all.md)
*  [`subscribeProductAlertPrice` mutation](subscribe-product-alert-price.md)
