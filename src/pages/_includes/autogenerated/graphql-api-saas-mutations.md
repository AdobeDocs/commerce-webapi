## Mutations

### acceptCompanyInvitation

Accept invitation to the company.

**Response:** [`CompanyInvitationOutput`](/reference/graphql/saas/types-c-e.md#companyinvitationoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyInvitationInput!`](/reference/graphql/saas/types-c-e.md#companyinvitationinput) |  |

#### Example

##### Query

```graphql
mutation acceptCompanyInvitation($input: CompanyInvitationInput!) {
  acceptCompanyInvitation(input: $input) {
    success
  }
}
```

##### Variables

```json
{"input": CompanyInvitationInput}
```

##### Response

```json
{"data": {"acceptCompanyInvitation": {"success": false}}}
```

<HorizontalLine />

### acceptNegotiableQuoteTemplate

Update an existing negotiable quote template.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AcceptNegotiableQuoteTemplateInput!`](/reference/graphql/saas/types-a-b.md#acceptnegotiablequotetemplateinput) | An input object that contains the data to update a negotiable quote template. |

#### Example

##### Query

```graphql
mutation acceptNegotiableQuoteTemplate($input: AcceptNegotiableQuoteTemplateInput!) {
  acceptNegotiableQuoteTemplate(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": AcceptNegotiableQuoteTemplateInput}
```

##### Response

```json
{
  "data": {
    "acceptNegotiableQuoteTemplate": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "xyz789",
      "created_by": "xyz789",
      "expiration_date": "abc123",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": false,
      "is_virtual": false,
      "items": [CartItemInterface],
      "max_order_commitment": 123,
      "min_order_commitment": 123,
      "name": "abc123",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "xyz789",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "xyz789",
      "template_id": "4",
      "total_quantity": 987.65,
      "uid": 4,
      "updated_at": "xyz789"
    }
  }
}
```

<HorizontalLine />

### addDownloadableProductsToCart

Add one or more downloadable products to the specified cart. We recommend using `addProductsToCart` instead.

**Response:** [`AddDownloadableProductsToCartOutput`](/reference/graphql/saas/types-a-b.md#adddownloadableproductstocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AddDownloadableProductsToCartInput`](/reference/graphql/saas/types-a-b.md#adddownloadableproductstocartinput) | An input object that defines which downloadable products to add to the cart. |

#### Example

##### Query

```graphql
mutation addDownloadableProductsToCart($input: AddDownloadableProductsToCartInput) {
  addDownloadableProductsToCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": AddDownloadableProductsToCartInput}
```

##### Response

```json
{
  "data": {
    "addDownloadableProductsToCart": {"cart": Cart}
  }
}
```

<HorizontalLine />

### addGiftRegistryRegistrants

Add registrants to the specified gift registry.

**Response:** [`AddGiftRegistryRegistrantsOutput`](/reference/graphql/saas/types-a-b.md#addgiftregistryregistrantsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the gift registry. |
| `registrants` - [`[AddGiftRegistryRegistrantInput!]!`](/reference/graphql/saas/types-a-b.md#addgiftregistryregistrantinput) | An array registrants to add. |

#### Example

##### Query

```graphql
mutation addGiftRegistryRegistrants(
  $giftRegistryUid: ID!,
  $registrants: [AddGiftRegistryRegistrantInput!]!
) {
  addGiftRegistryRegistrants(
    giftRegistryUid: $giftRegistryUid,
    registrants: $registrants
  ) {
    gift_registry {
      ...GiftRegistryFragment
    }
  }
}
```

##### Variables

```json
{
  "giftRegistryUid": 4,
  "registrants": [AddGiftRegistryRegistrantInput]
}
```

##### Response

```json
{
  "data": {
    "addGiftRegistryRegistrants": {
      "gift_registry": GiftRegistry
    }
  }
}
```

<HorizontalLine />

### addProductsToCart

Add any type of product to the cart.

**Response:** [`AddProductsToCartOutput`](/reference/graphql/saas/types-a-b.md#addproductstocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartId` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The cart ID of the shopper. |
| `cartItems` - [`[CartItemInput!]!`](/reference/graphql/saas/types-c-e.md#cartiteminput) | An array that defines the products to add to the cart. |

#### Example

##### Query

```graphql
mutation addProductsToCart(
  $cartId: String!,
  $cartItems: [CartItemInput!]!
) {
  addProductsToCart(
    cartId: $cartId,
    cartItems: $cartItems
  ) {
    cart {
      ...CartFragment
    }
    user_errors {
      ...ErrorFragment
    }
  }
}
```

##### Variables

```json
{
  "cartId": "xyz789",
  "cartItems": [CartItemInput]
}
```

##### Response

```json
{
  "data": {
    "addProductsToCart": {
      "cart": Cart,
      "user_errors": [Error]
    }
  }
}
```

<HorizontalLine />

### addProductsToCompareList

Add products to the specified compare list.

**Response:** [`CompareList`](/reference/graphql/saas/types-c-e.md#comparelist)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AddProductsToCompareListInput`](/reference/graphql/saas/types-a-b.md#addproductstocomparelistinput) | An input object that defines which products to add to an existing compare list. |

#### Example

##### Query

```graphql
mutation addProductsToCompareList($input: AddProductsToCompareListInput) {
  addProductsToCompareList(input: $input) {
    attributes {
      ...ComparableAttributeFragment
    }
    item_count
    items {
      ...ComparableItemFragment
    }
    uid
  }
}
```

##### Variables

```json
{"input": AddProductsToCompareListInput}
```

##### Response

```json
{
  "data": {
    "addProductsToCompareList": {
      "attributes": [ComparableAttribute],
      "item_count": 123,
      "items": [ComparableItem],
      "uid": "4"
    }
  }
}
```

<HorizontalLine />

### addProductsToNewCart

Creates a new cart and add any type of product to it

**Response:** [`AddProductsToNewCartOutput`](/reference/graphql/saas/types-a-b.md#addproductstonewcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartItems` - [`[CartItemInput!]!`](/reference/graphql/saas/types-c-e.md#cartiteminput) | An array that defines the products to add to the new cart |

#### Example

##### Query

```graphql
mutation addProductsToNewCart($cartItems: [CartItemInput!]!) {
  addProductsToNewCart(cartItems: $cartItems) {
    cart {
      ...CartFragment
    }
    user_errors {
      ...CartUserInputErrorFragment
    }
  }
}
```

##### Variables

```json
{"cartItems": [CartItemInput]}
```

##### Response

```json
{
  "data": {
    "addProductsToNewCart": {
      "cart": Cart,
      "user_errors": [CartUserInputError]
    }
  }
}
```

<HorizontalLine />

### addProductsToRequisitionList

Add items to the specified requisition list.

**Response:** [`AddProductsToRequisitionListOutput`](/reference/graphql/saas/types-a-b.md#addproductstorequisitionlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `requisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the requisition list. |
| `requisitionListItems` - [`[RequisitionListItemsInput!]!`](/reference/graphql/saas/types-q-s.md#requisitionlistitemsinput) | An array of products to be added to the requisition list. |

#### Example

##### Query

```graphql
mutation addProductsToRequisitionList(
  $requisitionListUid: ID!,
  $requisitionListItems: [RequisitionListItemsInput!]!
) {
  addProductsToRequisitionList(
    requisitionListUid: $requisitionListUid,
    requisitionListItems: $requisitionListItems
  ) {
    requisition_list {
      ...RequisitionListFragment
    }
  }
}
```

##### Variables

```json
{
  "requisitionListUid": 4,
  "requisitionListItems": [RequisitionListItemsInput]
}
```

##### Response

```json
{
  "data": {
    "addProductsToRequisitionList": {
      "requisition_list": RequisitionList
    }
  }
}
```

<HorizontalLine />

### addProductsToWishlist

Add one or more products to the specified wish list. This mutation supports all product types.

**Response:** [`AddProductsToWishlistOutput`](/reference/graphql/saas/types-a-b.md#addproductstowishlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `wishlistId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of a wish list. |
| `wishlistItems` - [`[WishlistItemInput!]!`](/reference/graphql/saas/types-t-z.md#wishlistiteminput) | An array of products to add to the wish list. |

#### Example

##### Query

```graphql
mutation addProductsToWishlist(
  $wishlistId: ID!,
  $wishlistItems: [WishlistItemInput!]!
) {
  addProductsToWishlist(
    wishlistId: $wishlistId,
    wishlistItems: $wishlistItems
  ) {
    user_errors {
      ...WishListUserInputErrorFragment
    }
    wishlist {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{
  "wishlistId": "4",
  "wishlistItems": [WishlistItemInput]
}
```

##### Response

```json
{
  "data": {
    "addProductsToWishlist": {
      "user_errors": [WishListUserInputError],
      "wishlist": Wishlist
    }
  }
}
```

<HorizontalLine />

### addPublicRequisitionListItemsToCart

Add items from a public requisition list (identified by token) to a cart. Does not require authentication; guests must supply a cart_id obtained via createGuestCart. Omit item_uids to add every item in the list.

**Response:** [`AddPublicRequisitionListItemsToCartOutput`](/reference/graphql/saas/types-a-b.md#addpublicrequisitionlistitemstocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AddPublicRequisitionListItemsToCartInput!`](/reference/graphql/saas/types-a-b.md#addpublicrequisitionlistitemstocartinput) |  |

#### Example

##### Query

```graphql
mutation addPublicRequisitionListItemsToCart($input: AddPublicRequisitionListItemsToCartInput!) {
  addPublicRequisitionListItemsToCart(input: $input) {
    cart {
      ...CartFragment
    }
    user_errors {
      ...PublicRequisitionListUserErrorFragment
    }
  }
}
```

##### Variables

```json
{"input": AddPublicRequisitionListItemsToCartInput}
```

##### Response

```json
{
  "data": {
    "addPublicRequisitionListItemsToCart": {
      "cart": Cart,
      "user_errors": [PublicRequisitionListUserError]
    }
  }
}
```

<HorizontalLine />

### addPurchaseOrderComment

Add a comment to an existing purchase order.

**Response:** [`AddPurchaseOrderCommentOutput`](/reference/graphql/saas/types-a-b.md#addpurchaseordercommentoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AddPurchaseOrderCommentInput!`](/reference/graphql/saas/types-a-b.md#addpurchaseordercommentinput) |  |

#### Example

##### Query

```graphql
mutation addPurchaseOrderComment($input: AddPurchaseOrderCommentInput!) {
  addPurchaseOrderComment(input: $input) {
    comment {
      ...PurchaseOrderCommentFragment
    }
  }
}
```

##### Variables

```json
{"input": AddPurchaseOrderCommentInput}
```

##### Response

```json
{
  "data": {
    "addPurchaseOrderComment": {
      "comment": PurchaseOrderComment
    }
  }
}
```

<HorizontalLine />

### addPurchaseOrderItemsToCart

Add purchase order items to the shopping cart.

**Response:** [`AddProductsToCartOutput`](/reference/graphql/saas/types-a-b.md#addproductstocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AddPurchaseOrderItemsToCartInput!`](/reference/graphql/saas/types-a-b.md#addpurchaseorderitemstocartinput) |  |

#### Example

##### Query

```graphql
mutation addPurchaseOrderItemsToCart($input: AddPurchaseOrderItemsToCartInput!) {
  addPurchaseOrderItemsToCart(input: $input) {
    cart {
      ...CartFragment
    }
    user_errors {
      ...ErrorFragment
    }
  }
}
```

##### Variables

```json
{"input": AddPurchaseOrderItemsToCartInput}
```

##### Response

```json
{
  "data": {
    "addPurchaseOrderItemsToCart": {
      "cart": Cart,
      "user_errors": [Error]
    }
  }
}
```

<HorizontalLine />

### addRequisitionListItemsToCart

Add items in the requisition list to the customer's cart.

**Response:** [`AddRequisitionListItemsToCartOutput`](/reference/graphql/saas/types-a-b.md#addrequisitionlistitemstocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `requisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the requisition list. |
| `requisitionListItemUids` - [`[ID!]`](/reference/graphql/saas/types-f-i.md#id) | An array of UIDs presenting products to be added to the cart. If no UIDs are specified, all items in the requisition list will be added to the cart. |

#### Example

##### Query

```graphql
mutation addRequisitionListItemsToCart(
  $requisitionListUid: ID!,
  $requisitionListItemUids: [ID!]
) {
  addRequisitionListItemsToCart(
    requisitionListUid: $requisitionListUid,
    requisitionListItemUids: $requisitionListItemUids
  ) {
    add_requisition_list_items_to_cart_user_errors {
      ...AddRequisitionListItemToCartUserErrorFragment
    }
    cart {
      ...CartFragment
    }
    status
  }
}
```

##### Variables

```json
{
  "requisitionListUid": "4",
  "requisitionListItemUids": ["4"]
}
```

##### Response

```json
{
  "data": {
    "addRequisitionListItemsToCart": {
      "add_requisition_list_items_to_cart_user_errors": [
        AddRequisitionListItemToCartUserError
      ],
      "cart": Cart,
      "status": true
    }
  }
}
```

<HorizontalLine />

### addReturnComment

Add a comment to an existing return.

**Response:** [`AddReturnCommentOutput`](/reference/graphql/saas/types-a-b.md#addreturncommentoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AddReturnCommentInput!`](/reference/graphql/saas/types-a-b.md#addreturncommentinput) | An input object that defines a return comment. |

#### Example

##### Query

```graphql
mutation addReturnComment($input: AddReturnCommentInput!) {
  addReturnComment(input: $input) {
    return {
      ...ReturnFragment
    }
  }
}
```

##### Variables

```json
{"input": AddReturnCommentInput}
```

##### Response

```json
{"data": {"addReturnComment": {"return": Return}}}
```

<HorizontalLine />

### addReturnTracking

Add tracking information to the return.

**Response:** [`AddReturnTrackingOutput`](/reference/graphql/saas/types-a-b.md#addreturntrackingoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AddReturnTrackingInput!`](/reference/graphql/saas/types-a-b.md#addreturntrackinginput) | An input object that defines tracking information. |

#### Example

##### Query

```graphql
mutation addReturnTracking($input: AddReturnTrackingInput!) {
  addReturnTracking(input: $input) {
    return {
      ...ReturnFragment
    }
    return_shipping_tracking {
      ...ReturnShippingTrackingFragment
    }
  }
}
```

##### Variables

```json
{"input": AddReturnTrackingInput}
```

##### Response

```json
{
  "data": {
    "addReturnTracking": {
      "return": Return,
      "return_shipping_tracking": ReturnShippingTracking
    }
  }
}
```

<HorizontalLine />

### addWishlistItemsToCart

Add items in the specified wishlist to the customer's cart.

**Response:** [`AddWishlistItemsToCartOutput`](/reference/graphql/saas/types-a-b.md#addwishlistitemstocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `wishlistId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the wish list |
| `wishlistItemIds` - [`[ID!]`](/reference/graphql/saas/types-f-i.md#id) | An array of IDs representing products to be added to the cart. If no IDs are specified, all items in the wishlist will be added to the cart |

#### Example

##### Query

```graphql
mutation addWishlistItemsToCart(
  $wishlistId: ID!,
  $wishlistItemIds: [ID!]
) {
  addWishlistItemsToCart(
    wishlistId: $wishlistId,
    wishlistItemIds: $wishlistItemIds
  ) {
    add_wishlist_items_to_cart_user_errors {
      ...WishlistCartUserInputErrorFragment
    }
    status
    wishlist {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{
  "wishlistId": "4",
  "wishlistItemIds": ["4"]
}
```

##### Response

```json
{
  "data": {
    "addWishlistItemsToCart": {
      "add_wishlist_items_to_cart_user_errors": [
        WishlistCartUserInputError
      ],
      "status": false,
      "wishlist": Wishlist
    }
  }
}
```

<HorizontalLine />

### appendPaymentServicesStorefrontLogs

Appends Payment Services storefront log entries to the Commerce server log

**Response:** [`AppendPaymentServicesStorefrontLogsOutput`](/reference/graphql/saas/types-a-b.md#appendpaymentservicesstorefrontlogsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `logs` - [`AppendPaymentServicesStorefrontLogsInput!`](/reference/graphql/saas/types-a-b.md#appendpaymentservicesstorefrontlogsinput) | Storefront log entries to append |

#### Example

##### Query

```graphql
mutation appendPaymentServicesStorefrontLogs($logs: AppendPaymentServicesStorefrontLogsInput!) {
  appendPaymentServicesStorefrontLogs(logs: $logs) {
    success
  }
}
```

##### Variables

```json
{"logs": AppendPaymentServicesStorefrontLogsInput}
```

##### Response

```json
{"data": {"appendPaymentServicesStorefrontLogs": {"success": false}}}
```

<HorizontalLine />

### applyCouponToCart

Apply a pre-defined coupon code to the specified cart.

**Response:** [`ApplyCouponToCartOutput`](/reference/graphql/saas/types-a-b.md#applycoupontocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ApplyCouponToCartInput`](/reference/graphql/saas/types-a-b.md#applycoupontocartinput) | An input object that defines the coupon code to apply to the cart. |

#### Example

##### Query

```graphql
mutation applyCouponToCart($input: ApplyCouponToCartInput) {
  applyCouponToCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": ApplyCouponToCartInput}
```

##### Response

```json
{"data": {"applyCouponToCart": {"cart": Cart}}}
```

<HorizontalLine />

### applyCouponsToCart

Apply a pre-defined coupon code to the specified cart.

**Response:** [`ApplyCouponToCartOutput`](/reference/graphql/saas/types-a-b.md#applycoupontocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ApplyCouponsToCartInput`](/reference/graphql/saas/types-a-b.md#applycouponstocartinput) | An input object that defines the coupon code to apply to the cart. |

#### Example

##### Query

```graphql
mutation applyCouponsToCart($input: ApplyCouponsToCartInput) {
  applyCouponsToCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": ApplyCouponsToCartInput}
```

##### Response

```json
{"data": {"applyCouponsToCart": {"cart": Cart}}}
```

<HorizontalLine />

### applyGiftCardToCart

Apply a pre-defined gift card code to the specified cart.

**Response:** [`ApplyGiftCardToCartOutput`](/reference/graphql/saas/types-a-b.md#applygiftcardtocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ApplyGiftCardToCartInput`](/reference/graphql/saas/types-a-b.md#applygiftcardtocartinput) | An input object that specifies the gift card code and cart. |

#### Example

##### Query

```graphql
mutation applyGiftCardToCart($input: ApplyGiftCardToCartInput) {
  applyGiftCardToCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": ApplyGiftCardToCartInput}
```

##### Response

```json
{"data": {"applyGiftCardToCart": {"cart": Cart}}}
```

<HorizontalLine />

### applyRewardPointsToCart

Apply all available points, up to the cart total. Partial redemption is not available.

**Response:** [`ApplyRewardPointsToCartOutput`](/reference/graphql/saas/types-a-b.md#applyrewardpointstocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) |  |

#### Example

##### Query

```graphql
mutation applyRewardPointsToCart($cartId: ID!) {
  applyRewardPointsToCart(cartId: $cartId) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"cartId": "4"}
```

##### Response

```json
{"data": {"applyRewardPointsToCart": {"cart": Cart}}}
```

<HorizontalLine />

### applyStoreCreditToCart

Apply store credit to the specified cart.

**Response:** [`ApplyStoreCreditToCartOutput`](/reference/graphql/saas/types-a-b.md#applystorecredittocartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ApplyStoreCreditToCartInput!`](/reference/graphql/saas/types-a-b.md#applystorecredittocartinput) | An input object that specifies the cart ID. |

#### Example

##### Query

```graphql
mutation applyStoreCreditToCart($input: ApplyStoreCreditToCartInput!) {
  applyStoreCreditToCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": ApplyStoreCreditToCartInput}
```

##### Response

```json
{"data": {"applyStoreCreditToCart": {"cart": Cart}}}
```

<HorizontalLine />

### approvePurchaseOrders

Approve purchase orders.

**Response:** [`PurchaseOrdersActionOutput`](/reference/graphql/saas/types-k-p.md#purchaseordersactionoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PurchaseOrdersActionInput!`](/reference/graphql/saas/types-k-p.md#purchaseordersactioninput) |  |

#### Example

##### Query

```graphql
mutation approvePurchaseOrders($input: PurchaseOrdersActionInput!) {
  approvePurchaseOrders(input: $input) {
    errors {
      ...PurchaseOrderActionErrorFragment
    }
    purchase_orders {
      ...PurchaseOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PurchaseOrdersActionInput}
```

##### Response

```json
{
  "data": {
    "approvePurchaseOrders": {
      "errors": [PurchaseOrderActionError],
      "purchase_orders": [PurchaseOrder]
    }
  }
}
```

<HorizontalLine />

### assignChildCompany

Assign a child company to a parent company within the company relation hierarchy.

**Response:** [`AssignChildCompanyOutput`](/reference/graphql/saas/types-a-b.md#assignchildcompanyoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`AssignChildCompanyInput!`](/reference/graphql/saas/types-a-b.md#assignchildcompanyinput) | An input object that defines which companies to relate. |

#### Example

##### Query

```graphql
mutation assignChildCompany($input: AssignChildCompanyInput!) {
  assignChildCompany(input: $input) {
    company_hierarchy {
      ...CompanyHierarchyFragment
    }
  }
}
```

##### Variables

```json
{"input": AssignChildCompanyInput}
```

##### Response

```json
{
  "data": {
    "assignChildCompany": {
      "company_hierarchy": CompanyHierarchy
    }
  }
}
```

<HorizontalLine />

### assignCompareListToCustomer

Assign the specified compare list to the logged in customer.

**Response:** [`AssignCompareListToCustomerOutput`](/reference/graphql/saas/types-a-b.md#assigncomparelisttocustomeroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `uid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the compare list to be assigned. |

#### Example

##### Query

```graphql
mutation assignCompareListToCustomer($uid: ID!) {
  assignCompareListToCustomer(uid: $uid) {
    compare_list {
      ...CompareListFragment
    }
    result
  }
}
```

##### Variables

```json
{"uid": 4}
```

##### Response

```json
{
  "data": {
    "assignCompareListToCustomer": {
      "compare_list": CompareList,
      "result": true
    }
  }
}
```

<HorizontalLine />

### assignCustomerToGuestCart

Assign a logged-in customer to the specified guest shopping cart.

**Response:** [`Cart!`](/reference/graphql/saas/types-c-e.md#cart)

#### Arguments

| Name | Description |
|------|-------------|
| `cart_id` - [`String!`](/reference/graphql/saas/types-q-s.md#string) |  |

#### Example

##### Query

```graphql
mutation assignCustomerToGuestCart($cart_id: String!) {
  assignCustomerToGuestCart(cart_id: $cart_id) {
    applied_coupons {
      ...AppliedCouponFragment
    }
    applied_gift_cards {
      ...AppliedGiftCardFragment
    }
    applied_reward_points {
      ...RewardPointsAmountFragment
    }
    applied_store_credit {
      ...AppliedStoreCreditFragment
    }
    available_free_gifts {
      ...AvailableFreeGiftFragment
    }
    available_gift_wrappings {
      ...GiftWrappingFragment
    }
    available_payment_methods {
      ...AvailablePaymentMethodFragment
    }
    billing_address {
      ...BillingCartAddressFragment
    }
    custom_attributes {
      ...CustomAttributeFragment
    }
    email
    gift_message {
      ...GiftMessageFragment
    }
    gift_receipt_included
    gift_wrapping {
      ...GiftWrappingFragment
    }
    has_available_free_gifts
    id
    is_virtual
    itemsV2 {
      ...CartItemsFragment
    }
    prices {
      ...CartPricesFragment
    }
    printed_card_included
    rules {
      ...CartRuleStorefrontFragment
    }
    selected_payment_method {
      ...SelectedPaymentMethodFragment
    }
    shipping_addresses {
      ...ShippingCartAddressFragment
    }
    total_quantity
  }
}
```

##### Variables

```json
{"cart_id": "xyz789"}
```

##### Response

```json
{
  "data": {
    "assignCustomerToGuestCart": {
      "applied_coupons": [AppliedCoupon],
      "applied_gift_cards": [AppliedGiftCard],
      "applied_reward_points": RewardPointsAmount,
      "applied_store_credit": AppliedStoreCredit,
      "available_free_gifts": [AvailableFreeGift],
      "available_gift_wrappings": [GiftWrapping],
      "available_payment_methods": [
        AvailablePaymentMethod
      ],
      "billing_address": BillingCartAddress,
      "custom_attributes": [CustomAttribute],
      "email": "abc123",
      "gift_message": GiftMessage,
      "gift_receipt_included": false,
      "gift_wrapping": GiftWrapping,
      "has_available_free_gifts": true,
      "id": 4,
      "is_virtual": true,
      "itemsV2": CartItems,
      "prices": CartPrices,
      "printed_card_included": true,
      "rules": [CartRuleStorefront],
      "selected_payment_method": SelectedPaymentMethod,
      "shipping_addresses": [ShippingCartAddress],
      "total_quantity": 987.65
    }
  }
}
```

<HorizontalLine />

### cancelNegotiableQuoteTemplate

Cancel a negotiable quote template

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CancelNegotiableQuoteTemplateInput!`](/reference/graphql/saas/types-c-e.md#cancelnegotiablequotetemplateinput) | An input object that cancels a negotiable quote template. |

#### Example

##### Query

```graphql
mutation cancelNegotiableQuoteTemplate($input: CancelNegotiableQuoteTemplateInput!) {
  cancelNegotiableQuoteTemplate(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": CancelNegotiableQuoteTemplateInput}
```

##### Response

```json
{
  "data": {
    "cancelNegotiableQuoteTemplate": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "xyz789",
      "created_by": "xyz789",
      "expiration_date": "xyz789",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": false,
      "is_virtual": false,
      "items": [CartItemInterface],
      "max_order_commitment": 987,
      "min_order_commitment": 123,
      "name": "abc123",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "xyz789",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "abc123",
      "template_id": 4,
      "total_quantity": 987.65,
      "uid": "4",
      "updated_at": "xyz789"
    }
  }
}
```

<HorizontalLine />

### cancelOrder

Cancel the specified customer order.

**Response:** [`CancelOrderOutput`](/reference/graphql/saas/types-c-e.md#cancelorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CancelOrderInput!`](/reference/graphql/saas/types-c-e.md#cancelorderinput) |  |

#### Example

##### Query

```graphql
mutation cancelOrder($input: CancelOrderInput!) {
  cancelOrder(input: $input) {
    error
    errorV2 {
      ...CancelOrderErrorFragment
    }
    order {
      ...CustomerOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": CancelOrderInput}
```

##### Response

```json
{
  "data": {
    "cancelOrder": {
      "error": "abc123",
      "errorV2": CancelOrderError,
      "order": CustomerOrder
    }
  }
}
```

<HorizontalLine />

### cancelPurchaseOrders

Cancel purchase orders.

**Response:** [`PurchaseOrdersActionOutput`](/reference/graphql/saas/types-k-p.md#purchaseordersactionoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PurchaseOrdersActionInput!`](/reference/graphql/saas/types-k-p.md#purchaseordersactioninput) |  |

#### Example

##### Query

```graphql
mutation cancelPurchaseOrders($input: PurchaseOrdersActionInput!) {
  cancelPurchaseOrders(input: $input) {
    errors {
      ...PurchaseOrderActionErrorFragment
    }
    purchase_orders {
      ...PurchaseOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PurchaseOrdersActionInput}
```

##### Response

```json
{
  "data": {
    "cancelPurchaseOrders": {
      "errors": [PurchaseOrderActionError],
      "purchase_orders": [PurchaseOrder]
    }
  }
}
```

<HorizontalLine />

### changeCustomerPassword

Change the password for the logged-in customer.

**Response:** [`Customer`](/reference/graphql/saas/types-c-e.md#customer)

#### Arguments

| Name | Description |
|------|-------------|
| `currentPassword` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's original password. |
| `newPassword` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's updated password. |

#### Example

##### Query

```graphql
mutation changeCustomerPassword(
  $currentPassword: String!,
  $newPassword: String!
) {
  changeCustomerPassword(
    currentPassword: $currentPassword,
    newPassword: $newPassword
  ) {
    addresses {
      ...CustomerAddressFragment
    }
    addressesV2 {
      ...CustomerAddressesFragment
    }
    admin_assistance_actions {
      ...AdminAssistanceActionsFragment
    }
    allow_remote_shopping_assistance
    chain_totals {
      ...OrderChainTotalFragment
    }
    companies {
      ...UserCompaniesOutputFragment
    }
    company_hierarchy {
      ...CompanyHierarchyFragment
    }
    compare_list {
      ...CompareListFragment
    }
    confirmation_status
    created_at
    custom_attributes {
      ...AttributeValueInterfaceFragment
    }
    date_of_birth
    default_billing
    default_shipping
    email
    firstname
    gender
    gift_registries {
      ...GiftRegistryFragment
    }
    gift_registry {
      ...GiftRegistryFragment
    }
    group {
      ...CustomerGroupStorefrontFragment
    }
    id
    is_subscribed
    job_title
    lastname
    middlename
    orders {
      ...CustomerOrdersFragment
    }
    prefix
    purchase_order {
      ...PurchaseOrderFragment
    }
    purchase_order_approval_rule {
      ...PurchaseOrderApprovalRuleFragment
    }
    purchase_order_approval_rule_metadata {
      ...PurchaseOrderApprovalRuleMetadataFragment
    }
    purchase_order_approval_rules {
      ...PurchaseOrderApprovalRulesFragment
    }
    purchase_orders {
      ...PurchaseOrdersFragment
    }
    purchase_orders_enabled
    quote_enabled
    requisition_lists {
      ...RequisitionListsFragment
    }
    return {
      ...ReturnFragment
    }
    returns {
      ...ReturnsFragment
    }
    reviews {
      ...ProductReviewsFragment
    }
    reward_points {
      ...RewardPointsFragment
    }
    role {
      ...CompanyRoleFragment
    }
    segments {
      ...CustomerSegmentStorefrontFragment
    }
    status
    store_credit {
      ...CustomerStoreCreditFragment
    }
    structure_id
    suffix
    taxvat
    team {
      ...CompanyTeamFragment
    }
    telephone
    wishlist_v2 {
      ...WishlistFragment
    }
    wishlists {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{
  "currentPassword": "abc123",
  "newPassword": "abc123"
}
```

##### Response

```json
{
  "data": {
    "changeCustomerPassword": {
      "addresses": [CustomerAddress],
      "addressesV2": CustomerAddresses,
      "admin_assistance_actions": AdminAssistanceActions,
      "allow_remote_shopping_assistance": true,
      "chain_totals": OrderChainTotal,
      "companies": UserCompaniesOutput,
      "company_hierarchy": [CompanyHierarchy],
      "compare_list": CompareList,
      "confirmation_status": "ACCOUNT_CONFIRMED",
      "created_at": "xyz789",
      "custom_attributes": [AttributeValueInterface],
      "date_of_birth": "abc123",
      "default_billing": "xyz789",
      "default_shipping": "abc123",
      "email": "xyz789",
      "firstname": "abc123",
      "gender": 987,
      "gift_registries": [GiftRegistry],
      "gift_registry": GiftRegistry,
      "group": CustomerGroupStorefront,
      "id": 4,
      "is_subscribed": true,
      "job_title": "abc123",
      "lastname": "xyz789",
      "middlename": "abc123",
      "orders": CustomerOrders,
      "prefix": "xyz789",
      "purchase_order": PurchaseOrder,
      "purchase_order_approval_rule": PurchaseOrderApprovalRule,
      "purchase_order_approval_rule_metadata": PurchaseOrderApprovalRuleMetadata,
      "purchase_order_approval_rules": PurchaseOrderApprovalRules,
      "purchase_orders": PurchaseOrders,
      "purchase_orders_enabled": true,
      "quote_enabled": false,
      "requisition_lists": RequisitionLists,
      "return": Return,
      "returns": Returns,
      "reviews": ProductReviews,
      "reward_points": RewardPoints,
      "role": CompanyRole,
      "segments": [CustomerSegmentStorefront],
      "status": "ACTIVE",
      "store_credit": CustomerStoreCredit,
      "structure_id": 4,
      "suffix": "abc123",
      "taxvat": "abc123",
      "team": CompanyTeam,
      "telephone": "abc123",
      "wishlist_v2": Wishlist,
      "wishlists": [Wishlist]
    }
  }
}
```

<HorizontalLine />

### clearCart

Remove all items from the specified cart.

**Response:** [`ClearCartOutput!`](/reference/graphql/saas/types-c-e.md#clearcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ClearCartInput!`](/reference/graphql/saas/types-c-e.md#clearcartinput) | An input object that defines cart ID of the shopper. |

#### Example

##### Query

```graphql
mutation clearCart($input: ClearCartInput!) {
  clearCart(input: $input) {
    cart {
      ...CartFragment
    }
    errors {
      ...ClearCartErrorFragment
    }
  }
}
```

##### Variables

```json
{"input": ClearCartInput}
```

##### Response

```json
{
  "data": {
    "clearCart": {
      "cart": Cart,
      "errors": [ClearCartError]
    }
  }
}
```

<HorizontalLine />

### clearCustomerCart

Remove all items from the specified cart.

**Response:** [`ClearCustomerCartOutput`](/reference/graphql/saas/types-c-e.md#clearcustomercartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartUid` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The masked ID of the cart. |

#### Example

##### Query

```graphql
mutation clearCustomerCart($cartUid: String!) {
  clearCustomerCart(cartUid: $cartUid) {
    cart {
      ...CartFragment
    }
    status
  }
}
```

##### Variables

```json
{"cartUid": "abc123"}
```

##### Response

```json
{
  "data": {
    "clearCustomerCart": {"cart": Cart, "status": true}
  }
}
```

<HorizontalLine />

### clearWishlist

Remove all the products from the specified wish list.

**Response:** [`RemoveProductsFromWishlistOutput`](/reference/graphql/saas/types-q-s.md#removeproductsfromwishlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `wishlistId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of a wish list. |

#### Example

##### Query

```graphql
mutation clearWishlist($wishlistId: ID!) {
  clearWishlist(wishlistId: $wishlistId) {
    user_errors {
      ...WishListUserInputErrorFragment
    }
    wishlist {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{"wishlistId": 4}
```

##### Response

```json
{
  "data": {
    "clearWishlist": {
      "user_errors": [WishListUserInputError],
      "wishlist": Wishlist
    }
  }
}
```

<HorizontalLine />

### closeNegotiableQuotes

Mark a negotiable quote as closed. The negotiable quote is still visible on the storefront.

**Response:** [`CloseNegotiableQuotesOutput`](/reference/graphql/saas/types-c-e.md#closenegotiablequotesoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CloseNegotiableQuotesInput!`](/reference/graphql/saas/types-c-e.md#closenegotiablequotesinput) | An input object that closes a negotiable quote. |

#### Example

##### Query

```graphql
mutation closeNegotiableQuotes($input: CloseNegotiableQuotesInput!) {
  closeNegotiableQuotes(input: $input) {
    negotiable_quotes {
      ...NegotiableQuotesOutputFragment
    }
    operation_results {
      ... on NegotiableQuoteUidOperationSuccess {
        ...NegotiableQuoteUidOperationSuccessFragment
      }
      ... on CloseNegotiableQuoteOperationFailure {
        ...CloseNegotiableQuoteOperationFailureFragment
      }
    }
    result_status
  }
}
```

##### Variables

```json
{"input": CloseNegotiableQuotesInput}
```

##### Response

```json
{
  "data": {
    "closeNegotiableQuotes": {
      "negotiable_quotes": NegotiableQuotesOutput,
      "operation_results": [
        NegotiableQuoteUidOperationSuccess
      ],
      "result_status": "SUCCESS"
    }
  }
}
```

<HorizontalLine />

### completeOrder

Synchronizes order details and place the order

**Response:** [`PlaceOrderOutput`](/reference/graphql/saas/types-k-p.md#placeorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompleteOrderInput`](/reference/graphql/saas/types-c-e.md#completeorderinput) | Describes the variables needed to complete or place the order |

#### Example

##### Query

```graphql
mutation completeOrder($input: CompleteOrderInput) {
  completeOrder(input: $input) {
    errors {
      ...PlaceOrderErrorFragment
    }
    orderV2 {
      ...CustomerOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": CompleteOrderInput}
```

##### Response

```json
{
  "data": {
    "completeOrder": {
      "errors": [PlaceOrderError],
      "orderV2": CustomerOrder
    }
  }
}
```

<HorizontalLine />

### confirmCancelOrder

Cancel the specified guest customer order.

**Response:** [`CancelOrderOutput`](/reference/graphql/saas/types-c-e.md#cancelorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ConfirmCancelOrderInput!`](/reference/graphql/saas/types-c-e.md#confirmcancelorderinput) |  |

#### Example

##### Query

```graphql
mutation confirmCancelOrder($input: ConfirmCancelOrderInput!) {
  confirmCancelOrder(input: $input) {
    error
    errorV2 {
      ...CancelOrderErrorFragment
    }
    order {
      ...CustomerOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": ConfirmCancelOrderInput}
```

##### Response

```json
{
  "data": {
    "confirmCancelOrder": {
      "error": "xyz789",
      "errorV2": CancelOrderError,
      "order": CustomerOrder
    }
  }
}
```

<HorizontalLine />

### confirmEmail

Confirms the email address for a customer.

**Response:** [`CustomerOutput`](/reference/graphql/saas/types-c-e.md#customeroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ConfirmEmailInput!`](/reference/graphql/saas/types-c-e.md#confirmemailinput) | An input object to identify the customer to confirm the email. |

#### Example

##### Query

```graphql
mutation confirmEmail($input: ConfirmEmailInput!) {
  confirmEmail(input: $input) {
    customer {
      ...CustomerFragment
    }
  }
}
```

##### Variables

```json
{"input": ConfirmEmailInput}
```

##### Response

```json
{"data": {"confirmEmail": {"customer": Customer}}}
```

<HorizontalLine />

### confirmReturn

Confirm the return.

**Response:** [`RequestReturnOutput`](/reference/graphql/saas/types-q-s.md#requestreturnoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ConfirmReturnInput!`](/reference/graphql/saas/types-c-e.md#confirmreturninput) |  |

#### Example

##### Query

```graphql
mutation confirmReturn($input: ConfirmReturnInput!) {
  confirmReturn(input: $input) {
    return {
      ...ReturnFragment
    }
    returns {
      ...ReturnsFragment
    }
  }
}
```

##### Variables

```json
{"input": ConfirmReturnInput}
```

##### Response

```json
{
  "data": {
    "confirmReturn": {
      "return": Return,
      "returns": Returns
    }
  }
}
```

<HorizontalLine />

### contactUs

Send a 'Contact Us' email to the merchant.

**Response:** [`ContactUsOutput`](/reference/graphql/saas/types-c-e.md#contactusoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ContactUsInput!`](/reference/graphql/saas/types-c-e.md#contactusinput) | An input object that defines shopper information. |

#### Example

##### Query

```graphql
mutation contactUs($input: ContactUsInput!) {
  contactUs(input: $input) {
    status
  }
}
```

##### Variables

```json
{"input": ContactUsInput}
```

##### Response

```json
{"data": {"contactUs": {"status": true}}}
```

<HorizontalLine />

### copyItemsBetweenRequisitionLists

Copy items from one requisition list to another.

**Response:** [`CopyItemsFromRequisitionListsOutput`](/reference/graphql/saas/types-c-e.md#copyitemsfromrequisitionlistsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `sourceRequisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the source requisition list. |
| `destinationRequisitionListUid` - [`ID`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the destination requisition list. If null, a new requisition list will be created. |
| `requisitionListItem` - [`CopyItemsBetweenRequisitionListsInput`](/reference/graphql/saas/types-c-e.md#copyitemsbetweenrequisitionlistsinput) | The list of products to copy. |

#### Example

##### Query

```graphql
mutation copyItemsBetweenRequisitionLists(
  $sourceRequisitionListUid: ID!,
  $destinationRequisitionListUid: ID,
  $requisitionListItem: CopyItemsBetweenRequisitionListsInput
) {
  copyItemsBetweenRequisitionLists(
    sourceRequisitionListUid: $sourceRequisitionListUid,
    destinationRequisitionListUid: $destinationRequisitionListUid,
    requisitionListItem: $requisitionListItem
  ) {
    requisition_list {
      ...RequisitionListFragment
    }
  }
}
```

##### Variables

```json
{
  "sourceRequisitionListUid": 4,
  "destinationRequisitionListUid": 4,
  "requisitionListItem": CopyItemsBetweenRequisitionListsInput
}
```

##### Response

```json
{
  "data": {
    "copyItemsBetweenRequisitionLists": {
      "requisition_list": RequisitionList
    }
  }
}
```

<HorizontalLine />

### copyProductsBetweenWishlists

Copy products from one wish list to another. The original wish list is unchanged.

**Response:** [`CopyProductsBetweenWishlistsOutput`](/reference/graphql/saas/types-c-e.md#copyproductsbetweenwishlistsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `sourceWishlistUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the original wish list. |
| `destinationWishlistUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the target wish list. |
| `wishlistItems` - [`[WishlistItemCopyInput!]!`](/reference/graphql/saas/types-t-z.md#wishlistitemcopyinput) | An array of items to copy. |

#### Example

##### Query

```graphql
mutation copyProductsBetweenWishlists(
  $sourceWishlistUid: ID!,
  $destinationWishlistUid: ID!,
  $wishlistItems: [WishlistItemCopyInput!]!
) {
  copyProductsBetweenWishlists(
    sourceWishlistUid: $sourceWishlistUid,
    destinationWishlistUid: $destinationWishlistUid,
    wishlistItems: $wishlistItems
  ) {
    destination_wishlist {
      ...WishlistFragment
    }
    source_wishlist {
      ...WishlistFragment
    }
    user_errors {
      ...WishListUserInputErrorFragment
    }
  }
}
```

##### Variables

```json
{
  "sourceWishlistUid": 4,
  "destinationWishlistUid": 4,
  "wishlistItems": [WishlistItemCopyInput]
}
```

##### Response

```json
{
  "data": {
    "copyProductsBetweenWishlists": {
      "destination_wishlist": Wishlist,
      "source_wishlist": Wishlist,
      "user_errors": [WishListUserInputError]
    }
  }
}
```

<HorizontalLine />

### createCompany

Create a company at the request of either a customer or a guest.

**Response:** [`CreateCompanyOutput`](/reference/graphql/saas/types-c-e.md#createcompanyoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyCreateInput!`](/reference/graphql/saas/types-c-e.md#companycreateinput) |  |

#### Example

##### Query

```graphql
mutation createCompany($input: CompanyCreateInput!) {
  createCompany(input: $input) {
    company {
      ...CompanyFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyCreateInput}
```

##### Response

```json
{"data": {"createCompany": {"company": Company}}}
```

<HorizontalLine />

### createCompanyAddress

Create a new company address.

**Response:** [`CompanyAddress`](/reference/graphql/saas/types-c-e.md#companyaddress)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyAddressInput!`](/reference/graphql/saas/types-c-e.md#companyaddressinput) | An input object that defines the company address to create. |

#### Example

##### Query

```graphql
mutation createCompanyAddress($input: CompanyAddressInput!) {
  createCompanyAddress(input: $input) {
    address_type
    city
    company
    company_id
    country_code
    custom_attributes {
      ...AttributeValueInterfaceFragment
    }
    extension_attributes {
      ...CustomerAddressAttributeFragment
    }
    fax
    firstname
    id
    is_default
    lastname
    middlename
    nickname
    postcode
    prefix
    region {
      ...CustomerAddressRegionFragment
    }
    region_id
    street
    suffix
    telephone
    vat_id
  }
}
```

##### Variables

```json
{"input": CompanyAddressInput}
```

##### Response

```json
{
  "data": {
    "createCompanyAddress": {
      "address_type": "BILLING",
      "city": "abc123",
      "company": "abc123",
      "company_id": 4,
      "country_code": "AF",
      "custom_attributes": [AttributeValueInterface],
      "extension_attributes": [CustomerAddressAttribute],
      "fax": "xyz789",
      "firstname": "abc123",
      "id": "4",
      "is_default": false,
      "lastname": "abc123",
      "middlename": "xyz789",
      "nickname": "xyz789",
      "postcode": "abc123",
      "prefix": "abc123",
      "region": CustomerAddressRegion,
      "region_id": 987,
      "street": ["abc123"],
      "suffix": "abc123",
      "telephone": "xyz789",
      "vat_id": "xyz789"
    }
  }
}
```

<HorizontalLine />

### createCompanyRole

Create a new company role.

**Response:** [`CreateCompanyRoleOutput`](/reference/graphql/saas/types-c-e.md#createcompanyroleoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyRoleCreateInput!`](/reference/graphql/saas/types-c-e.md#companyrolecreateinput) |  |

#### Example

##### Query

```graphql
mutation createCompanyRole($input: CompanyRoleCreateInput!) {
  createCompanyRole(input: $input) {
    role {
      ...CompanyRoleFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyRoleCreateInput}
```

##### Response

```json
{"data": {"createCompanyRole": {"role": CompanyRole}}}
```

<HorizontalLine />

### createCompanyTeam

Create a new team for the customer's company within the current company context.

**Response:** [`CreateCompanyTeamOutput`](/reference/graphql/saas/types-c-e.md#createcompanyteamoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyTeamCreateInput!`](/reference/graphql/saas/types-c-e.md#companyteamcreateinput) |  |

#### Example

##### Query

```graphql
mutation createCompanyTeam($input: CompanyTeamCreateInput!) {
  createCompanyTeam(input: $input) {
    team {
      ...CompanyTeamFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyTeamCreateInput}
```

##### Response

```json
{"data": {"createCompanyTeam": {"team": CompanyTeam}}}
```

<HorizontalLine />

### createCompanyUser

Create a new company user at the request of an existing customer.

**Response:** [`CreateCompanyUserOutput`](/reference/graphql/saas/types-c-e.md#createcompanyuseroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyUserCreateInput!`](/reference/graphql/saas/types-c-e.md#companyusercreateinput) |  |

#### Example

##### Query

```graphql
mutation createCompanyUser($input: CompanyUserCreateInput!) {
  createCompanyUser(input: $input) {
    user {
      ...CustomerFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyUserCreateInput}
```

##### Response

```json
{"data": {"createCompanyUser": {"user": Customer}}}
```

<HorizontalLine />

### createCompareList

Create a new compare list. The compare list is saved for logged in customers.

**Response:** [`CompareList`](/reference/graphql/saas/types-c-e.md#comparelist)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreateCompareListInput`](/reference/graphql/saas/types-c-e.md#createcomparelistinput) |  |

#### Example

##### Query

```graphql
mutation createCompareList($input: CreateCompareListInput) {
  createCompareList(input: $input) {
    attributes {
      ...ComparableAttributeFragment
    }
    item_count
    items {
      ...ComparableItemFragment
    }
    uid
  }
}
```

##### Variables

```json
{"input": CreateCompareListInput}
```

##### Response

```json
{
  "data": {
    "createCompareList": {
      "attributes": [ComparableAttribute],
      "item_count": 123,
      "items": [ComparableItem],
      "uid": "4"
    }
  }
}
```

<HorizontalLine />

### createCustomerAddress

Create a billing or shipping address for a customer or guest.

**Response:** [`CustomerAddress`](/reference/graphql/saas/types-c-e.md#customeraddress)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CustomerAddressInput!`](/reference/graphql/saas/types-c-e.md#customeraddressinput) |  |

#### Example

##### Query

```graphql
mutation createCustomerAddress($input: CustomerAddressInput!) {
  createCustomerAddress(input: $input) {
    city
    company
    country_code
    custom_attributesV2 {
      ...AttributeValueInterfaceFragment
    }
    default_billing
    default_shipping
    extension_attributes {
      ...CustomerAddressAttributeFragment
    }
    fax
    firstname
    id
    lastname
    middlename
    postcode
    prefix
    region {
      ...CustomerAddressRegionFragment
    }
    region_id
    street
    suffix
    telephone
    uid
    vat_id
  }
}
```

##### Variables

```json
{"input": CustomerAddressInput}
```

##### Response

```json
{
  "data": {
    "createCustomerAddress": {
      "city": "xyz789",
      "company": "abc123",
      "country_code": "AF",
      "custom_attributesV2": [AttributeValueInterface],
      "default_billing": false,
      "default_shipping": false,
      "extension_attributes": [CustomerAddressAttribute],
      "fax": "abc123",
      "firstname": "xyz789",
      "id": 987,
      "lastname": "abc123",
      "middlename": "abc123",
      "postcode": "xyz789",
      "prefix": "abc123",
      "region": CustomerAddressRegion,
      "region_id": 123,
      "street": ["abc123"],
      "suffix": "xyz789",
      "telephone": "xyz789",
      "uid": "4",
      "vat_id": "xyz789"
    }
  }
}
```

<HorizontalLine />

### createCustomerV2

Create a customer account.

**Response:** [`CustomerOutput`](/reference/graphql/saas/types-c-e.md#customeroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CustomerCreateInput!`](/reference/graphql/saas/types-c-e.md#customercreateinput) | An input object that defines the customer to be created. |

#### Example

##### Query

```graphql
mutation createCustomerV2($input: CustomerCreateInput!) {
  createCustomerV2(input: $input) {
    customer {
      ...CustomerFragment
    }
  }
}
```

##### Variables

```json
{"input": CustomerCreateInput}
```

##### Response

```json
{"data": {"createCustomerV2": {"customer": Customer}}}
```

<HorizontalLine />

### createGiftRegistry

Create a gift registry on behalf of the customer.

**Response:** [`CreateGiftRegistryOutput`](/reference/graphql/saas/types-c-e.md#creategiftregistryoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistry` - [`CreateGiftRegistryInput!`](/reference/graphql/saas/types-c-e.md#creategiftregistryinput) | An input object that defines a new gift registry. |

#### Example

##### Query

```graphql
mutation createGiftRegistry($giftRegistry: CreateGiftRegistryInput!) {
  createGiftRegistry(giftRegistry: $giftRegistry) {
    gift_registry {
      ...GiftRegistryFragment
    }
  }
}
```

##### Variables

```json
{"giftRegistry": CreateGiftRegistryInput}
```

##### Response

```json
{
  "data": {
    "createGiftRegistry": {"gift_registry": GiftRegistry}
  }
}
```

<HorizontalLine />

### createGuestCart

Create a new shopping cart

**Response:** [`CreateGuestCartOutput`](/reference/graphql/saas/types-c-e.md#createguestcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreateGuestCartInput`](/reference/graphql/saas/types-c-e.md#createguestcartinput) |  |

#### Example

##### Query

```graphql
mutation createGuestCart($input: CreateGuestCartInput) {
  createGuestCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": CreateGuestCartInput}
```

##### Response

```json
{"data": {"createGuestCart": {"cart": Cart}}}
```

<HorizontalLine />

### createPaymentLink

Mint a Pay By Link payment link against a guest clone of the cart.

**Response:** [`CreatePaymentLinkOutput`](/reference/graphql/saas/types-c-e.md#createpaymentlinkoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartId` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | Masked id of the cart to mint a payment link for. |
| `recipientEmail` - [`String`](/reference/graphql/saas/types-q-s.md#string) | Optional override for the email the link is sent to; defaults to the cart customer email. |

#### Example

##### Query

```graphql
mutation createPaymentLink(
  $cartId: String!,
  $recipientEmail: String
) {
  createPaymentLink(
    cartId: $cartId,
    recipientEmail: $recipientEmail
  ) {
    expiresAt
    payUrl
    token
  }
}
```

##### Variables

```json
{
  "cartId": "xyz789",
  "recipientEmail": "abc123"
}
```

##### Response

```json
{
  "data": {
    "createPaymentLink": {
      "expiresAt": "xyz789",
      "payUrl": "abc123",
      "token": "abc123"
    }
  }
}
```

<HorizontalLine />

### createPaymentOrder

Creates a payment order for further payment processing

**Response:** [`CreatePaymentOrderOutput`](/reference/graphql/saas/types-c-e.md#createpaymentorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreatePaymentOrderInput!`](/reference/graphql/saas/types-c-e.md#createpaymentorderinput) | Contains payment order details that are used while processing the payment order |

#### Example

##### Query

```graphql
mutation createPaymentOrder($input: CreatePaymentOrderInput!) {
  createPaymentOrder(input: $input) {
    amount
    currency_code
    id
    mp_order_id
    status
  }
}
```

##### Variables

```json
{"input": CreatePaymentOrderInput}
```

##### Response

```json
{
  "data": {
    "createPaymentOrder": {
      "amount": 987.65,
      "currency_code": "abc123",
      "id": "abc123",
      "mp_order_id": "xyz789",
      "status": "xyz789"
    }
  }
}
```

<HorizontalLine />

### createProductReview

Create a product review for the specified product.

**Response:** [`CreateProductReviewOutput!`](/reference/graphql/saas/types-c-e.md#createproductreviewoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreateProductReviewInput!`](/reference/graphql/saas/types-c-e.md#createproductreviewinput) | An input object that contains the details necessary to create a product review. |

#### Example

##### Query

```graphql
mutation createProductReview($input: CreateProductReviewInput!) {
  createProductReview(input: $input) {
    review {
      ...ProductReviewFragment
    }
  }
}
```

##### Variables

```json
{"input": CreateProductReviewInput}
```

##### Response

```json
{
  "data": {
    "createProductReview": {"review": ProductReview}
  }
}
```

<HorizontalLine />

### createPurchaseOrderApprovalRule

Create a purchase order approval rule.

**Response:** [`PurchaseOrderApprovalRule`](/reference/graphql/saas/types-k-p.md#purchaseorderapprovalrule)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PurchaseOrderApprovalRuleInput!`](/reference/graphql/saas/types-k-p.md#purchaseorderapprovalruleinput) |  |

#### Example

##### Query

```graphql
mutation createPurchaseOrderApprovalRule($input: PurchaseOrderApprovalRuleInput!) {
  createPurchaseOrderApprovalRule(input: $input) {
    applies_to_roles {
      ...CompanyRoleFragment
    }
    approver_roles {
      ...CompanyRoleFragment
    }
    condition {
      ...PurchaseOrderApprovalRuleConditionInterfaceFragment
    }
    created_at
    created_by
    description
    name
    status
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": PurchaseOrderApprovalRuleInput}
```

##### Response

```json
{
  "data": {
    "createPurchaseOrderApprovalRule": {
      "applies_to_roles": [CompanyRole],
      "approver_roles": [CompanyRole],
      "condition": PurchaseOrderApprovalRuleConditionInterface,
      "created_at": "xyz789",
      "created_by": "xyz789",
      "description": "abc123",
      "name": "xyz789",
      "status": "ENABLED",
      "uid": "4",
      "updated_at": "xyz789"
    }
  }
}
```

<HorizontalLine />

### createRequisitionList

Create an empty requisition list.

**Response:** [`CreateRequisitionListOutput`](/reference/graphql/saas/types-c-e.md#createrequisitionlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreateRequisitionListInput`](/reference/graphql/saas/types-c-e.md#createrequisitionlistinput) |  |

#### Example

##### Query

```graphql
mutation createRequisitionList($input: CreateRequisitionListInput) {
  createRequisitionList(input: $input) {
    requisition_list {
      ...RequisitionListFragment
    }
  }
}
```

##### Variables

```json
{"input": CreateRequisitionListInput}
```

##### Response

```json
{
  "data": {
    "createRequisitionList": {
      "requisition_list": RequisitionList
    }
  }
}
```

<HorizontalLine />

### createVaultCardPaymentToken

Creates a vault payment token

**Response:** [`CreateVaultCardPaymentTokenOutput`](/reference/graphql/saas/types-c-e.md#createvaultcardpaymenttokenoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreateVaultCardPaymentTokenInput!`](/reference/graphql/saas/types-c-e.md#createvaultcardpaymenttokeninput) | Describe the variables needed to create a vault card payment token |

#### Example

##### Query

```graphql
mutation createVaultCardPaymentToken($input: CreateVaultCardPaymentTokenInput!) {
  createVaultCardPaymentToken(input: $input) {
    payment_source {
      ...PaymentSourceOutputFragment
    }
    vault_token_id
  }
}
```

##### Variables

```json
{"input": CreateVaultCardPaymentTokenInput}
```

##### Response

```json
{
  "data": {
    "createVaultCardPaymentToken": {
      "payment_source": PaymentSourceOutput,
      "vault_token_id": "xyz789"
    }
  }
}
```

<HorizontalLine />

### createVaultCardSetupToken

Creates a vault card setup token

**Response:** [`CreateVaultCardSetupTokenOutput`](/reference/graphql/saas/types-c-e.md#createvaultcardsetuptokenoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreateVaultCardSetupTokenInput!`](/reference/graphql/saas/types-c-e.md#createvaultcardsetuptokeninput) | Describe the variables needed to create a vault card setup token |

#### Example

##### Query

```graphql
mutation createVaultCardSetupToken($input: CreateVaultCardSetupTokenInput!) {
  createVaultCardSetupToken(input: $input) {
    setup_token
  }
}
```

##### Variables

```json
{"input": CreateVaultCardSetupTokenInput}
```

##### Response

```json
{
  "data": {
    "createVaultCardSetupToken": {
      "setup_token": "abc123"
    }
  }
}
```

<HorizontalLine />

### createWishlist

Create a new wish list.

**Response:** [`CreateWishlistOutput`](/reference/graphql/saas/types-c-e.md#createwishlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreateWishlistInput!`](/reference/graphql/saas/types-c-e.md#createwishlistinput) | An input object that defines a new wish list. |

#### Example

##### Query

```graphql
mutation createWishlist($input: CreateWishlistInput!) {
  createWishlist(input: $input) {
    wishlist {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{"input": CreateWishlistInput}
```

##### Response

```json
{"data": {"createWishlist": {"wishlist": Wishlist}}}
```

<HorizontalLine />

### deleteCompanyAddress

Delete a company address.

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the company address to delete. |

#### Example

##### Query

```graphql
mutation deleteCompanyAddress($id: ID!) {
  deleteCompanyAddress(id: $id)
}
```

##### Variables

```json
{"id": "4"}
```

##### Response

```json
{"data": {"deleteCompanyAddress": false}}
```

<HorizontalLine />

### deleteCompanyRole

Delete the specified company role.

**Response:** [`DeleteCompanyRoleOutput`](/reference/graphql/saas/types-c-e.md#deletecompanyroleoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) |  |

#### Example

##### Query

```graphql
mutation deleteCompanyRole($id: ID!) {
  deleteCompanyRole(id: $id) {
    success
  }
}
```

##### Variables

```json
{"id": "4"}
```

##### Response

```json
{"data": {"deleteCompanyRole": {"success": true}}}
```

<HorizontalLine />

### deleteCompanyTeam

Delete the specified company team.

**Response:** [`DeleteCompanyTeamOutput`](/reference/graphql/saas/types-c-e.md#deletecompanyteamoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) |  |

#### Example

##### Query

```graphql
mutation deleteCompanyTeam($id: ID!) {
  deleteCompanyTeam(id: $id) {
    success
  }
}
```

##### Variables

```json
{"id": 4}
```

##### Response

```json
{"data": {"deleteCompanyTeam": {"success": false}}}
```

<HorizontalLine />

### deleteCompanyUserV2

Delete the specified company user.

**Response:** [`DeleteCompanyUserOutput`](/reference/graphql/saas/types-c-e.md#deletecompanyuseroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) |  |

#### Example

##### Query

```graphql
mutation deleteCompanyUserV2($id: ID!) {
  deleteCompanyUserV2(id: $id) {
    success
  }
}
```

##### Variables

```json
{"id": 4}
```

##### Response

```json
{"data": {"deleteCompanyUserV2": {"success": false}}}
```

<HorizontalLine />

### deleteCompareList

Delete the specified compare list.

**Response:** [`DeleteCompareListOutput`](/reference/graphql/saas/types-c-e.md#deletecomparelistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `uid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the compare list to be deleted. |

#### Example

##### Query

```graphql
mutation deleteCompareList($uid: ID!) {
  deleteCompareList(uid: $uid) {
    result
  }
}
```

##### Variables

```json
{"uid": "4"}
```

##### Response

```json
{"data": {"deleteCompareList": {"result": false}}}
```

<HorizontalLine />

### deleteCustomer

Delete customer account

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Example

##### Query

```graphql
mutation deleteCustomer {
  deleteCustomer
}
```

##### Response

```json
{"data": {"deleteCustomer": false}}
```

<HorizontalLine />

### deleteCustomerAddress

*Deprecated*

Use `deleteCustomerAddressV2` instead.

Delete the billing or shipping address of a customer.

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`Int!`](/reference/graphql/saas/types-f-i.md#int) | The ID of the customer address to be deleted. |

#### Example

##### Query

```graphql
mutation deleteCustomerAddress($id: Int!) {
  deleteCustomerAddress(id: $id)
}
```

##### Variables

```json
{"id": 987}
```

##### Response

```json
{"data": {"deleteCustomerAddress": true}}
```

<HorizontalLine />

### deleteCustomerAddressV2

Delete the billing or shipping address of a customer.

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `uid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the customer address to be deleted. |

#### Example

##### Query

```graphql
mutation deleteCustomerAddressV2($uid: ID!) {
  deleteCustomerAddressV2(uid: $uid)
}
```

##### Variables

```json
{"uid": "4"}
```

##### Response

```json
{"data": {"deleteCustomerAddressV2": false}}
```

<HorizontalLine />

### deleteNegotiableQuoteTemplate

Delete a negotiable quote template

**Response:** [`Boolean!`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`DeleteNegotiableQuoteTemplateInput!`](/reference/graphql/saas/types-c-e.md#deletenegotiablequotetemplateinput) | An input object that cancels a negotiable quote template. |

#### Example

##### Query

```graphql
mutation deleteNegotiableQuoteTemplate($input: DeleteNegotiableQuoteTemplateInput!) {
  deleteNegotiableQuoteTemplate(input: $input)
}
```

##### Variables

```json
{"input": DeleteNegotiableQuoteTemplateInput}
```

##### Response

```json
{"data": {"deleteNegotiableQuoteTemplate": true}}
```

<HorizontalLine />

### deleteNegotiableQuotes

Delete a negotiable quote. The negotiable quote will not be displayed on the storefront.

**Response:** [`DeleteNegotiableQuotesOutput`](/reference/graphql/saas/types-c-e.md#deletenegotiablequotesoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`DeleteNegotiableQuotesInput!`](/reference/graphql/saas/types-c-e.md#deletenegotiablequotesinput) | An input object that deletes a negotiable quote. |

#### Example

##### Query

```graphql
mutation deleteNegotiableQuotes($input: DeleteNegotiableQuotesInput!) {
  deleteNegotiableQuotes(input: $input) {
    negotiable_quotes {
      ...NegotiableQuotesOutputFragment
    }
    operation_results {
      ... on NegotiableQuoteUidOperationSuccess {
        ...NegotiableQuoteUidOperationSuccessFragment
      }
      ... on DeleteNegotiableQuoteOperationFailure {
        ...DeleteNegotiableQuoteOperationFailureFragment
      }
    }
    result_status
  }
}
```

##### Variables

```json
{"input": DeleteNegotiableQuotesInput}
```

##### Response

```json
{
  "data": {
    "deleteNegotiableQuotes": {
      "negotiable_quotes": NegotiableQuotesOutput,
      "operation_results": [
        NegotiableQuoteUidOperationSuccess
      ],
      "result_status": "SUCCESS"
    }
  }
}
```

<HorizontalLine />

### deletePaymentToken

Delete a customer's payment token.

**Response:** [`DeletePaymentTokenOutput`](/reference/graphql/saas/types-c-e.md#deletepaymenttokenoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `public_hash` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The reusable payment token securely stored in the vault. |

#### Example

##### Query

```graphql
mutation deletePaymentToken($public_hash: String!) {
  deletePaymentToken(public_hash: $public_hash) {
    customerPaymentTokens {
      ...CustomerPaymentTokensFragment
    }
    result
  }
}
```

##### Variables

```json
{"public_hash": "xyz789"}
```

##### Response

```json
{
  "data": {
    "deletePaymentToken": {
      "customerPaymentTokens": CustomerPaymentTokens,
      "result": false
    }
  }
}
```

<HorizontalLine />

### deletePurchaseOrderApprovalRule

Delete existing purchase order approval rules.

**Response:** [`DeletePurchaseOrderApprovalRuleOutput`](/reference/graphql/saas/types-c-e.md#deletepurchaseorderapprovalruleoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`DeletePurchaseOrderApprovalRuleInput!`](/reference/graphql/saas/types-c-e.md#deletepurchaseorderapprovalruleinput) |  |

#### Example

##### Query

```graphql
mutation deletePurchaseOrderApprovalRule($input: DeletePurchaseOrderApprovalRuleInput!) {
  deletePurchaseOrderApprovalRule(input: $input) {
    errors {
      ...DeletePurchaseOrderApprovalRuleErrorFragment
    }
  }
}
```

##### Variables

```json
{"input": DeletePurchaseOrderApprovalRuleInput}
```

##### Response

```json
{
  "data": {
    "deletePurchaseOrderApprovalRule": {
      "errors": [DeletePurchaseOrderApprovalRuleError]
    }
  }
}
```

<HorizontalLine />

### deleteRequisitionList

Delete a requisition list.

**Response:** [`DeleteRequisitionListOutput`](/reference/graphql/saas/types-c-e.md#deleterequisitionlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `requisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the requisition list. |

#### Example

##### Query

```graphql
mutation deleteRequisitionList($requisitionListUid: ID!) {
  deleteRequisitionList(requisitionListUid: $requisitionListUid) {
    requisition_lists {
      ...RequisitionListsFragment
    }
    status
  }
}
```

##### Variables

```json
{"requisitionListUid": "4"}
```

##### Response

```json
{
  "data": {
    "deleteRequisitionList": {
      "requisition_lists": RequisitionLists,
      "status": true
    }
  }
}
```

<HorizontalLine />

### deleteRequisitionListItems

Delete items from a requisition list.

**Response:** [`DeleteRequisitionListItemsOutput`](/reference/graphql/saas/types-c-e.md#deleterequisitionlistitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `requisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the requisition list. |
| `requisitionListItemUids` - [`[ID!]!`](/reference/graphql/saas/types-f-i.md#id) | An array of UIDs representing products to be removed from the requisition list. |

#### Example

##### Query

```graphql
mutation deleteRequisitionListItems(
  $requisitionListUid: ID!,
  $requisitionListItemUids: [ID!]!
) {
  deleteRequisitionListItems(
    requisitionListUid: $requisitionListUid,
    requisitionListItemUids: $requisitionListItemUids
  ) {
    requisition_list {
      ...RequisitionListFragment
    }
  }
}
```

##### Variables

```json
{
  "requisitionListUid": 4,
  "requisitionListItemUids": ["4"]
}
```

##### Response

```json
{
  "data": {
    "deleteRequisitionListItems": {
      "requisition_list": RequisitionList
    }
  }
}
```

<HorizontalLine />

### deleteWishlist

Delete the specified wish list. You cannot delete the customer's default (first) wish list.

**Response:** [`DeleteWishlistOutput`](/reference/graphql/saas/types-c-e.md#deletewishlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `wishlistId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the wish list to delete. |

#### Example

##### Query

```graphql
mutation deleteWishlist($wishlistId: ID!) {
  deleteWishlist(wishlistId: $wishlistId) {
    status
    wishlists {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{"wishlistId": "4"}
```

##### Response

```json
{
  "data": {
    "deleteWishlist": {
      "status": true,
      "wishlists": [Wishlist]
    }
  }
}
```

<HorizontalLine />

### duplicateNegotiableQuote

Negotiable Quote resulting from duplication operation.

**Response:** [`DuplicateNegotiableQuoteOutput`](/reference/graphql/saas/types-c-e.md#duplicatenegotiablequoteoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`DuplicateNegotiableQuoteInput!`](/reference/graphql/saas/types-c-e.md#duplicatenegotiablequoteinput) | An input object that defines ID of the quote to be duplicated. |

#### Example

##### Query

```graphql
mutation duplicateNegotiableQuote($input: DuplicateNegotiableQuoteInput!) {
  duplicateNegotiableQuote(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": DuplicateNegotiableQuoteInput}
```

##### Response

```json
{
  "data": {
    "duplicateNegotiableQuote": {"quote": NegotiableQuote}
  }
}
```

<HorizontalLine />

### estimateShippingMethods

Estimate shipping method(s) for cart based on address

**Response:** [`[AvailableShippingMethod]`](/reference/graphql/saas/types-a-b.md#availableshippingmethod)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`EstimateTotalsInput!`](/reference/graphql/saas/types-c-e.md#estimatetotalsinput) | An input object that specifies details for estimation of available shipping methods |

#### Example

##### Query

```graphql
mutation estimateShippingMethods($input: EstimateTotalsInput!) {
  estimateShippingMethods(input: $input) {
    additional_data {
      ...ShippingAdditionalDataFragment
    }
    amount {
      ...MoneyFragment
    }
    available
    carrier_code
    carrier_title
    error_message
    method_code
    method_title
    price_excl_tax {
      ...MoneyFragment
    }
    price_incl_tax {
      ...MoneyFragment
    }
  }
}
```

##### Variables

```json
{"input": EstimateTotalsInput}
```

##### Response

```json
{
  "data": {
    "estimateShippingMethods": [
      {
        "additional_data": [ShippingAdditionalData],
        "amount": Money,
        "available": false,
        "carrier_code": "abc123",
        "carrier_title": "abc123",
        "error_message": "xyz789",
        "method_code": "abc123",
        "method_title": "abc123",
        "price_excl_tax": Money,
        "price_incl_tax": Money
      }
    ]
  }
}
```

<HorizontalLine />

### estimateTotals

Estimate totals for cart based on the address

**Response:** [`EstimateTotalsOutput!`](/reference/graphql/saas/types-c-e.md#estimatetotalsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`EstimateTotalsInput!`](/reference/graphql/saas/types-c-e.md#estimatetotalsinput) | An input object that specifies details for cart totals estimation |

#### Example

##### Query

```graphql
mutation estimateTotals($input: EstimateTotalsInput!) {
  estimateTotals(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": EstimateTotalsInput}
```

##### Response

```json
{"data": {"estimateTotals": {"cart": Cart}}}
```

<HorizontalLine />

### exchangeExternalCustomerToken

Generate a token for specified customer.

**Response:** [`ExchangeExternalCustomerTokenOutput`](/reference/graphql/saas/types-c-e.md#exchangeexternalcustomertokenoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ExchangeExternalCustomerTokenInput`](/reference/graphql/saas/types-c-e.md#exchangeexternalcustomertokeninput) | Contains details about external customer. |

#### Example

##### Query

```graphql
mutation exchangeExternalCustomerToken($input: ExchangeExternalCustomerTokenInput) {
  exchangeExternalCustomerToken(input: $input) {
    customer {
      ...CustomerFragment
    }
    token
  }
}
```

##### Variables

```json
{"input": ExchangeExternalCustomerTokenInput}
```

##### Response

```json
{
  "data": {
    "exchangeExternalCustomerToken": {
      "customer": Customer,
      "token": "xyz789"
    }
  }
}
```

<HorizontalLine />

### exchangeOtpForCustomerToken

Exchange one time login code for customer token.

**Response:** [`CustomerToken`](/reference/graphql/saas/types-c-e.md#customertoken)

#### Arguments

| Name | Description |
|------|-------------|
| `email` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's email address. |
| `otp` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's OTP. |

#### Example

##### Query

```graphql
mutation exchangeOtpForCustomerToken(
  $email: String!,
  $otp: String!
) {
  exchangeOtpForCustomerToken(
    email: $email,
    otp: $otp
  ) {
    token
  }
}
```

##### Variables

```json
{
  "email": "abc123",
  "otp": "xyz789"
}
```

##### Response

```json
{
  "data": {
    "exchangeOtpForCustomerToken": {
      "token": "abc123"
    }
  }
}
```

<HorizontalLine />

### finishUpload

**Response:** [`finishUploadOutput`](/reference/graphql/saas/types-f-i.md#finishuploadoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`finishUploadInput!`](/reference/graphql/saas/types-f-i.md#finishuploadinput) |  |

#### Example

##### Query

```graphql
mutation finishUpload($input: finishUploadInput!) {
  finishUpload(input: $input) {
    key
    message
    success
  }
}
```

##### Variables

```json
{"input": finishUploadInput}
```

##### Response

```json
{
  "data": {
    "finishUpload": {
      "key": "abc123",
      "message": "xyz789",
      "success": true
    }
  }
}
```

<HorizontalLine />

### generateCustomerToken

Generate a token for specified customer.

**Response:** [`CustomerToken`](/reference/graphql/saas/types-c-e.md#customertoken)

#### Arguments

| Name | Description |
|------|-------------|
| `email` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's email address. |
| `password` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's password. |

#### Example

##### Query

```graphql
mutation generateCustomerToken(
  $email: String!,
  $password: String!
) {
  generateCustomerToken(
    email: $email,
    password: $password
  ) {
    token
  }
}
```

##### Variables

```json
{
  "email": "abc123",
  "password": "xyz789"
}
```

##### Response

```json
{
  "data": {
    "generateCustomerToken": {
      "token": "xyz789"
    }
  }
}
```

<HorizontalLine />

### generateCustomerTokenAsAdmin

Request a customer token so that an administrator can perform remote shopping assistance.

**Response:** [`GenerateCustomerTokenAsAdminOutput`](/reference/graphql/saas/types-f-i.md#generatecustomertokenasadminoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`GenerateCustomerTokenAsAdminInput!`](/reference/graphql/saas/types-f-i.md#generatecustomertokenasadmininput) | An input object that defines the customer email address. |

#### Example

##### Query

```graphql
mutation generateCustomerTokenAsAdmin($input: GenerateCustomerTokenAsAdminInput!) {
  generateCustomerTokenAsAdmin(input: $input) {
    customer_token
  }
}
```

##### Variables

```json
{"input": GenerateCustomerTokenAsAdminInput}
```

##### Response

```json
{
  "data": {
    "generateCustomerTokenAsAdmin": {
      "customer_token": "xyz789"
    }
  }
}
```

<HorizontalLine />

### generateNegotiableQuoteFromTemplate

Generate a negotiable quote from an accept quote template.

**Response:** [`GenerateNegotiableQuoteFromTemplateOutput`](/reference/graphql/saas/types-f-i.md#generatenegotiablequotefromtemplateoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`GenerateNegotiableQuoteFromTemplateInput!`](/reference/graphql/saas/types-f-i.md#generatenegotiablequotefromtemplateinput) | An input object that contains the data to generate a negotiable quote from quote template. |

#### Example

##### Query

```graphql
mutation generateNegotiableQuoteFromTemplate($input: GenerateNegotiableQuoteFromTemplateInput!) {
  generateNegotiableQuoteFromTemplate(input: $input) {
    negotiable_quote_uid
  }
}
```

##### Variables

```json
{"input": GenerateNegotiableQuoteFromTemplateInput}
```

##### Response

```json
{"data": {"generateNegotiableQuoteFromTemplate": {"negotiable_quote_uid": 4}}}
```

<HorizontalLine />

### importSharedRequisitionList

Import a shared requisition list into the current customer account.

**Response:** [`ImportSharedRequisitionListOutput`](/reference/graphql/saas/types-f-i.md#importsharedrequisitionlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `token` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The token for the shared requisition list. |

#### Example

##### Query

```graphql
mutation importSharedRequisitionList($token: String!) {
  importSharedRequisitionList(token: $token) {
    requisition_list {
      ...RequisitionListFragment
    }
    user_errors {
      ...ShareRequisitionListUserErrorFragment
    }
  }
}
```

##### Variables

```json
{"token": "xyz789"}
```

##### Response

```json
{
  "data": {
    "importSharedRequisitionList": {
      "requisition_list": RequisitionList,
      "user_errors": [ShareRequisitionListUserError]
    }
  }
}
```

<HorizontalLine />

### initiateUpload

**Response:** [`initiateUploadOutput`](/reference/graphql/saas/types-f-i.md#initiateuploadoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`initiateUploadInput!`](/reference/graphql/saas/types-f-i.md#initiateuploadinput) |  |

#### Example

##### Query

```graphql
mutation initiateUpload($input: initiateUploadInput!) {
  initiateUpload(input: $input) {
    expires_at
    key
    upload_url
  }
}
```

##### Variables

```json
{"input": initiateUploadInput}
```

##### Response

```json
{
  "data": {
    "initiateUpload": {
      "expires_at": "abc123",
      "key": "abc123",
      "upload_url": "xyz789"
    }
  }
}
```

<HorizontalLine />

### issueOauthAuthorizationCode

Issue an OAuth 2.0 authorization code for the signed-in customer and return the redirect URL back to the client

**Response:** [`IssueOauthAuthorizationCodeOutput`](/reference/graphql/saas/types-f-i.md#issueoauthauthorizationcodeoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`IssueOauthAuthorizationCodeInput!`](/reference/graphql/saas/types-f-i.md#issueoauthauthorizationcodeinput) |  |

#### Example

##### Query

```graphql
mutation issueOauthAuthorizationCode($input: IssueOauthAuthorizationCodeInput!) {
  issueOauthAuthorizationCode(input: $input) {
    redirect_url
  }
}
```

##### Variables

```json
{"input": IssueOauthAuthorizationCodeInput}
```

##### Response

```json
{
  "data": {
    "issueOauthAuthorizationCode": {
      "redirect_url": "xyz789"
    }
  }
}
```

<HorizontalLine />

### mergeCarts

Transfer the contents of a guest cart into the cart of a logged-in customer.

**Response:** [`Cart!`](/reference/graphql/saas/types-c-e.md#cart)

#### Arguments

| Name | Description |
|------|-------------|
| `source_cart_id` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The guest's cart ID before they login. |
| `destination_cart_id` - [`String`](/reference/graphql/saas/types-q-s.md#string) | The cart ID after the guest logs in. |

#### Example

##### Query

```graphql
mutation mergeCarts(
  $source_cart_id: String!,
  $destination_cart_id: String
) {
  mergeCarts(
    source_cart_id: $source_cart_id,
    destination_cart_id: $destination_cart_id
  ) {
    applied_coupons {
      ...AppliedCouponFragment
    }
    applied_gift_cards {
      ...AppliedGiftCardFragment
    }
    applied_reward_points {
      ...RewardPointsAmountFragment
    }
    applied_store_credit {
      ...AppliedStoreCreditFragment
    }
    available_free_gifts {
      ...AvailableFreeGiftFragment
    }
    available_gift_wrappings {
      ...GiftWrappingFragment
    }
    available_payment_methods {
      ...AvailablePaymentMethodFragment
    }
    billing_address {
      ...BillingCartAddressFragment
    }
    custom_attributes {
      ...CustomAttributeFragment
    }
    email
    gift_message {
      ...GiftMessageFragment
    }
    gift_receipt_included
    gift_wrapping {
      ...GiftWrappingFragment
    }
    has_available_free_gifts
    id
    is_virtual
    itemsV2 {
      ...CartItemsFragment
    }
    prices {
      ...CartPricesFragment
    }
    printed_card_included
    rules {
      ...CartRuleStorefrontFragment
    }
    selected_payment_method {
      ...SelectedPaymentMethodFragment
    }
    shipping_addresses {
      ...ShippingCartAddressFragment
    }
    total_quantity
  }
}
```

##### Variables

```json
{
  "source_cart_id": "abc123",
  "destination_cart_id": "xyz789"
}
```

##### Response

```json
{
  "data": {
    "mergeCarts": {
      "applied_coupons": [AppliedCoupon],
      "applied_gift_cards": [AppliedGiftCard],
      "applied_reward_points": RewardPointsAmount,
      "applied_store_credit": AppliedStoreCredit,
      "available_free_gifts": [AvailableFreeGift],
      "available_gift_wrappings": [GiftWrapping],
      "available_payment_methods": [
        AvailablePaymentMethod
      ],
      "billing_address": BillingCartAddress,
      "custom_attributes": [CustomAttribute],
      "email": "xyz789",
      "gift_message": GiftMessage,
      "gift_receipt_included": false,
      "gift_wrapping": GiftWrapping,
      "has_available_free_gifts": true,
      "id": "4",
      "is_virtual": true,
      "itemsV2": CartItems,
      "prices": CartPrices,
      "printed_card_included": true,
      "rules": [CartRuleStorefront],
      "selected_payment_method": SelectedPaymentMethod,
      "shipping_addresses": [ShippingCartAddress],
      "total_quantity": 123.45
    }
  }
}
```

<HorizontalLine />

### moveCartItemsToGiftRegistry

Move all items from the cart to a gift registry.

**Response:** [`MoveCartItemsToGiftRegistryOutput`](/reference/graphql/saas/types-k-p.md#movecartitemstogiftregistryoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the cart containing items to be moved to a gift registry. |
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the target gift registry. |

#### Example

##### Query

```graphql
mutation moveCartItemsToGiftRegistry(
  $cartUid: ID!,
  $giftRegistryUid: ID!
) {
  moveCartItemsToGiftRegistry(
    cartUid: $cartUid,
    giftRegistryUid: $giftRegistryUid
  ) {
    gift_registry {
      ...GiftRegistryFragment
    }
    status
    user_errors {
      ...GiftRegistryItemsUserErrorFragment
    }
  }
}
```

##### Variables

```json
{
  "cartUid": "4",
  "giftRegistryUid": "4"
}
```

##### Response

```json
{
  "data": {
    "moveCartItemsToGiftRegistry": {
      "gift_registry": GiftRegistry,
      "status": true,
      "user_errors": [GiftRegistryItemsUserError]
    }
  }
}
```

<HorizontalLine />

### moveItemsBetweenRequisitionLists

Move Items from one requisition list to another.

**Response:** [`MoveItemsBetweenRequisitionListsOutput`](/reference/graphql/saas/types-k-p.md#moveitemsbetweenrequisitionlistsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `sourceRequisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the source requisition list. |
| `destinationRequisitionListUid` - [`ID`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the destination requisition list. If null, a new requisition list will be created. |
| `requisitionListItem` - [`MoveItemsBetweenRequisitionListsInput`](/reference/graphql/saas/types-k-p.md#moveitemsbetweenrequisitionlistsinput) | The list of products to move. |

#### Example

##### Query

```graphql
mutation moveItemsBetweenRequisitionLists(
  $sourceRequisitionListUid: ID!,
  $destinationRequisitionListUid: ID,
  $requisitionListItem: MoveItemsBetweenRequisitionListsInput
) {
  moveItemsBetweenRequisitionLists(
    sourceRequisitionListUid: $sourceRequisitionListUid,
    destinationRequisitionListUid: $destinationRequisitionListUid,
    requisitionListItem: $requisitionListItem
  ) {
    destination_requisition_list {
      ...RequisitionListFragment
    }
    source_requisition_list {
      ...RequisitionListFragment
    }
  }
}
```

##### Variables

```json
{
  "sourceRequisitionListUid": 4,
  "destinationRequisitionListUid": "4",
  "requisitionListItem": MoveItemsBetweenRequisitionListsInput
}
```

##### Response

```json
{
  "data": {
    "moveItemsBetweenRequisitionLists": {
      "destination_requisition_list": RequisitionList,
      "source_requisition_list": RequisitionList
    }
  }
}
```

<HorizontalLine />

### moveLineItemToRequisitionList

Move negotiable quote item to requisition list.

**Response:** [`MoveLineItemToRequisitionListOutput`](/reference/graphql/saas/types-k-p.md#movelineitemtorequisitionlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`MoveLineItemToRequisitionListInput!`](/reference/graphql/saas/types-k-p.md#movelineitemtorequisitionlistinput) | An input object that defines the quote item and requisition list moved to. |

#### Example

##### Query

```graphql
mutation moveLineItemToRequisitionList($input: MoveLineItemToRequisitionListInput!) {
  moveLineItemToRequisitionList(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": MoveLineItemToRequisitionListInput}
```

##### Response

```json
{
  "data": {
    "moveLineItemToRequisitionList": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### moveProductsBetweenWishlists

Move products from one wish list to another.

**Response:** [`MoveProductsBetweenWishlistsOutput`](/reference/graphql/saas/types-k-p.md#moveproductsbetweenwishlistsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `sourceWishlistUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the original wish list. |
| `destinationWishlistUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the target wish list. |
| `wishlistItems` - [`[WishlistItemMoveInput!]!`](/reference/graphql/saas/types-t-z.md#wishlistitemmoveinput) | An array of items to move. |

#### Example

##### Query

```graphql
mutation moveProductsBetweenWishlists(
  $sourceWishlistUid: ID!,
  $destinationWishlistUid: ID!,
  $wishlistItems: [WishlistItemMoveInput!]!
) {
  moveProductsBetweenWishlists(
    sourceWishlistUid: $sourceWishlistUid,
    destinationWishlistUid: $destinationWishlistUid,
    wishlistItems: $wishlistItems
  ) {
    destination_wishlist {
      ...WishlistFragment
    }
    source_wishlist {
      ...WishlistFragment
    }
    user_errors {
      ...WishListUserInputErrorFragment
    }
  }
}
```

##### Variables

```json
{
  "sourceWishlistUid": 4,
  "destinationWishlistUid": "4",
  "wishlistItems": [WishlistItemMoveInput]
}
```

##### Response

```json
{
  "data": {
    "moveProductsBetweenWishlists": {
      "destination_wishlist": Wishlist,
      "source_wishlist": Wishlist,
      "user_errors": [WishListUserInputError]
    }
  }
}
```

<HorizontalLine />

### openNegotiableQuoteTemplate

Open an existing negotiable quote template.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`OpenNegotiableQuoteTemplateInput!`](/reference/graphql/saas/types-k-p.md#opennegotiablequotetemplateinput) | An input object that contains the data to open a negotiable quote template. |

#### Example

##### Query

```graphql
mutation openNegotiableQuoteTemplate($input: OpenNegotiableQuoteTemplateInput!) {
  openNegotiableQuoteTemplate(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": OpenNegotiableQuoteTemplateInput}
```

##### Response

```json
{
  "data": {
    "openNegotiableQuoteTemplate": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "abc123",
      "created_by": "abc123",
      "expiration_date": "xyz789",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": false,
      "is_virtual": false,
      "items": [CartItemInterface],
      "max_order_commitment": 987,
      "min_order_commitment": 123,
      "name": "xyz789",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "xyz789",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "xyz789",
      "template_id": 4,
      "total_quantity": 987.65,
      "uid": "4",
      "updated_at": "xyz789"
    }
  }
}
```

<HorizontalLine />

### placeNegotiableQuoteOrder

*Deprecated*

Use placeNegotiableQuoteOrderV2 instead.

Convert a negotiable quote into an order.

**Response:** [`PlaceNegotiableQuoteOrderOutput`](/reference/graphql/saas/types-k-p.md#placenegotiablequoteorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PlaceNegotiableQuoteOrderInput!`](/reference/graphql/saas/types-k-p.md#placenegotiablequoteorderinput) | An input object that specifies the negotiable quote. |

#### Example

##### Query

```graphql
mutation placeNegotiableQuoteOrder($input: PlaceNegotiableQuoteOrderInput!) {
  placeNegotiableQuoteOrder(input: $input) {
    order {
      ...OrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PlaceNegotiableQuoteOrderInput}
```

##### Response

```json
{"data": {"placeNegotiableQuoteOrder": {"order": Order}}}
```

<HorizontalLine />

### placeNegotiableQuoteOrderV2

Convert a negotiable quote into an order.

**Response:** [`PlaceNegotiableQuoteOrderOutputV2`](/reference/graphql/saas/types-k-p.md#placenegotiablequoteorderoutputv2)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PlaceNegotiableQuoteOrderInput!`](/reference/graphql/saas/types-k-p.md#placenegotiablequoteorderinput) | An input object that specifies the negotiable quote. |

#### Example

##### Query

```graphql
mutation placeNegotiableQuoteOrderV2($input: PlaceNegotiableQuoteOrderInput!) {
  placeNegotiableQuoteOrderV2(input: $input) {
    errors {
      ...PlaceOrderErrorFragment
    }
    order {
      ...CustomerOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PlaceNegotiableQuoteOrderInput}
```

##### Response

```json
{
  "data": {
    "placeNegotiableQuoteOrderV2": {
      "errors": [PlaceOrderError],
      "order": CustomerOrder
    }
  }
}
```

<HorizontalLine />

### placeOrder

Convert the quote into an order.

**Response:** [`PlaceOrderOutput`](/reference/graphql/saas/types-k-p.md#placeorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PlaceOrderInput`](/reference/graphql/saas/types-k-p.md#placeorderinput) | An input object that defines the shopper's cart ID. |

#### Example

##### Query

```graphql
mutation placeOrder($input: PlaceOrderInput) {
  placeOrder(input: $input) {
    errors {
      ...PlaceOrderErrorFragment
    }
    orderV2 {
      ...CustomerOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PlaceOrderInput}
```

##### Response

```json
{
  "data": {
    "placeOrder": {
      "errors": [PlaceOrderError],
      "orderV2": CustomerOrder
    }
  }
}
```

<HorizontalLine />

### placeOrderForPurchaseOrder

Convert the purchase order into an order.

**Response:** [`PlaceOrderForPurchaseOrderOutput`](/reference/graphql/saas/types-k-p.md#placeorderforpurchaseorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PlaceOrderForPurchaseOrderInput!`](/reference/graphql/saas/types-k-p.md#placeorderforpurchaseorderinput) |  |

#### Example

##### Query

```graphql
mutation placeOrderForPurchaseOrder($input: PlaceOrderForPurchaseOrderInput!) {
  placeOrderForPurchaseOrder(input: $input) {
    order {
      ...CustomerOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PlaceOrderForPurchaseOrderInput}
```

##### Response

```json
{
  "data": {
    "placeOrderForPurchaseOrder": {"order": CustomerOrder}
  }
}
```

<HorizontalLine />

### placePurchaseOrder

Place a purchase order.

**Response:** [`PlacePurchaseOrderOutput`](/reference/graphql/saas/types-k-p.md#placepurchaseorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PlacePurchaseOrderInput!`](/reference/graphql/saas/types-k-p.md#placepurchaseorderinput) |  |

#### Example

##### Query

```graphql
mutation placePurchaseOrder($input: PlacePurchaseOrderInput!) {
  placePurchaseOrder(input: $input) {
    purchase_order {
      ...PurchaseOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PlacePurchaseOrderInput}
```

##### Response

```json
{
  "data": {
    "placePurchaseOrder": {
      "purchase_order": PurchaseOrder
    }
  }
}
```

<HorizontalLine />

### redeemGiftCardBalanceAsStoreCredit

Redeem a gift card for store credit.

**Response:** [`GiftCardAccount`](/reference/graphql/saas/types-f-i.md#giftcardaccount)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`GiftCardAccountInput!`](/reference/graphql/saas/types-f-i.md#giftcardaccountinput) | An input object that specifies the gift card code to redeem. |

#### Example

##### Query

```graphql
mutation redeemGiftCardBalanceAsStoreCredit($input: GiftCardAccountInput!) {
  redeemGiftCardBalanceAsStoreCredit(input: $input) {
    balance {
      ...MoneyFragment
    }
    code
    expiration_date
  }
}
```

##### Variables

```json
{"input": GiftCardAccountInput}
```

##### Response

```json
{
  "data": {
    "redeemGiftCardBalanceAsStoreCredit": {
      "balance": Money,
      "code": "xyz789",
      "expiration_date": "xyz789"
    }
  }
}
```

<HorizontalLine />

### rejectPurchaseOrders

Reject purchase orders.

**Response:** [`PurchaseOrdersActionOutput`](/reference/graphql/saas/types-k-p.md#purchaseordersactionoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`PurchaseOrdersActionInput!`](/reference/graphql/saas/types-k-p.md#purchaseordersactioninput) |  |

#### Example

##### Query

```graphql
mutation rejectPurchaseOrders($input: PurchaseOrdersActionInput!) {
  rejectPurchaseOrders(input: $input) {
    errors {
      ...PurchaseOrderActionErrorFragment
    }
    purchase_orders {
      ...PurchaseOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": PurchaseOrdersActionInput}
```

##### Response

```json
{
  "data": {
    "rejectPurchaseOrders": {
      "errors": [PurchaseOrderActionError],
      "purchase_orders": [PurchaseOrder]
    }
  }
}
```

<HorizontalLine />

### removeCouponFromCart

Remove a previously-applied coupon from the cart. The cart must contain at least one item in order to remove the coupon.

**Response:** [`RemoveCouponFromCartOutput`](/reference/graphql/saas/types-q-s.md#removecouponfromcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveCouponFromCartInput`](/reference/graphql/saas/types-q-s.md#removecouponfromcartinput) | An input object that defines which coupon code to remove from the cart. |

#### Example

##### Query

```graphql
mutation removeCouponFromCart($input: RemoveCouponFromCartInput) {
  removeCouponFromCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": RemoveCouponFromCartInput}
```

##### Response

```json
{"data": {"removeCouponFromCart": {"cart": Cart}}}
```

<HorizontalLine />

### removeCouponsFromCart

Remove a previously-applied coupon from the cart. The cart must contain at least one item in order to remove the coupon.

**Response:** [`RemoveCouponFromCartOutput`](/reference/graphql/saas/types-q-s.md#removecouponfromcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveCouponsFromCartInput`](/reference/graphql/saas/types-q-s.md#removecouponsfromcartinput) | An input object that defines which coupon code to remove from the cart. |

#### Example

##### Query

```graphql
mutation removeCouponsFromCart($input: RemoveCouponsFromCartInput) {
  removeCouponsFromCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": RemoveCouponsFromCartInput}
```

##### Response

```json
{"data": {"removeCouponsFromCart": {"cart": Cart}}}
```

<HorizontalLine />

### removeGiftCardFromCart

Removes a gift card from the cart.

**Response:** [`RemoveGiftCardFromCartOutput`](/reference/graphql/saas/types-q-s.md#removegiftcardfromcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveGiftCardFromCartInput`](/reference/graphql/saas/types-q-s.md#removegiftcardfromcartinput) | An input object that specifies which gift card code to remove from the cart. |

#### Example

##### Query

```graphql
mutation removeGiftCardFromCart($input: RemoveGiftCardFromCartInput) {
  removeGiftCardFromCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": RemoveGiftCardFromCartInput}
```

##### Response

```json
{"data": {"removeGiftCardFromCart": {"cart": Cart}}}
```

<HorizontalLine />

### removeGiftRegistry

Delete the specified gift registry.

**Response:** [`RemoveGiftRegistryOutput`](/reference/graphql/saas/types-q-s.md#removegiftregistryoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the gift registry to delete. |

#### Example

##### Query

```graphql
mutation removeGiftRegistry($giftRegistryUid: ID!) {
  removeGiftRegistry(giftRegistryUid: $giftRegistryUid) {
    success
  }
}
```

##### Variables

```json
{"giftRegistryUid": 4}
```

##### Response

```json
{"data": {"removeGiftRegistry": {"success": true}}}
```

<HorizontalLine />

### removeGiftRegistryItems

Delete the specified items from a gift registry.

**Response:** [`RemoveGiftRegistryItemsOutput`](/reference/graphql/saas/types-q-s.md#removegiftregistryitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the gift registry. |
| `itemsUid` - [`[ID!]!`](/reference/graphql/saas/types-f-i.md#id) | An array of item IDs to remove from the gift registry. |

#### Example

##### Query

```graphql
mutation removeGiftRegistryItems(
  $giftRegistryUid: ID!,
  $itemsUid: [ID!]!
) {
  removeGiftRegistryItems(
    giftRegistryUid: $giftRegistryUid,
    itemsUid: $itemsUid
  ) {
    gift_registry {
      ...GiftRegistryFragment
    }
  }
}
```

##### Variables

```json
{"giftRegistryUid": 4, "itemsUid": ["4"]}
```

##### Response

```json
{
  "data": {
    "removeGiftRegistryItems": {
      "gift_registry": GiftRegistry
    }
  }
}
```

<HorizontalLine />

### removeGiftRegistryRegistrants

Removes registrants from a gift registry.

**Response:** [`RemoveGiftRegistryRegistrantsOutput`](/reference/graphql/saas/types-q-s.md#removegiftregistryregistrantsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the gift registry. |
| `registrantsUid` - [`[ID!]!`](/reference/graphql/saas/types-f-i.md#id) | An array of registrant IDs to remove. |

#### Example

##### Query

```graphql
mutation removeGiftRegistryRegistrants(
  $giftRegistryUid: ID!,
  $registrantsUid: [ID!]!
) {
  removeGiftRegistryRegistrants(
    giftRegistryUid: $giftRegistryUid,
    registrantsUid: $registrantsUid
  ) {
    gift_registry {
      ...GiftRegistryFragment
    }
  }
}
```

##### Variables

```json
{
  "giftRegistryUid": "4",
  "registrantsUid": ["4"]
}
```

##### Response

```json
{
  "data": {
    "removeGiftRegistryRegistrants": {
      "gift_registry": GiftRegistry
    }
  }
}
```

<HorizontalLine />

### removeItemFromCart

Delete the entire quantity of a specified item from the cart. If you remove all items from the cart, the cart continues to exist.

**Response:** [`RemoveItemFromCartOutput`](/reference/graphql/saas/types-q-s.md#removeitemfromcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveItemFromCartInput`](/reference/graphql/saas/types-q-s.md#removeitemfromcartinput) | An input object that defines which products to remove from the cart. |

#### Example

##### Query

```graphql
mutation removeItemFromCart($input: RemoveItemFromCartInput) {
  removeItemFromCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": RemoveItemFromCartInput}
```

##### Response

```json
{"data": {"removeItemFromCart": {"cart": Cart}}}
```

<HorizontalLine />

### removeNegotiableQuoteItems

Remove one or more products from a negotiable quote.

**Response:** [`RemoveNegotiableQuoteItemsOutput`](/reference/graphql/saas/types-q-s.md#removenegotiablequoteitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveNegotiableQuoteItemsInput!`](/reference/graphql/saas/types-q-s.md#removenegotiablequoteitemsinput) | An input object that removes one or more items from a negotiable quote. |

#### Example

##### Query

```graphql
mutation removeNegotiableQuoteItems($input: RemoveNegotiableQuoteItemsInput!) {
  removeNegotiableQuoteItems(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": RemoveNegotiableQuoteItemsInput}
```

##### Response

```json
{
  "data": {
    "removeNegotiableQuoteItems": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### removeNegotiableQuoteTemplateItems

Remove one or more products from a negotiable quote template.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveNegotiableQuoteTemplateItemsInput!`](/reference/graphql/saas/types-q-s.md#removenegotiablequotetemplateitemsinput) | An input object that removes one or more items from a negotiable quote template. |

#### Example

##### Query

```graphql
mutation removeNegotiableQuoteTemplateItems($input: RemoveNegotiableQuoteTemplateItemsInput!) {
  removeNegotiableQuoteTemplateItems(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": RemoveNegotiableQuoteTemplateItemsInput}
```

##### Response

```json
{
  "data": {
    "removeNegotiableQuoteTemplateItems": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "xyz789",
      "created_by": "abc123",
      "expiration_date": "xyz789",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": true,
      "is_virtual": true,
      "items": [CartItemInterface],
      "max_order_commitment": 987,
      "min_order_commitment": 987,
      "name": "xyz789",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "xyz789",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "xyz789",
      "template_id": 4,
      "total_quantity": 987.65,
      "uid": 4,
      "updated_at": "xyz789"
    }
  }
}
```

<HorizontalLine />

### removeProductsFromCompareList

Remove products from the specified compare list.

**Response:** [`CompareList`](/reference/graphql/saas/types-c-e.md#comparelist)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveProductsFromCompareListInput`](/reference/graphql/saas/types-q-s.md#removeproductsfromcomparelistinput) | An input object that defines which products to remove from a compare list. |

#### Example

##### Query

```graphql
mutation removeProductsFromCompareList($input: RemoveProductsFromCompareListInput) {
  removeProductsFromCompareList(input: $input) {
    attributes {
      ...ComparableAttributeFragment
    }
    item_count
    items {
      ...ComparableItemFragment
    }
    uid
  }
}
```

##### Variables

```json
{"input": RemoveProductsFromCompareListInput}
```

##### Response

```json
{
  "data": {
    "removeProductsFromCompareList": {
      "attributes": [ComparableAttribute],
      "item_count": 123,
      "items": [ComparableItem],
      "uid": "4"
    }
  }
}
```

<HorizontalLine />

### removeProductsFromWishlist

Remove one or more products from the specified wish list.

**Response:** [`RemoveProductsFromWishlistOutput`](/reference/graphql/saas/types-q-s.md#removeproductsfromwishlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `wishlistId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of a wish list. |
| `wishlistItemsIds` - [`[ID!]!`](/reference/graphql/saas/types-f-i.md#id) | An array of item IDs representing products to be removed. |

#### Example

##### Query

```graphql
mutation removeProductsFromWishlist(
  $wishlistId: ID!,
  $wishlistItemsIds: [ID!]!
) {
  removeProductsFromWishlist(
    wishlistId: $wishlistId,
    wishlistItemsIds: $wishlistItemsIds
  ) {
    user_errors {
      ...WishListUserInputErrorFragment
    }
    wishlist {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{"wishlistId": 4, "wishlistItemsIds": ["4"]}
```

##### Response

```json
{
  "data": {
    "removeProductsFromWishlist": {
      "user_errors": [WishListUserInputError],
      "wishlist": Wishlist
    }
  }
}
```

<HorizontalLine />

### removeReturnTracking

Remove a tracked shipment from a return.

**Response:** [`RemoveReturnTrackingOutput`](/reference/graphql/saas/types-q-s.md#removereturntrackingoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveReturnTrackingInput!`](/reference/graphql/saas/types-q-s.md#removereturntrackinginput) | An input object that removes tracking information. |

#### Example

##### Query

```graphql
mutation removeReturnTracking($input: RemoveReturnTrackingInput!) {
  removeReturnTracking(input: $input) {
    return {
      ...ReturnFragment
    }
  }
}
```

##### Variables

```json
{"input": RemoveReturnTrackingInput}
```

##### Response

```json
{"data": {"removeReturnTracking": {"return": Return}}}
```

<HorizontalLine />

### removeRewardPointsFromCart

Cancel the application of reward points to the cart.

**Response:** [`RemoveRewardPointsFromCartOutput`](/reference/graphql/saas/types-q-s.md#removerewardpointsfromcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) |  |

#### Example

##### Query

```graphql
mutation removeRewardPointsFromCart($cartId: ID!) {
  removeRewardPointsFromCart(cartId: $cartId) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"cartId": 4}
```

##### Response

```json
{"data": {"removeRewardPointsFromCart": {"cart": Cart}}}
```

<HorizontalLine />

### removeStoreCreditFromCart

Remove store credit that has been applied to the specified cart.

**Response:** [`RemoveStoreCreditFromCartOutput`](/reference/graphql/saas/types-q-s.md#removestorecreditfromcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RemoveStoreCreditFromCartInput!`](/reference/graphql/saas/types-q-s.md#removestorecreditfromcartinput) | An input object that specifies the cart ID. |

#### Example

##### Query

```graphql
mutation removeStoreCreditFromCart($input: RemoveStoreCreditFromCartInput!) {
  removeStoreCreditFromCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": RemoveStoreCreditFromCartInput}
```

##### Response

```json
{"data": {"removeStoreCreditFromCart": {"cart": Cart}}}
```

<HorizontalLine />

### renameNegotiableQuote

Rename negotiable quote.

**Response:** [`RenameNegotiableQuoteOutput`](/reference/graphql/saas/types-q-s.md#renamenegotiablequoteoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RenameNegotiableQuoteInput!`](/reference/graphql/saas/types-q-s.md#renamenegotiablequoteinput) | An input object that defines the quote item name and comment. |

#### Example

##### Query

```graphql
mutation renameNegotiableQuote($input: RenameNegotiableQuoteInput!) {
  renameNegotiableQuote(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": RenameNegotiableQuoteInput}
```

##### Response

```json
{
  "data": {
    "renameNegotiableQuote": {"quote": NegotiableQuote}
  }
}
```

<HorizontalLine />

### reorderItems

Add all products from a customer's previous order to the cart.

**Response:** [`ReorderItemsOutput`](/reference/graphql/saas/types-q-s.md#reorderitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `orderNumber` - [`String!`](/reference/graphql/saas/types-q-s.md#string) |  |

#### Example

##### Query

```graphql
mutation reorderItems($orderNumber: String!) {
  reorderItems(orderNumber: $orderNumber) {
    cart {
      ...CartFragment
    }
    userInputErrors {
      ...CheckoutUserInputErrorFragment
    }
  }
}
```

##### Variables

```json
{"orderNumber": "xyz789"}
```

##### Response

```json
{
  "data": {
    "reorderItems": {
      "cart": Cart,
      "userInputErrors": [CheckoutUserInputError]
    }
  }
}
```

<HorizontalLine />

### requestGuestOrderCancel

Request to cancel specified guest order.

**Response:** [`CancelOrderOutput`](/reference/graphql/saas/types-c-e.md#cancelorderoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`GuestOrderCancelInput!`](/reference/graphql/saas/types-f-i.md#guestordercancelinput) |  |

#### Example

##### Query

```graphql
mutation requestGuestOrderCancel($input: GuestOrderCancelInput!) {
  requestGuestOrderCancel(input: $input) {
    error
    errorV2 {
      ...CancelOrderErrorFragment
    }
    order {
      ...CustomerOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": GuestOrderCancelInput}
```

##### Response

```json
{
  "data": {
    "requestGuestOrderCancel": {
      "error": "abc123",
      "errorV2": CancelOrderError,
      "order": CustomerOrder
    }
  }
}
```

<HorizontalLine />

### requestGuestReturn

**Response:** [`RequestReturnOutput`](/reference/graphql/saas/types-q-s.md#requestreturnoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RequestGuestReturnInput!`](/reference/graphql/saas/types-q-s.md#requestguestreturninput) | An input object that contains the fields needed to start a return request for guest. |

#### Example

##### Query

```graphql
mutation requestGuestReturn($input: RequestGuestReturnInput!) {
  requestGuestReturn(input: $input) {
    return {
      ...ReturnFragment
    }
    returns {
      ...ReturnsFragment
    }
  }
}
```

##### Variables

```json
{"input": RequestGuestReturnInput}
```

##### Response

```json
{
  "data": {
    "requestGuestReturn": {
      "return": Return,
      "returns": Returns
    }
  }
}
```

<HorizontalLine />

### requestNegotiableQuote

Request a new negotiable quote on behalf of the buyer.

**Response:** [`RequestNegotiableQuoteOutput`](/reference/graphql/saas/types-q-s.md#requestnegotiablequoteoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RequestNegotiableQuoteInput!`](/reference/graphql/saas/types-q-s.md#requestnegotiablequoteinput) | An input object that contains a request to initiate a negotiable quote. |

#### Example

##### Query

```graphql
mutation requestNegotiableQuote($input: RequestNegotiableQuoteInput!) {
  requestNegotiableQuote(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": RequestNegotiableQuoteInput}
```

##### Response

```json
{
  "data": {
    "requestNegotiableQuote": {"quote": NegotiableQuote}
  }
}
```

<HorizontalLine />

### requestNegotiableQuoteTemplateFromQuote

Request a new negotiable quote on behalf of the buyer.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RequestNegotiableQuoteTemplateInput!`](/reference/graphql/saas/types-q-s.md#requestnegotiablequotetemplateinput) | An input object that contains a request to initiate a negotiable quote template. |

#### Example

##### Query

```graphql
mutation requestNegotiableQuoteTemplateFromQuote($input: RequestNegotiableQuoteTemplateInput!) {
  requestNegotiableQuoteTemplateFromQuote(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": RequestNegotiableQuoteTemplateInput}
```

##### Response

```json
{
  "data": {
    "requestNegotiableQuoteTemplateFromQuote": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "abc123",
      "created_by": "abc123",
      "expiration_date": "abc123",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": true,
      "is_virtual": true,
      "items": [CartItemInterface],
      "max_order_commitment": 987,
      "min_order_commitment": 123,
      "name": "xyz789",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "abc123",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "xyz789",
      "template_id": 4,
      "total_quantity": 123.45,
      "uid": "4",
      "updated_at": "abc123"
    }
  }
}
```

<HorizontalLine />

### requestPasswordResetEmail

Request an email with a reset password token for the registered customer identified by the specified email.

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `email` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's email address. |

#### Example

##### Query

```graphql
mutation requestPasswordResetEmail($email: String!) {
  requestPasswordResetEmail(email: $email)
}
```

##### Variables

```json
{"email": "abc123"}
```

##### Response

```json
{"data": {"requestPasswordResetEmail": false}}
```

<HorizontalLine />

### requestReturn

Initiates a buyer's request to return items for replacement or refund.

**Response:** [`RequestReturnOutput`](/reference/graphql/saas/types-q-s.md#requestreturnoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`RequestReturnInput!`](/reference/graphql/saas/types-q-s.md#requestreturninput) | An input object that contains the fields needed to start a return request. |

#### Example

##### Query

```graphql
mutation requestReturn($input: RequestReturnInput!) {
  requestReturn(input: $input) {
    return {
      ...ReturnFragment
    }
    returns {
      ...ReturnsFragment
    }
  }
}
```

##### Variables

```json
{"input": RequestReturnInput}
```

##### Response

```json
{
  "data": {
    "requestReturn": {
      "return": Return,
      "returns": Returns
    }
  }
}
```

<HorizontalLine />

### resendConfirmationEmail

Resends the confirmation email to a customer.

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `email` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The email address to send the confirmation email to. |

#### Example

##### Query

```graphql
mutation resendConfirmationEmail($email: String!) {
  resendConfirmationEmail(email: $email)
}
```

##### Variables

```json
{"email": "xyz789"}
```

##### Response

```json
{"data": {"resendConfirmationEmail": false}}
```

<HorizontalLine />

### resetPassword

Reset a customer's password using the reset password token that the customer received in an email after requesting it using `requestPasswordResetEmail`.

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `email` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's email address. |
| `resetPasswordToken` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | A runtime token generated by the `requestPasswordResetEmail` mutation. |
| `newPassword` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's new password. |

#### Example

##### Query

```graphql
mutation resetPassword(
  $email: String!,
  $resetPasswordToken: String!,
  $newPassword: String!
) {
  resetPassword(
    email: $email,
    resetPasswordToken: $resetPasswordToken,
    newPassword: $newPassword
  )
}
```

##### Variables

```json
{
  "email": "abc123",
  "resetPasswordToken": "xyz789",
  "newPassword": "abc123"
}
```

##### Response

```json
{"data": {"resetPassword": true}}
```

<HorizontalLine />

### revokeCustomerToken

Revoke the customer token.

**Response:** [`RevokeCustomerTokenOutput`](/reference/graphql/saas/types-q-s.md#revokecustomertokenoutput)

#### Example

##### Query

```graphql
mutation revokeCustomerToken {
  revokeCustomerToken {
    result
  }
}
```

##### Response

```json
{"data": {"revokeCustomerToken": {"result": false}}}
```

<HorizontalLine />

### revokeOauthAuthorization

Revoke a previously granted app

**Response:** [`RevokeOauthAuthorizationOutput`](/reference/graphql/saas/types-q-s.md#revokeoauthauthorizationoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `client_id` - [`String!`](/reference/graphql/saas/types-q-s.md#string) |  |

#### Example

##### Query

```graphql
mutation revokeOauthAuthorization($client_id: String!) {
  revokeOauthAuthorization(client_id: $client_id) {
    result
  }
}
```

##### Variables

```json
{"client_id": "xyz789"}
```

##### Response

```json
{"data": {"revokeOauthAuthorization": {"result": false}}}
```

<HorizontalLine />

### selectFreeGiftForCart

Defines the product that a shopper has selected as a free gift. This mutations is applicable only if a Free Gift cart price rule has been applied to the cart.

**Response:** [`SelectFreeGiftForCartOutput`](/reference/graphql/saas/types-q-s.md#selectfreegiftforcartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SelectFreeGiftForCartInput!`](/reference/graphql/saas/types-q-s.md#selectfreegiftforcartinput) |  |

#### Example

##### Query

```graphql
mutation selectFreeGiftForCart($input: SelectFreeGiftForCartInput!) {
  selectFreeGiftForCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": SelectFreeGiftForCartInput}
```

##### Response

```json
{"data": {"selectFreeGiftForCart": {"cart": Cart}}}
```

<HorizontalLine />

### sendNegotiableQuoteForReview

Send the negotiable quote to the seller for review.

**Response:** [`SendNegotiableQuoteForReviewOutput`](/reference/graphql/saas/types-q-s.md#sendnegotiablequoteforreviewoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SendNegotiableQuoteForReviewInput!`](/reference/graphql/saas/types-q-s.md#sendnegotiablequoteforreviewinput) | An input object that sends a request for the merchant to review a negotiable quote. |

#### Example

##### Query

```graphql
mutation sendNegotiableQuoteForReview($input: SendNegotiableQuoteForReviewInput!) {
  sendNegotiableQuoteForReview(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": SendNegotiableQuoteForReviewInput}
```

##### Response

```json
{
  "data": {
    "sendNegotiableQuoteForReview": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### setBillingAddressOnCart

Set the billing address on a specific cart.

**Response:** [`SetBillingAddressOnCartOutput`](/reference/graphql/saas/types-q-s.md#setbillingaddressoncartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetBillingAddressOnCartInput`](/reference/graphql/saas/types-q-s.md#setbillingaddressoncartinput) | An input object that defines the billing address to be assigned to the cart. |

#### Example

##### Query

```graphql
mutation setBillingAddressOnCart($input: SetBillingAddressOnCartInput) {
  setBillingAddressOnCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": SetBillingAddressOnCartInput}
```

##### Response

```json
{"data": {"setBillingAddressOnCart": {"cart": Cart}}}
```

<HorizontalLine />

### setCartAsInactive

Sets the cart as inactive

**Response:** [`SetCartAsInactiveOutput`](/reference/graphql/saas/types-q-s.md#setcartasinactiveoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `cartId` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer cart ID |

#### Example

##### Query

```graphql
mutation setCartAsInactive($cartId: String!) {
  setCartAsInactive(cartId: $cartId) {
    error
    success
  }
}
```

##### Variables

```json
{"cartId": "xyz789"}
```

##### Response

```json
{
  "data": {
    "setCartAsInactive": {
      "error": "abc123",
      "success": false
    }
  }
}
```

<HorizontalLine />

### setCustomAttributesOnCart

Add custom attributes to the cart.

**Response:** [`AddCustomAttributesToCartItemOutput`](/reference/graphql/saas/types-a-b.md#addcustomattributestocartitemoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CartCustomAttributesInput`](/reference/graphql/saas/types-c-e.md#cartcustomattributesinput) |  |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnCart($input: CartCustomAttributesInput) {
  setCustomAttributesOnCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": CartCustomAttributesInput}
```

##### Response

```json
{"data": {"setCustomAttributesOnCart": {"cart": Cart}}}
```

<HorizontalLine />

### setCustomAttributesOnCartItem

Add custom attributes to item in the cart.

**Response:** [`AddCustomAttributesToCartItemOutput`](/reference/graphql/saas/types-a-b.md#addcustomattributestocartitemoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CartItemCustomAttributesInput`](/reference/graphql/saas/types-c-e.md#cartitemcustomattributesinput) |  |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnCartItem($input: CartItemCustomAttributesInput) {
  setCustomAttributesOnCartItem(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": CartItemCustomAttributesInput}
```

##### Response

```json
{
  "data": {
    "setCustomAttributesOnCartItem": {"cart": Cart}
  }
}
```

<HorizontalLine />

### setCustomAttributesOnCompany

Add custom attributes to company.

**Response:** [`SetCustomAttributesOnCompanyOutput`](/reference/graphql/saas/types-q-s.md#setcustomattributesoncompanyoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetCustomAttributesOnCompanyInput!`](/reference/graphql/saas/types-q-s.md#setcustomattributesoncompanyinput) | An input object that defines the custom attributes to be assigned to a company. |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnCompany($input: SetCustomAttributesOnCompanyInput!) {
  setCustomAttributesOnCompany(input: $input) {
    company {
      ...CompanyFragment
    }
  }
}
```

##### Variables

```json
{"input": SetCustomAttributesOnCompanyInput}
```

##### Response

```json
{
  "data": {
    "setCustomAttributesOnCompany": {"company": Company}
  }
}
```

<HorizontalLine />

### setCustomAttributesOnCreditMemo

Add custom attributes to the credit memo.

**Response:** [`CreditMemoOutput`](/reference/graphql/saas/types-c-e.md#creditmemooutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreditMemoCustomAttributesInput`](/reference/graphql/saas/types-c-e.md#creditmemocustomattributesinput) |  |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnCreditMemo($input: CreditMemoCustomAttributesInput) {
  setCustomAttributesOnCreditMemo(input: $input) {
    credit_memo {
      ...CreditMemoFragment
    }
  }
}
```

##### Variables

```json
{"input": CreditMemoCustomAttributesInput}
```

##### Response

```json
{
  "data": {
    "setCustomAttributesOnCreditMemo": {
      "credit_memo": CreditMemo
    }
  }
}
```

<HorizontalLine />

### setCustomAttributesOnCreditMemoItem

Add custom attributes to the credit memo item.

**Response:** [`CreditMemoOutput`](/reference/graphql/saas/types-c-e.md#creditmemooutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CreditMemoItemCustomAttributesInput`](/reference/graphql/saas/types-c-e.md#creditmemoitemcustomattributesinput) |  |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnCreditMemoItem($input: CreditMemoItemCustomAttributesInput) {
  setCustomAttributesOnCreditMemoItem(input: $input) {
    credit_memo {
      ...CreditMemoFragment
    }
  }
}
```

##### Variables

```json
{"input": CreditMemoItemCustomAttributesInput}
```

##### Response

```json
{
  "data": {
    "setCustomAttributesOnCreditMemoItem": {
      "credit_memo": CreditMemo
    }
  }
}
```

<HorizontalLine />

### setCustomAttributesOnInvoice

Add custom attributes to the invoice.

**Response:** [`InvoiceOutput`](/reference/graphql/saas/types-f-i.md#invoiceoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`InvoiceCustomAttributesInput`](/reference/graphql/saas/types-f-i.md#invoicecustomattributesinput) |  |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnInvoice($input: InvoiceCustomAttributesInput) {
  setCustomAttributesOnInvoice(input: $input) {
    invoice {
      ...InvoiceFragment
    }
  }
}
```

##### Variables

```json
{"input": InvoiceCustomAttributesInput}
```

##### Response

```json
{
  "data": {
    "setCustomAttributesOnInvoice": {"invoice": Invoice}
  }
}
```

<HorizontalLine />

### setCustomAttributesOnInvoiceItem

Add custom attributes to the invoice item.

**Response:** [`InvoiceOutput`](/reference/graphql/saas/types-f-i.md#invoiceoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`InvoiceItemCustomAttributesInput`](/reference/graphql/saas/types-f-i.md#invoiceitemcustomattributesinput) |  |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnInvoiceItem($input: InvoiceItemCustomAttributesInput) {
  setCustomAttributesOnInvoiceItem(input: $input) {
    invoice {
      ...InvoiceFragment
    }
  }
}
```

##### Variables

```json
{"input": InvoiceItemCustomAttributesInput}
```

##### Response

```json
{
  "data": {
    "setCustomAttributesOnInvoiceItem": {
      "invoice": Invoice
    }
  }
}
```

<HorizontalLine />

### setCustomAttributesOnNegotiableQuote

Add custom attributes to a negotiable quote.

**Response:** [`SetCustomAttributesOnNegotiableQuoteOutput`](/reference/graphql/saas/types-q-s.md#setcustomattributesonnegotiablequoteoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetCustomAttributesOnNegotiableQuoteInput!`](/reference/graphql/saas/types-q-s.md#setcustomattributesonnegotiablequoteinput) | An input object that defines the custom attributes to be assigned to a negotiable quote. |

#### Example

##### Query

```graphql
mutation setCustomAttributesOnNegotiableQuote($input: SetCustomAttributesOnNegotiableQuoteInput!) {
  setCustomAttributesOnNegotiableQuote(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": SetCustomAttributesOnNegotiableQuoteInput}
```

##### Response

```json
{
  "data": {
    "setCustomAttributesOnNegotiableQuote": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### setDefaultCompanyAddress

Set a company address as the default billing or shipping address for the company.

**Response:** [`CompanyAddress`](/reference/graphql/saas/types-c-e.md#companyaddress)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the company address to set as default for its type. |

#### Example

##### Query

```graphql
mutation setDefaultCompanyAddress($id: ID!) {
  setDefaultCompanyAddress(id: $id) {
    address_type
    city
    company
    company_id
    country_code
    custom_attributes {
      ...AttributeValueInterfaceFragment
    }
    extension_attributes {
      ...CustomerAddressAttributeFragment
    }
    fax
    firstname
    id
    is_default
    lastname
    middlename
    nickname
    postcode
    prefix
    region {
      ...CustomerAddressRegionFragment
    }
    region_id
    street
    suffix
    telephone
    vat_id
  }
}
```

##### Variables

```json
{"id": "4"}
```

##### Response

```json
{
  "data": {
    "setDefaultCompanyAddress": {
      "address_type": "BILLING",
      "city": "abc123",
      "company": "abc123",
      "company_id": 4,
      "country_code": "AF",
      "custom_attributes": [AttributeValueInterface],
      "extension_attributes": [CustomerAddressAttribute],
      "fax": "abc123",
      "firstname": "xyz789",
      "id": "4",
      "is_default": false,
      "lastname": "xyz789",
      "middlename": "xyz789",
      "nickname": "xyz789",
      "postcode": "abc123",
      "prefix": "xyz789",
      "region": CustomerAddressRegion,
      "region_id": 123,
      "street": ["abc123"],
      "suffix": "xyz789",
      "telephone": "abc123",
      "vat_id": "abc123"
    }
  }
}
```

<HorizontalLine />

### setGiftOptionsOnCart

Set gift options, including gift messages, gift wrapping, gift receipts, and printed cards.

**Response:** [`SetGiftOptionsOnCartOutput`](/reference/graphql/saas/types-q-s.md#setgiftoptionsoncartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetGiftOptionsOnCartInput`](/reference/graphql/saas/types-q-s.md#setgiftoptionsoncartinput) | An input object that defines the selected gift options. |

#### Example

##### Query

```graphql
mutation setGiftOptionsOnCart($input: SetGiftOptionsOnCartInput) {
  setGiftOptionsOnCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": SetGiftOptionsOnCartInput}
```

##### Response

```json
{"data": {"setGiftOptionsOnCart": {"cart": Cart}}}
```

<HorizontalLine />

### setGuestEmailOnCart

Assign the email address of a guest to the cart.

**Response:** [`SetGuestEmailOnCartOutput`](/reference/graphql/saas/types-q-s.md#setguestemailoncartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetGuestEmailOnCartInput`](/reference/graphql/saas/types-q-s.md#setguestemailoncartinput) | An input object that defines a guest email address. |

#### Example

##### Query

```graphql
mutation setGuestEmailOnCart($input: SetGuestEmailOnCartInput) {
  setGuestEmailOnCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": SetGuestEmailOnCartInput}
```

##### Response

```json
{"data": {"setGuestEmailOnCart": {"cart": Cart}}}
```

<HorizontalLine />

### setLineItemNote

Add buyer's note to a negotiable quote item.

**Response:** [`SetLineItemNoteOutput`](/reference/graphql/saas/types-q-s.md#setlineitemnoteoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`LineItemNoteInput!`](/reference/graphql/saas/types-k-p.md#lineitemnoteinput) | An input object that defines the quote item note. |

#### Example

##### Query

```graphql
mutation setLineItemNote($input: LineItemNoteInput!) {
  setLineItemNote(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": LineItemNoteInput}
```

##### Response

```json
{"data": {"setLineItemNote": {"quote": NegotiableQuote}}}
```

<HorizontalLine />

### setNegotiableQuoteBillingAddress

Assign a billing address to a negotiable quote.

**Response:** [`SetNegotiableQuoteBillingAddressOutput`](/reference/graphql/saas/types-q-s.md#setnegotiablequotebillingaddressoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetNegotiableQuoteBillingAddressInput!`](/reference/graphql/saas/types-q-s.md#setnegotiablequotebillingaddressinput) | An input object that defines the billing address to be assigned to a negotiable quote. |

#### Example

##### Query

```graphql
mutation setNegotiableQuoteBillingAddress($input: SetNegotiableQuoteBillingAddressInput!) {
  setNegotiableQuoteBillingAddress(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": SetNegotiableQuoteBillingAddressInput}
```

##### Response

```json
{
  "data": {
    "setNegotiableQuoteBillingAddress": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### setNegotiableQuotePaymentMethod

Set the payment method on a negotiable quote.

**Response:** [`SetNegotiableQuotePaymentMethodOutput`](/reference/graphql/saas/types-q-s.md#setnegotiablequotepaymentmethodoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetNegotiableQuotePaymentMethodInput!`](/reference/graphql/saas/types-q-s.md#setnegotiablequotepaymentmethodinput) | An input object that defines the payment method for the specified negotiable quote. |

#### Example

##### Query

```graphql
mutation setNegotiableQuotePaymentMethod($input: SetNegotiableQuotePaymentMethodInput!) {
  setNegotiableQuotePaymentMethod(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": SetNegotiableQuotePaymentMethodInput}
```

##### Response

```json
{
  "data": {
    "setNegotiableQuotePaymentMethod": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### setNegotiableQuoteShippingAddress

Assign a previously-defined address as the shipping address for a negotiable quote.

**Response:** [`SetNegotiableQuoteShippingAddressOutput`](/reference/graphql/saas/types-q-s.md#setnegotiablequoteshippingaddressoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetNegotiableQuoteShippingAddressInput!`](/reference/graphql/saas/types-q-s.md#setnegotiablequoteshippingaddressinput) | An input object that defines the shipping address to be assigned to a negotiable quote. |

#### Example

##### Query

```graphql
mutation setNegotiableQuoteShippingAddress($input: SetNegotiableQuoteShippingAddressInput!) {
  setNegotiableQuoteShippingAddress(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": SetNegotiableQuoteShippingAddressInput}
```

##### Response

```json
{
  "data": {
    "setNegotiableQuoteShippingAddress": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### setNegotiableQuoteShippingMethods

Assign the shipping methods on the negotiable quote.

**Response:** [`SetNegotiableQuoteShippingMethodsOutput`](/reference/graphql/saas/types-q-s.md#setnegotiablequoteshippingmethodsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetNegotiableQuoteShippingMethodsInput!`](/reference/graphql/saas/types-q-s.md#setnegotiablequoteshippingmethodsinput) | An input object that defines the shipping methods to be assigned to a negotiable quote. |

#### Example

##### Query

```graphql
mutation setNegotiableQuoteShippingMethods($input: SetNegotiableQuoteShippingMethodsInput!) {
  setNegotiableQuoteShippingMethods(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": SetNegotiableQuoteShippingMethodsInput}
```

##### Response

```json
{
  "data": {
    "setNegotiableQuoteShippingMethods": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### setNegotiableQuoteTemplateShippingAddress

Assign a previously-defined address as the shipping address for a negotiable quote template.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetNegotiableQuoteTemplateShippingAddressInput!`](/reference/graphql/saas/types-q-s.md#setnegotiablequotetemplateshippingaddressinput) | An input object that defines the shipping address to be assigned to a negotiable quote template. |

#### Example

##### Query

```graphql
mutation setNegotiableQuoteTemplateShippingAddress($input: SetNegotiableQuoteTemplateShippingAddressInput!) {
  setNegotiableQuoteTemplateShippingAddress(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": SetNegotiableQuoteTemplateShippingAddressInput}
```

##### Response

```json
{
  "data": {
    "setNegotiableQuoteTemplateShippingAddress": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "abc123",
      "created_by": "xyz789",
      "expiration_date": "abc123",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": false,
      "is_virtual": true,
      "items": [CartItemInterface],
      "max_order_commitment": 123,
      "min_order_commitment": 987,
      "name": "abc123",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "abc123",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "xyz789",
      "template_id": "4",
      "total_quantity": 123.45,
      "uid": 4,
      "updated_at": "abc123"
    }
  }
}
```

<HorizontalLine />

### setNominatedSourceOnCartItems

Sets (or clears) the nominated inventory source on one or more cart items. The single canonical write path for nominated_source_code.

**Response:** [`SetNominatedSourceOnCartItemsOutput`](/reference/graphql/saas/types-q-s.md#setnominatedsourceoncartitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetNominatedSourceOnCartItemsInput!`](/reference/graphql/saas/types-q-s.md#setnominatedsourceoncartitemsinput) | The cart and the per-item source nominations to apply or clear. |

#### Example

##### Query

```graphql
mutation setNominatedSourceOnCartItems($input: SetNominatedSourceOnCartItemsInput!) {
  setNominatedSourceOnCartItems(input: $input) {
    cart {
      ...CartFragment
    }
    rejected_items {
      ...RejectedNominationFragment
    }
  }
}
```

##### Variables

```json
{"input": SetNominatedSourceOnCartItemsInput}
```

##### Response

```json
{
  "data": {
    "setNominatedSourceOnCartItems": {
      "cart": Cart,
      "rejected_items": [RejectedNomination]
    }
  }
}
```

<HorizontalLine />

### setPaymentMethodOnCart

Apply a payment method to the cart.

**Response:** [`SetPaymentMethodOnCartOutput`](/reference/graphql/saas/types-q-s.md#setpaymentmethodoncartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetPaymentMethodOnCartInput`](/reference/graphql/saas/types-q-s.md#setpaymentmethodoncartinput) | An input object that defines which payment method to apply to the cart. |

#### Example

##### Query

```graphql
mutation setPaymentMethodOnCart($input: SetPaymentMethodOnCartInput) {
  setPaymentMethodOnCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": SetPaymentMethodOnCartInput}
```

##### Response

```json
{"data": {"setPaymentMethodOnCart": {"cart": Cart}}}
```

<HorizontalLine />

### setQuoteTemplateExpirationDate

Set expiration date to a negotiable quote template.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`QuoteTemplateExpirationDateInput!`](/reference/graphql/saas/types-q-s.md#quotetemplateexpirationdateinput) | An input object that defines the quote template expiration date. |

#### Example

##### Query

```graphql
mutation setQuoteTemplateExpirationDate($input: QuoteTemplateExpirationDateInput!) {
  setQuoteTemplateExpirationDate(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": QuoteTemplateExpirationDateInput}
```

##### Response

```json
{
  "data": {
    "setQuoteTemplateExpirationDate": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "xyz789",
      "created_by": "xyz789",
      "expiration_date": "abc123",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": true,
      "is_virtual": true,
      "items": [CartItemInterface],
      "max_order_commitment": 123,
      "min_order_commitment": 987,
      "name": "xyz789",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "xyz789",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "abc123",
      "template_id": 4,
      "total_quantity": 987.65,
      "uid": "4",
      "updated_at": "abc123"
    }
  }
}
```

<HorizontalLine />

### setQuoteTemplateLineItemNote

Add buyer's note to a negotiable quote template item.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`QuoteTemplateLineItemNoteInput!`](/reference/graphql/saas/types-q-s.md#quotetemplatelineitemnoteinput) | An input object that defines the quote template item note. |

#### Example

##### Query

```graphql
mutation setQuoteTemplateLineItemNote($input: QuoteTemplateLineItemNoteInput!) {
  setQuoteTemplateLineItemNote(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": QuoteTemplateLineItemNoteInput}
```

##### Response

```json
{
  "data": {
    "setQuoteTemplateLineItemNote": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "xyz789",
      "created_by": "abc123",
      "expiration_date": "abc123",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": false,
      "is_virtual": true,
      "items": [CartItemInterface],
      "max_order_commitment": 123,
      "min_order_commitment": 987,
      "name": "xyz789",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "abc123",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "xyz789",
      "template_id": "4",
      "total_quantity": 123.45,
      "uid": "4",
      "updated_at": "abc123"
    }
  }
}
```

<HorizontalLine />

### setShippingAddressesOnCart

Set one or more shipping addresses on a specific cart.

**Response:** [`SetShippingAddressesOnCartOutput`](/reference/graphql/saas/types-q-s.md#setshippingaddressesoncartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetShippingAddressesOnCartInput`](/reference/graphql/saas/types-q-s.md#setshippingaddressesoncartinput) | An input object that defines one or more shipping addresses to be assigned to the cart. |

#### Example

##### Query

```graphql
mutation setShippingAddressesOnCart($input: SetShippingAddressesOnCartInput) {
  setShippingAddressesOnCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": SetShippingAddressesOnCartInput}
```

##### Response

```json
{"data": {"setShippingAddressesOnCart": {"cart": Cart}}}
```

<HorizontalLine />

### setShippingMethodsOnCart

Set one or more delivery methods on a cart.

**Response:** [`SetShippingMethodsOnCartOutput`](/reference/graphql/saas/types-q-s.md#setshippingmethodsoncartoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SetShippingMethodsOnCartInput`](/reference/graphql/saas/types-q-s.md#setshippingmethodsoncartinput) | An input object that applies one or more shipping methods to the cart. |

#### Example

##### Query

```graphql
mutation setShippingMethodsOnCart($input: SetShippingMethodsOnCartInput) {
  setShippingMethodsOnCart(input: $input) {
    cart {
      ...CartFragment
    }
  }
}
```

##### Variables

```json
{"input": SetShippingMethodsOnCartInput}
```

##### Response

```json
{"data": {"setShippingMethodsOnCart": {"cart": Cart}}}
```

<HorizontalLine />

### shareGiftRegistry

Send an email about the gift registry to a list of invitees.

**Response:** [`ShareGiftRegistryOutput`](/reference/graphql/saas/types-q-s.md#sharegiftregistryoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the gift registry. |
| `sender` - [`ShareGiftRegistrySenderInput!`](/reference/graphql/saas/types-q-s.md#sharegiftregistrysenderinput) | The sender's email address and gift message. |
| `invitees` - [`[ShareGiftRegistryInviteeInput!]!`](/reference/graphql/saas/types-q-s.md#sharegiftregistryinviteeinput) | An array containing invitee names and email addresses. |

#### Example

##### Query

```graphql
mutation shareGiftRegistry(
  $giftRegistryUid: ID!,
  $sender: ShareGiftRegistrySenderInput!,
  $invitees: [ShareGiftRegistryInviteeInput!]!
) {
  shareGiftRegistry(
    giftRegistryUid: $giftRegistryUid,
    sender: $sender,
    invitees: $invitees
  ) {
    is_shared
  }
}
```

##### Variables

```json
{
  "giftRegistryUid": "4",
  "sender": ShareGiftRegistrySenderInput,
  "invitees": [ShareGiftRegistryInviteeInput]
}
```

##### Response

```json
{"data": {"shareGiftRegistry": {"is_shared": false}}}
```

<HorizontalLine />

### sharePublicRequisitionList

Email the requisition list's public share link (existing token, reused) to one or more email addresses. Fails with a user error if the list has not been marked public. Only the list owner may call this mutation.

**Response:** [`SharePublicRequisitionListOutput`](/reference/graphql/saas/types-q-s.md#sharepublicrequisitionlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SharePublicRequisitionListInput!`](/reference/graphql/saas/types-q-s.md#sharepublicrequisitionlistinput) |  |

#### Example

##### Query

```graphql
mutation sharePublicRequisitionList($input: SharePublicRequisitionListInput!) {
  sharePublicRequisitionList(input: $input) {
    sent_count
    user_errors {
      ...PublicRequisitionListUserErrorFragment
    }
  }
}
```

##### Variables

```json
{"input": SharePublicRequisitionListInput}
```

##### Response

```json
{
  "data": {
    "sharePublicRequisitionList": {
      "sent_count": 987,
      "user_errors": [PublicRequisitionListUserError]
    }
  }
}
```

<HorizontalLine />

### shareRequisitionListByEmail

Share a requisition list with company colleagues via email using a secure link.

**Response:** [`ShareRequisitionListByEmailOutput`](/reference/graphql/saas/types-q-s.md#sharerequisitionlistbyemailoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ShareRequisitionListByEmailInput!`](/reference/graphql/saas/types-q-s.md#sharerequisitionlistbyemailinput) |  |

#### Example

##### Query

```graphql
mutation shareRequisitionListByEmail($input: ShareRequisitionListByEmailInput!) {
  shareRequisitionListByEmail(input: $input) {
    sent_count
    user_errors {
      ...ShareRequisitionListUserErrorFragment
    }
  }
}
```

##### Variables

```json
{"input": ShareRequisitionListByEmailInput}
```

##### Response

```json
{
  "data": {
    "shareRequisitionListByEmail": {
      "sent_count": 987,
      "user_errors": [ShareRequisitionListUserError]
    }
  }
}
```

<HorizontalLine />

### shareRequisitionListByToken

Share a requisition list by issuing a token for colleagues in the same company. Use the token to build a shareable link on the storefront.

**Response:** [`ShareRequisitionListByTokenOutput`](/reference/graphql/saas/types-q-s.md#sharerequisitionlistbytokenoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `requisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the requisition list. |

#### Example

##### Query

```graphql
mutation shareRequisitionListByToken($requisitionListUid: ID!) {
  shareRequisitionListByToken(requisitionListUid: $requisitionListUid) {
    token
  }
}
```

##### Variables

```json
{"requisitionListUid": 4}
```

##### Response

```json
{
  "data": {
    "shareRequisitionListByToken": {
      "token": "xyz789"
    }
  }
}
```

<HorizontalLine />

### submitNegotiableQuoteTemplateForReview

Accept an existing negotiable quote template.

**Response:** [`NegotiableQuoteTemplate`](/reference/graphql/saas/types-k-p.md#negotiablequotetemplate)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SubmitNegotiableQuoteTemplateForReviewInput!`](/reference/graphql/saas/types-q-s.md#submitnegotiablequotetemplateforreviewinput) | An input object that contains the data to update a negotiable quote template. |

#### Example

##### Query

```graphql
mutation submitNegotiableQuoteTemplateForReview($input: SubmitNegotiableQuoteTemplateForReviewInput!) {
  submitNegotiableQuoteTemplateForReview(input: $input) {
    buyer {
      ...NegotiableQuoteUserFragment
    }
    comments {
      ...NegotiableQuoteCommentFragment
    }
    created_at
    created_by
    expiration_date
    history {
      ...NegotiableQuoteHistoryEntryFragment
    }
    historyV2 {
      ...NegotiableQuoteTemplateHistoryEntryFragment
    }
    is_min_max_qty_used
    is_virtual
    items {
      ...CartItemInterfaceFragment
    }
    max_order_commitment
    min_order_commitment
    name
    notifications {
      ...QuoteTemplateNotificationMessageFragment
    }
    prices {
      ...CartPricesFragment
    }
    reference_document_links {
      ...NegotiableQuoteReferenceDocumentLinkFragment
    }
    sales_rep_name
    shipping_addresses {
      ...NegotiableQuoteShippingAddressFragment
    }
    status
    template_id
    total_quantity
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": SubmitNegotiableQuoteTemplateForReviewInput}
```

##### Response

```json
{
  "data": {
    "submitNegotiableQuoteTemplateForReview": {
      "buyer": NegotiableQuoteUser,
      "comments": [NegotiableQuoteComment],
      "created_at": "abc123",
      "created_by": "xyz789",
      "expiration_date": "xyz789",
      "history": [NegotiableQuoteHistoryEntry],
      "historyV2": [NegotiableQuoteTemplateHistoryEntry],
      "is_min_max_qty_used": false,
      "is_virtual": true,
      "items": [CartItemInterface],
      "max_order_commitment": 987,
      "min_order_commitment": 987,
      "name": "abc123",
      "notifications": [QuoteTemplateNotificationMessage],
      "prices": CartPrices,
      "reference_document_links": [
        NegotiableQuoteReferenceDocumentLink
      ],
      "sales_rep_name": "abc123",
      "shipping_addresses": [
        NegotiableQuoteShippingAddress
      ],
      "status": "abc123",
      "template_id": 4,
      "total_quantity": 987.65,
      "uid": "4",
      "updated_at": "xyz789"
    }
  }
}
```

<HorizontalLine />

### subscribeEmailToNewsletter

Subscribe the specified email to the store's newsletter.

**Response:** [`SubscribeEmailToNewsletterOutput`](/reference/graphql/saas/types-q-s.md#subscribeemailtonewsletteroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `email` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The email address that will receive the store's newsletter. |

#### Example

##### Query

```graphql
mutation subscribeEmailToNewsletter($email: String!) {
  subscribeEmailToNewsletter(email: $email) {
    status
  }
}
```

##### Variables

```json
{"email": "abc123"}
```

##### Response

```json
{"data": {"subscribeEmailToNewsletter": {"status": "NOT_ACTIVE"}}}
```

<HorizontalLine />

### subscribeProductAlertPrice

Subscribe logged-in customer to price alert for a product.

**Response:** [`ProductAlertSubscriptionResult`](/reference/graphql/saas/types-k-p.md#productalertsubscriptionresult)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ProductAlertPriceInput!`](/reference/graphql/saas/types-k-p.md#productalertpriceinput) |  |

#### Example

##### Query

```graphql
mutation subscribeProductAlertPrice($input: ProductAlertPriceInput!) {
  subscribeProductAlertPrice(input: $input) {
    message
    success
  }
}
```

##### Variables

```json
{"input": ProductAlertPriceInput}
```

##### Response

```json
{
  "data": {
    "subscribeProductAlertPrice": {
      "message": "abc123",
      "success": true
    }
  }
}
```

<HorizontalLine />

### subscribeProductAlertStock

Subscribe logged-in customer to stock alert for a product.

**Response:** [`ProductAlertSubscriptionResult`](/reference/graphql/saas/types-k-p.md#productalertsubscriptionresult)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ProductAlertStockInput!`](/reference/graphql/saas/types-k-p.md#productalertstockinput) |  |

#### Example

##### Query

```graphql
mutation subscribeProductAlertStock($input: ProductAlertStockInput!) {
  subscribeProductAlertStock(input: $input) {
    message
    success
  }
}
```

##### Variables

```json
{"input": ProductAlertStockInput}
```

##### Response

```json
{
  "data": {
    "subscribeProductAlertStock": {
      "message": "xyz789",
      "success": true
    }
  }
}
```

<HorizontalLine />

### syncPaymentOrder

Synchronizes the payment order details for further payment processing

**Response:** [`Boolean`](/reference/graphql/saas/types-a-b.md#boolean)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`SyncPaymentOrderInput`](/reference/graphql/saas/types-q-s.md#syncpaymentorderinput) | Describes the variables needed to synchronize the payment order details |

#### Example

##### Query

```graphql
mutation syncPaymentOrder($input: SyncPaymentOrderInput) {
  syncPaymentOrder(input: $input)
}
```

##### Variables

```json
{"input": SyncPaymentOrderInput}
```

##### Response

```json
{"data": {"syncPaymentOrder": true}}
```

<HorizontalLine />

### unassignChildCompany

Unassign a child company from its parent company within the company relation hierarchy.

**Response:** [`UnassignChildCompanyOutput`](/reference/graphql/saas/types-t-z.md#unassignchildcompanyoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`UnassignChildCompanyInput!`](/reference/graphql/saas/types-t-z.md#unassignchildcompanyinput) | An input object that defines which company to unassign. |

#### Example

##### Query

```graphql
mutation unassignChildCompany($input: UnassignChildCompanyInput!) {
  unassignChildCompany(input: $input) {
    company_hierarchy {
      ...CompanyHierarchyFragment
    }
  }
}
```

##### Variables

```json
{"input": UnassignChildCompanyInput}
```

##### Response

```json
{
  "data": {
    "unassignChildCompany": {
      "company_hierarchy": CompanyHierarchy
    }
  }
}
```

<HorizontalLine />

### unsubscribeProductAlertPrice

Unsubscribe logged-in customer from price alert for a product.

**Response:** [`ProductAlertSubscriptionResult`](/reference/graphql/saas/types-k-p.md#productalertsubscriptionresult)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ProductAlertPriceInput!`](/reference/graphql/saas/types-k-p.md#productalertpriceinput) |  |

#### Example

##### Query

```graphql
mutation unsubscribeProductAlertPrice($input: ProductAlertPriceInput!) {
  unsubscribeProductAlertPrice(input: $input) {
    message
    success
  }
}
```

##### Variables

```json
{"input": ProductAlertPriceInput}
```

##### Response

```json
{
  "data": {
    "unsubscribeProductAlertPrice": {
      "message": "xyz789",
      "success": true
    }
  }
}
```

<HorizontalLine />

### unsubscribeProductAlertPriceAll

Unsubscribe logged-in customer from price alerts for all products.

**Response:** [`ProductAlertSubscriptionResult`](/reference/graphql/saas/types-k-p.md#productalertsubscriptionresult)

#### Example

##### Query

```graphql
mutation unsubscribeProductAlertPriceAll {
  unsubscribeProductAlertPriceAll {
    message
    success
  }
}
```

##### Response

```json
{
  "data": {
    "unsubscribeProductAlertPriceAll": {
      "message": "abc123",
      "success": true
    }
  }
}
```

<HorizontalLine />

### unsubscribeProductAlertStock

Unsubscribe logged-in customer from stock alert for a product.

**Response:** [`ProductAlertSubscriptionResult`](/reference/graphql/saas/types-k-p.md#productalertsubscriptionresult)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ProductAlertStockInput!`](/reference/graphql/saas/types-k-p.md#productalertstockinput) |  |

#### Example

##### Query

```graphql
mutation unsubscribeProductAlertStock($input: ProductAlertStockInput!) {
  unsubscribeProductAlertStock(input: $input) {
    message
    success
  }
}
```

##### Variables

```json
{"input": ProductAlertStockInput}
```

##### Response

```json
{
  "data": {
    "unsubscribeProductAlertStock": {
      "message": "xyz789",
      "success": false
    }
  }
}
```

<HorizontalLine />

### unsubscribeProductAlertStockAll

Unsubscribe logged-in customer from stock alerts for all products.

**Response:** [`ProductAlertSubscriptionResult`](/reference/graphql/saas/types-k-p.md#productalertsubscriptionresult)

#### Example

##### Query

```graphql
mutation unsubscribeProductAlertStockAll {
  unsubscribeProductAlertStockAll {
    message
    success
  }
}
```

##### Response

```json
{
  "data": {
    "unsubscribeProductAlertStockAll": {
      "message": "abc123",
      "success": true
    }
  }
}
```

<HorizontalLine />

### updateCartItems

Modify items in the cart.

**Response:** [`UpdateCartItemsOutput`](/reference/graphql/saas/types-t-z.md#updatecartitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`UpdateCartItemsInput`](/reference/graphql/saas/types-t-z.md#updatecartitemsinput) | An input object that defines products to be updated. |

#### Example

##### Query

```graphql
mutation updateCartItems($input: UpdateCartItemsInput) {
  updateCartItems(input: $input) {
    cart {
      ...CartFragment
    }
    errors {
      ...CartUserInputErrorFragment
    }
  }
}
```

##### Variables

```json
{"input": UpdateCartItemsInput}
```

##### Response

```json
{
  "data": {
    "updateCartItems": {
      "cart": Cart,
      "errors": [CartUserInputError]
    }
  }
}
```

<HorizontalLine />

### updateCompany

Update company information.

**Response:** [`UpdateCompanyOutput`](/reference/graphql/saas/types-t-z.md#updatecompanyoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyUpdateInput!`](/reference/graphql/saas/types-c-e.md#companyupdateinput) |  |

#### Example

##### Query

```graphql
mutation updateCompany($input: CompanyUpdateInput!) {
  updateCompany(input: $input) {
    company {
      ...CompanyFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyUpdateInput}
```

##### Response

```json
{"data": {"updateCompany": {"company": Company}}}
```

<HorizontalLine />

### updateCompanyAddress

Update an existing company address.

**Response:** [`CompanyAddress`](/reference/graphql/saas/types-c-e.md#companyaddress)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the company address to update. |
| `input` - [`CompanyAddressUpdateInput!`](/reference/graphql/saas/types-c-e.md#companyaddressupdateinput) | An input object that defines changes to the company address. |

#### Example

##### Query

```graphql
mutation updateCompanyAddress(
  $id: ID!,
  $input: CompanyAddressUpdateInput!
) {
  updateCompanyAddress(
    id: $id,
    input: $input
  ) {
    address_type
    city
    company
    company_id
    country_code
    custom_attributes {
      ...AttributeValueInterfaceFragment
    }
    extension_attributes {
      ...CustomerAddressAttributeFragment
    }
    fax
    firstname
    id
    is_default
    lastname
    middlename
    nickname
    postcode
    prefix
    region {
      ...CustomerAddressRegionFragment
    }
    region_id
    street
    suffix
    telephone
    vat_id
  }
}
```

##### Variables

```json
{
  "id": "4",
  "input": CompanyAddressUpdateInput
}
```

##### Response

```json
{
  "data": {
    "updateCompanyAddress": {
      "address_type": "BILLING",
      "city": "abc123",
      "company": "xyz789",
      "company_id": 4,
      "country_code": "AF",
      "custom_attributes": [AttributeValueInterface],
      "extension_attributes": [CustomerAddressAttribute],
      "fax": "abc123",
      "firstname": "abc123",
      "id": 4,
      "is_default": false,
      "lastname": "abc123",
      "middlename": "xyz789",
      "nickname": "xyz789",
      "postcode": "abc123",
      "prefix": "xyz789",
      "region": CustomerAddressRegion,
      "region_id": 123,
      "street": ["abc123"],
      "suffix": "xyz789",
      "telephone": "abc123",
      "vat_id": "xyz789"
    }
  }
}
```

<HorizontalLine />

### updateCompanyConfig

Update company configuration for the current company context.

**Response:** [`UpdateCompanyConfigOutput`](/reference/graphql/saas/types-t-z.md#updatecompanyconfigoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`UpdateCompanyConfigInput!`](/reference/graphql/saas/types-t-z.md#updatecompanyconfiginput) | An input object that defines company configuration changes. |

#### Example

##### Query

```graphql
mutation updateCompanyConfig($input: UpdateCompanyConfigInput!) {
  updateCompanyConfig(input: $input) {
    company {
      ...CompanyFragment
    }
  }
}
```

##### Variables

```json
{"input": UpdateCompanyConfigInput}
```

##### Response

```json
{"data": {"updateCompanyConfig": {"company": Company}}}
```

<HorizontalLine />

### updateCompanyRole

Update company role information.

**Response:** [`UpdateCompanyRoleOutput`](/reference/graphql/saas/types-t-z.md#updatecompanyroleoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyRoleUpdateInput!`](/reference/graphql/saas/types-c-e.md#companyroleupdateinput) |  |

#### Example

##### Query

```graphql
mutation updateCompanyRole($input: CompanyRoleUpdateInput!) {
  updateCompanyRole(input: $input) {
    role {
      ...CompanyRoleFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyRoleUpdateInput}
```

##### Response

```json
{"data": {"updateCompanyRole": {"role": CompanyRole}}}
```

<HorizontalLine />

### updateCompanyStructure

Change the parent node of a company team within the current company context.

**Response:** [`UpdateCompanyStructureOutput`](/reference/graphql/saas/types-t-z.md#updatecompanystructureoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyStructureUpdateInput!`](/reference/graphql/saas/types-c-e.md#companystructureupdateinput) |  |

#### Example

##### Query

```graphql
mutation updateCompanyStructure($input: CompanyStructureUpdateInput!) {
  updateCompanyStructure(input: $input) {
    company {
      ...CompanyFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyStructureUpdateInput}
```

##### Response

```json
{"data": {"updateCompanyStructure": {"company": Company}}}
```

<HorizontalLine />

### updateCompanyTeam

Update company team data.

**Response:** [`UpdateCompanyTeamOutput`](/reference/graphql/saas/types-t-z.md#updatecompanyteamoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyTeamUpdateInput!`](/reference/graphql/saas/types-c-e.md#companyteamupdateinput) |  |

#### Example

##### Query

```graphql
mutation updateCompanyTeam($input: CompanyTeamUpdateInput!) {
  updateCompanyTeam(input: $input) {
    team {
      ...CompanyTeamFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyTeamUpdateInput}
```

##### Response

```json
{"data": {"updateCompanyTeam": {"team": CompanyTeam}}}
```

<HorizontalLine />

### updateCompanyUser

Update an existing company user.

**Response:** [`UpdateCompanyUserOutput`](/reference/graphql/saas/types-t-z.md#updatecompanyuseroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CompanyUserUpdateInput!`](/reference/graphql/saas/types-c-e.md#companyuserupdateinput) |  |

#### Example

##### Query

```graphql
mutation updateCompanyUser($input: CompanyUserUpdateInput!) {
  updateCompanyUser(input: $input) {
    user {
      ...CustomerFragment
    }
  }
}
```

##### Variables

```json
{"input": CompanyUserUpdateInput}
```

##### Response

```json
{"data": {"updateCompanyUser": {"user": Customer}}}
```

<HorizontalLine />

### updateCustomerAddress

*Deprecated*

Use `updateCustomerAddressV2` instead.

Update the billing or shipping address of a customer or guest.

**Response:** [`CustomerAddress`](/reference/graphql/saas/types-c-e.md#customeraddress)

#### Arguments

| Name | Description |
|------|-------------|
| `id` - [`Int!`](/reference/graphql/saas/types-f-i.md#int) | The ID assigned to the customer address. |
| `input` - [`CustomerAddressInput`](/reference/graphql/saas/types-c-e.md#customeraddressinput) | An input object that contains changes to the customer address. |

#### Example

##### Query

```graphql
mutation updateCustomerAddress(
  $id: Int!,
  $input: CustomerAddressInput
) {
  updateCustomerAddress(
    id: $id,
    input: $input
  ) {
    city
    company
    country_code
    custom_attributesV2 {
      ...AttributeValueInterfaceFragment
    }
    default_billing
    default_shipping
    extension_attributes {
      ...CustomerAddressAttributeFragment
    }
    fax
    firstname
    id
    lastname
    middlename
    postcode
    prefix
    region {
      ...CustomerAddressRegionFragment
    }
    region_id
    street
    suffix
    telephone
    uid
    vat_id
  }
}
```

##### Variables

```json
{"id": 123, "input": CustomerAddressInput}
```

##### Response

```json
{
  "data": {
    "updateCustomerAddress": {
      "city": "abc123",
      "company": "xyz789",
      "country_code": "AF",
      "custom_attributesV2": [AttributeValueInterface],
      "default_billing": true,
      "default_shipping": false,
      "extension_attributes": [CustomerAddressAttribute],
      "fax": "xyz789",
      "firstname": "abc123",
      "id": 987,
      "lastname": "xyz789",
      "middlename": "abc123",
      "postcode": "xyz789",
      "prefix": "abc123",
      "region": CustomerAddressRegion,
      "region_id": 123,
      "street": ["abc123"],
      "suffix": "abc123",
      "telephone": "xyz789",
      "uid": 4,
      "vat_id": "xyz789"
    }
  }
}
```

<HorizontalLine />

### updateCustomerAddressV2

Update the billing or shipping address of a customer or guest.

**Response:** [`CustomerAddress`](/reference/graphql/saas/types-c-e.md#customeraddress)

#### Arguments

| Name | Description |
|------|-------------|
| `uid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the customer address. |
| `input` - [`CustomerAddressInput`](/reference/graphql/saas/types-c-e.md#customeraddressinput) | An input object that contains changes to the customer address. |

#### Example

##### Query

```graphql
mutation updateCustomerAddressV2(
  $uid: ID!,
  $input: CustomerAddressInput
) {
  updateCustomerAddressV2(
    uid: $uid,
    input: $input
  ) {
    city
    company
    country_code
    custom_attributesV2 {
      ...AttributeValueInterfaceFragment
    }
    default_billing
    default_shipping
    extension_attributes {
      ...CustomerAddressAttributeFragment
    }
    fax
    firstname
    id
    lastname
    middlename
    postcode
    prefix
    region {
      ...CustomerAddressRegionFragment
    }
    region_id
    street
    suffix
    telephone
    uid
    vat_id
  }
}
```

##### Variables

```json
{"uid": 4, "input": CustomerAddressInput}
```

##### Response

```json
{
  "data": {
    "updateCustomerAddressV2": {
      "city": "abc123",
      "company": "xyz789",
      "country_code": "AF",
      "custom_attributesV2": [AttributeValueInterface],
      "default_billing": true,
      "default_shipping": false,
      "extension_attributes": [CustomerAddressAttribute],
      "fax": "xyz789",
      "firstname": "abc123",
      "id": 123,
      "lastname": "xyz789",
      "middlename": "abc123",
      "postcode": "abc123",
      "prefix": "abc123",
      "region": CustomerAddressRegion,
      "region_id": 987,
      "street": ["xyz789"],
      "suffix": "xyz789",
      "telephone": "xyz789",
      "uid": "4",
      "vat_id": "abc123"
    }
  }
}
```

<HorizontalLine />

### updateCustomerEmail

Change the email address for the logged-in customer.

**Response:** [`CustomerOutput`](/reference/graphql/saas/types-c-e.md#customeroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `email` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's email address. |
| `password` - [`String!`](/reference/graphql/saas/types-q-s.md#string) | The customer's password. |

#### Example

##### Query

```graphql
mutation updateCustomerEmail(
  $email: String!,
  $password: String!
) {
  updateCustomerEmail(
    email: $email,
    password: $password
  ) {
    customer {
      ...CustomerFragment
    }
  }
}
```

##### Variables

```json
{
  "email": "xyz789",
  "password": "xyz789"
}
```

##### Response

```json
{"data": {"updateCustomerEmail": {"customer": Customer}}}
```

<HorizontalLine />

### updateCustomerV2

Update the customer's personal information.

**Response:** [`CustomerOutput`](/reference/graphql/saas/types-c-e.md#customeroutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`CustomerUpdateInput!`](/reference/graphql/saas/types-c-e.md#customerupdateinput) | An input object that defines the customer characteristics to update. |

#### Example

##### Query

```graphql
mutation updateCustomerV2($input: CustomerUpdateInput!) {
  updateCustomerV2(input: $input) {
    customer {
      ...CustomerFragment
    }
  }
}
```

##### Variables

```json
{"input": CustomerUpdateInput}
```

##### Response

```json
{"data": {"updateCustomerV2": {"customer": Customer}}}
```

<HorizontalLine />

### updateGiftRegistry

Update the specified gift registry.

**Response:** [`UpdateGiftRegistryOutput`](/reference/graphql/saas/types-t-z.md#updategiftregistryoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of an existing gift registry. |
| `giftRegistry` - [`UpdateGiftRegistryInput!`](/reference/graphql/saas/types-t-z.md#updategiftregistryinput) | An input object that defines which fields to update. |

#### Example

##### Query

```graphql
mutation updateGiftRegistry(
  $giftRegistryUid: ID!,
  $giftRegistry: UpdateGiftRegistryInput!
) {
  updateGiftRegistry(
    giftRegistryUid: $giftRegistryUid,
    giftRegistry: $giftRegistry
  ) {
    gift_registry {
      ...GiftRegistryFragment
    }
  }
}
```

##### Variables

```json
{
  "giftRegistryUid": "4",
  "giftRegistry": UpdateGiftRegistryInput
}
```

##### Response

```json
{
  "data": {
    "updateGiftRegistry": {"gift_registry": GiftRegistry}
  }
}
```

<HorizontalLine />

### updateGiftRegistryItems

Update the specified items in the gift registry.

**Response:** [`UpdateGiftRegistryItemsOutput`](/reference/graphql/saas/types-t-z.md#updategiftregistryitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the gift registry. |
| `items` - [`[UpdateGiftRegistryItemInput!]!`](/reference/graphql/saas/types-t-z.md#updategiftregistryiteminput) | An array of items to be updated. |

#### Example

##### Query

```graphql
mutation updateGiftRegistryItems(
  $giftRegistryUid: ID!,
  $items: [UpdateGiftRegistryItemInput!]!
) {
  updateGiftRegistryItems(
    giftRegistryUid: $giftRegistryUid,
    items: $items
  ) {
    gift_registry {
      ...GiftRegistryFragment
    }
  }
}
```

##### Variables

```json
{
  "giftRegistryUid": "4",
  "items": [UpdateGiftRegistryItemInput]
}
```

##### Response

```json
{
  "data": {
    "updateGiftRegistryItems": {
      "gift_registry": GiftRegistry
    }
  }
}
```

<HorizontalLine />

### updateGiftRegistryRegistrants

Modify the properties of one or more gift registry registrants.

**Response:** [`UpdateGiftRegistryRegistrantsOutput`](/reference/graphql/saas/types-t-z.md#updategiftregistryregistrantsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `giftRegistryUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the gift registry. |
| `registrants` - [`[UpdateGiftRegistryRegistrantInput!]!`](/reference/graphql/saas/types-t-z.md#updategiftregistryregistrantinput) | An array of registrants to update. |

#### Example

##### Query

```graphql
mutation updateGiftRegistryRegistrants(
  $giftRegistryUid: ID!,
  $registrants: [UpdateGiftRegistryRegistrantInput!]!
) {
  updateGiftRegistryRegistrants(
    giftRegistryUid: $giftRegistryUid,
    registrants: $registrants
  ) {
    gift_registry {
      ...GiftRegistryFragment
    }
  }
}
```

##### Variables

```json
{
  "giftRegistryUid": "4",
  "registrants": [UpdateGiftRegistryRegistrantInput]
}
```

##### Response

```json
{
  "data": {
    "updateGiftRegistryRegistrants": {
      "gift_registry": GiftRegistry
    }
  }
}
```

<HorizontalLine />

### updateNegotiableQuoteQuantities

Change the quantity of one or more items in an existing negotiable quote.

**Response:** [`UpdateNegotiableQuoteItemsQuantityOutput`](/reference/graphql/saas/types-t-z.md#updatenegotiablequoteitemsquantityoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`UpdateNegotiableQuoteQuantitiesInput!`](/reference/graphql/saas/types-t-z.md#updatenegotiablequotequantitiesinput) | An input object that changes the quantity of one or more items in a negotiable quote. |

#### Example

##### Query

```graphql
mutation updateNegotiableQuoteQuantities($input: UpdateNegotiableQuoteQuantitiesInput!) {
  updateNegotiableQuoteQuantities(input: $input) {
    quote {
      ...NegotiableQuoteFragment
    }
  }
}
```

##### Variables

```json
{"input": UpdateNegotiableQuoteQuantitiesInput}
```

##### Response

```json
{
  "data": {
    "updateNegotiableQuoteQuantities": {
      "quote": NegotiableQuote
    }
  }
}
```

<HorizontalLine />

### updateNegotiableQuoteTemplateQuantities

Change the quantity of one or more items in an existing negotiable quote template.

**Response:** [`UpdateNegotiableQuoteTemplateItemsQuantityOutput`](/reference/graphql/saas/types-t-z.md#updatenegotiablequotetemplateitemsquantityoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`UpdateNegotiableQuoteTemplateQuantitiesInput!`](/reference/graphql/saas/types-t-z.md#updatenegotiablequotetemplatequantitiesinput) | An input object that changes the quantity of one or more items in a negotiable quote template. |

#### Example

##### Query

```graphql
mutation updateNegotiableQuoteTemplateQuantities($input: UpdateNegotiableQuoteTemplateQuantitiesInput!) {
  updateNegotiableQuoteTemplateQuantities(input: $input) {
    quote_template {
      ...NegotiableQuoteTemplateFragment
    }
  }
}
```

##### Variables

```json
{"input": UpdateNegotiableQuoteTemplateQuantitiesInput}
```

##### Response

```json
{
  "data": {
    "updateNegotiableQuoteTemplateQuantities": {
      "quote_template": NegotiableQuoteTemplate
    }
  }
}
```

<HorizontalLine />

### updateProductsInWishlist

Update one or more products in the specified wish list.

**Response:** [`UpdateProductsInWishlistOutput`](/reference/graphql/saas/types-t-z.md#updateproductsinwishlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `wishlistId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of a wish list. |
| `wishlistItems` - [`[WishlistItemUpdateInput!]!`](/reference/graphql/saas/types-t-z.md#wishlistitemupdateinput) | An array of items to be updated. |

#### Example

##### Query

```graphql
mutation updateProductsInWishlist(
  $wishlistId: ID!,
  $wishlistItems: [WishlistItemUpdateInput!]!
) {
  updateProductsInWishlist(
    wishlistId: $wishlistId,
    wishlistItems: $wishlistItems
  ) {
    user_errors {
      ...WishListUserInputErrorFragment
    }
    wishlist {
      ...WishlistFragment
    }
  }
}
```

##### Variables

```json
{
  "wishlistId": "4",
  "wishlistItems": [WishlistItemUpdateInput]
}
```

##### Response

```json
{
  "data": {
    "updateProductsInWishlist": {
      "user_errors": [WishListUserInputError],
      "wishlist": Wishlist
    }
  }
}
```

<HorizontalLine />

### updatePurchaseOrderApprovalRule

Update existing purchase order approval rules.

**Response:** [`PurchaseOrderApprovalRule`](/reference/graphql/saas/types-k-p.md#purchaseorderapprovalrule)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`UpdatePurchaseOrderApprovalRuleInput!`](/reference/graphql/saas/types-t-z.md#updatepurchaseorderapprovalruleinput) |  |

#### Example

##### Query

```graphql
mutation updatePurchaseOrderApprovalRule($input: UpdatePurchaseOrderApprovalRuleInput!) {
  updatePurchaseOrderApprovalRule(input: $input) {
    applies_to_roles {
      ...CompanyRoleFragment
    }
    approver_roles {
      ...CompanyRoleFragment
    }
    condition {
      ...PurchaseOrderApprovalRuleConditionInterfaceFragment
    }
    created_at
    created_by
    description
    name
    status
    uid
    updated_at
  }
}
```

##### Variables

```json
{"input": UpdatePurchaseOrderApprovalRuleInput}
```

##### Response

```json
{
  "data": {
    "updatePurchaseOrderApprovalRule": {
      "applies_to_roles": [CompanyRole],
      "approver_roles": [CompanyRole],
      "condition": PurchaseOrderApprovalRuleConditionInterface,
      "created_at": "abc123",
      "created_by": "abc123",
      "description": "xyz789",
      "name": "xyz789",
      "status": "ENABLED",
      "uid": 4,
      "updated_at": "abc123"
    }
  }
}
```

<HorizontalLine />

### updateRequisitionList

Rename a requisition list and change its description.

**Response:** [`UpdateRequisitionListOutput`](/reference/graphql/saas/types-t-z.md#updaterequisitionlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `requisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the requisition list. |
| `input` - [`UpdateRequisitionListInput`](/reference/graphql/saas/types-t-z.md#updaterequisitionlistinput) |  |

#### Example

##### Query

```graphql
mutation updateRequisitionList(
  $requisitionListUid: ID!,
  $input: UpdateRequisitionListInput
) {
  updateRequisitionList(
    requisitionListUid: $requisitionListUid,
    input: $input
  ) {
    requisition_list {
      ...RequisitionListFragment
    }
  }
}
```

##### Variables

```json
{
  "requisitionListUid": "4",
  "input": UpdateRequisitionListInput
}
```

##### Response

```json
{
  "data": {
    "updateRequisitionList": {
      "requisition_list": RequisitionList
    }
  }
}
```

<HorizontalLine />

### updateRequisitionListItems

Update items in a requisition list.

**Response:** [`UpdateRequisitionListItemsOutput`](/reference/graphql/saas/types-t-z.md#updaterequisitionlistitemsoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `requisitionListUid` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The unique ID of the requisition list. |
| `requisitionListItems` - [`[UpdateRequisitionListItemsInput!]!`](/reference/graphql/saas/types-t-z.md#updaterequisitionlistitemsinput) | Items to be updated in the requisition list. |

#### Example

##### Query

```graphql
mutation updateRequisitionListItems(
  $requisitionListUid: ID!,
  $requisitionListItems: [UpdateRequisitionListItemsInput!]!
) {
  updateRequisitionListItems(
    requisitionListUid: $requisitionListUid,
    requisitionListItems: $requisitionListItems
  ) {
    requisition_list {
      ...RequisitionListFragment
    }
  }
}
```

##### Variables

```json
{
  "requisitionListUid": "4",
  "requisitionListItems": [
    UpdateRequisitionListItemsInput
  ]
}
```

##### Response

```json
{
  "data": {
    "updateRequisitionListItems": {
      "requisition_list": RequisitionList
    }
  }
}
```

<HorizontalLine />

### updateWishlist

Change the name and visibility of the specified wish list.

**Response:** [`UpdateWishlistOutput`](/reference/graphql/saas/types-t-z.md#updatewishlistoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `wishlistId` - [`ID!`](/reference/graphql/saas/types-f-i.md#id) | The ID of the wish list to update. |
| `name` - [`String`](/reference/graphql/saas/types-q-s.md#string) | The name assigned to the wish list. |
| `visibility` - [`WishlistVisibilityEnum`](/reference/graphql/saas/types-t-z.md#wishlistvisibilityenum) | Indicates the visibility of the wish list. |

#### Example

##### Query

```graphql
mutation updateWishlist(
  $wishlistId: ID!,
  $name: String,
  $visibility: WishlistVisibilityEnum
) {
  updateWishlist(
    wishlistId: $wishlistId,
    name: $name,
    visibility: $visibility
  ) {
    name
    uid
    visibility
  }
}
```

##### Variables

```json
{
  "wishlistId": 4,
  "name": "xyz789",
  "visibility": "PUBLIC"
}
```

##### Response

```json
{
  "data": {
    "updateWishlist": {
      "name": "xyz789",
      "uid": 4,
      "visibility": "PUBLIC"
    }
  }
}
```

<HorizontalLine />

### validatePurchaseOrders

Validate purchase orders.

**Response:** [`ValidatePurchaseOrdersOutput`](/reference/graphql/saas/types-t-z.md#validatepurchaseordersoutput)

#### Arguments

| Name | Description |
|------|-------------|
| `input` - [`ValidatePurchaseOrdersInput!`](/reference/graphql/saas/types-t-z.md#validatepurchaseordersinput) |  |

#### Example

##### Query

```graphql
mutation validatePurchaseOrders($input: ValidatePurchaseOrdersInput!) {
  validatePurchaseOrders(input: $input) {
    errors {
      ...ValidatePurchaseOrderErrorFragment
    }
    purchase_orders {
      ...PurchaseOrderFragment
    }
  }
}
```

##### Variables

```json
{"input": ValidatePurchaseOrdersInput}
```

##### Response

```json
{
  "data": {
    "validatePurchaseOrders": {
      "errors": [ValidatePurchaseOrderError],
      "purchase_orders": [PurchaseOrder]
    }
  }
}
```
