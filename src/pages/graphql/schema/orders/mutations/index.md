---
title: Order mutations
description: Use order mutations to cancel orders, reorder items, and create and manage returns.
---

# Orders mutations

Order mutations support cancellation, reordering and returns. Use [`cancelOrder`](cancel-order.md) for the existing whole-order cancellation workflow. In Adobe Commerce as a Cloud Service only, [`cancelOrderItems`](cancel-order-items.md) cancels selected eligible parent-item quantities.

The [`reorderItems` mutation](reorder-items.md) adds items from an earlier order to a cart. Use [`requestReturn`](request-return.md) to initiate a return (RMA). You can subsequently add or remove shipment tracking information or add a comment to the RMA.
