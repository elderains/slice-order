---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order tutorials
nav_order: 4
# tags used by AI files
description: PATCH an order
topic_type: tutorial
tags:
    - api
categories: 
    - tutorial
ai_relevance: high
importance: 6
prerequisites: 
    - /quickstart
related_pages: []
examples: []
api_endpoints: 
    - PATCH /orders
version: "v1.0"
last_updated: "2026-12-08"
# vale  on
# markdownlint-enable
---
# Tutorial - Update an Order

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

There may be occasions where you need to update
an order per a customer request or due to a mistake.

**In this tutorial, you'll learn**:

- How to update the opening time for a specific order
using the `PATCH` method.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: PATCH or edit an order's information

1. Before you attempt the request for the order info
you need to have the ID number if you don't already.
To get an ID number, see the [List all orders tutorial](get-all-orders-tutorial.md).

2. Update an existing `order` resource by specifying
the order's `id` and providing a new property
(or properties) value.

Use the following `curl` command, substituting
your actual server URL for
`{server_url}`, the order `id` for `{id}`,
and `property` and `value` for the information
you need to change:

    ```bash
    curl -X PATCH http://{server_id}/orders/{id} \
         -H "Content-Type: application/json" \
        -d '{"property": "value"}'
    ```

**Example request:**

    ```bash
    curl -X PATCH http://localhost:3000/orders/ord_000005 \
         -H "Content-Type: application/json" \
         -d '{"items": {"toppings":"pepperoni"}}'
    ```

3. Review the response and confirm the correct properties
were updated. In the example above, the response body
would reflect a `toppings` value of `pepperoni`.

    ```json
    {
    "id": "ord_000005",
      "order_id": "ord_000005",
      "status": "ready_for_pickup",
      "store_id": "st_105",
      "type": "pickup",
      "items": [
        {
          "sku": "margherita",
          "size": "medium",
          "qty": 2,
          "toppings": [
            "pepperoni"
          ],
          "line_total": 22
        }
      ],
      "subtotal": 22,
      "delivery_fee": 2,
      "total": 24,
      "eta_minutes": 30,
      "scheduled_for": null,
      "created_at": "2026-12-06T19:42:10Z"
    }
    ```

## Wrap-up and next steps

Amazing &mdash; you edited an existing order's
information by sending a `PATCH` request.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**Add your first order >**](add-an-order-tutorial.md)

- [**`Order` API reference >**](../api/order.md)

## Troubleshooting

- Ensure you have the correct ID number when sending the
`PATCH` request, or you can update the wrong `order`.
- If the response includes a new, unexpected value, you
likely mistyped the property (this refers to `open` in the example above) and added a new property.
- **Couldn't resolve host error**: make sure you input your
server URL into the command correctly.
- **Returned a response of `{}`**: make sure you input the
correct ID number, as you may have entered one that doesn't
exist.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
