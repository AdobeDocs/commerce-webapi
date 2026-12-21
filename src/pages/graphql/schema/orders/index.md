---
title: Orders
description: Manage order cancellation, reordering and returns, and query a customer's order history.
---

# Orders

The Orders mutations manage cancellation, reordering and returns. Use [`cancelOrder`](mutations/cancel-order.md) for whole-order cancellation or, in Adobe Commerce as a Cloud Service only, [`cancelOrderItems`](mutations/cancel-order-items.md) for selected eligible quantities. The [`reorderItems` mutation](mutations/reorder-items.md) enables a customer to place the contents of a previous order into their cart.

The interfaces allow you to access details about a customer's order history. In Adobe Commerce as a Cloud Service, [`OrderItemInterface.cancellation`](interfaces/order-item.md#cancellation-availability) also provides read-only item cancellation eligibility.
