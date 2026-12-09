<InlineAlert variant="info" slots="text1"/>

The `status_code` field is part of the [Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility/). It is available in [Adobe Commerce as a Cloud Service](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/overview) and in Adobe Commerce on Cloud or on-premises projects with [Adobe Commerce Optimizer Connector](https://experienceleague.adobe.com/en/docs/commerce/aco-optimizer-connector/overview) enabled.

`CustomerOrder` includes the following field:

| Field | Type | Description |
|---|---|---|
| `status_code` | String | The status code of the order |

While `status` returns the localized display label for the order status (such as `On Hold` or `Complete`), `status_code` returns the raw status identifier (such as `holded`, `complete`, or a custom status code).
