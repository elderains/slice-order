---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order tutorials
nav_order: 6
# tags used by AI files
description: PUT an order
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
    - PUT /orders
version: "v1.0"
last_updated: "2026-12-08"
# vale  on
# markdownlint-enable
---
# Tutorial - Update an Order

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

If there is an occasion where you need to fully
replace an order resource, you can do so
using this tutorial.

Note that fields omitted using this method can result
in unintentionally clearing properties and may cause
validation errors. Consider the `PATCH` method for
smaller updates to specific properties, as omitted
fields remain unchanged.

**In this tutorial, you'll learn**:

- How to overwrite an entire `order` resource
using the `PUT` method.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: PUT or replace an order's information

1. Before you attempt the request for the order info
you need to have the ID number if you don't already.
To get an ID number, see the [List all orders tutorial](get-all-orders-tutorial.md).

2. Overwrite an existing `order` resource by specifying
the order's `id` and providing new property values.

Use the following `curl` command, substituting
your actual server URL for
`{server_url}`, the order `id` for `{id}`,
and `property` and `value` for the information
you need to change:

    ```bash
    curl -X PUT http://{server_id}/orders/{id} \
         -H "Content-Type: application/json" \
        -d '{
            "property1": "value1",
            "property2": "value2"
            }'
    ```

**Example request:**

    ```bash
    curl -X PUT http://localhost:3000/orders/ord_000005 \
     -H "Content-Type: application/json" \
     -d '{
        "id": "ord_000005",
        "order_id": "ord_000005",
        "status": "preparing",
        "store_id": "st_105",
        "type": "delivery",
        "items": [
            {
            "sku": "pepperoni_classic",
            "size": "large",
            "qty": 2,
            "toppings": [
                "extra_cheese"
            ],
            "line_total": 24
            }
        ],
        "subtotal": 24,
        "delivery_fee": 2,
        "total": 26,
        "eta_minutes": 30,
        "scheduled_for": "null",
        "created_at": "2026-12-08T19:42:10Z"
        }'
    ```

3. Review the response and confirm the correct properties
were updated and nothing was omitted. In the example above,
the address, delivery fee, and hours were updated.

    ```json
    {
    "id": "ord_000005",
    "order_id": "ord_000005",
    "status": "preparing",
    "store_id": "st_105",
    "type": "delivery",
    "items": [
        {
        "sku": "pepperoni_classic",
        "size": "large",
        "qty": 2,
        "toppings": [
            "extra_cheese"
        ],
        "line_total": 24
        }
    ],
    "subtotal": 24,
    "delivery_fee": 2,
    "total": 26,
    "eta_minutes": 30,
    "scheduled_for": "null",
    "created_at": "2026-12-08T19:42:10Z"
        }
    ```

## Wrap-up and next steps

Well done &mdash; you replaced an existing order's
information by sending a `PUT` request.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**Update an order >**](edit-an-order-tutorial.md)

- [**`Order` API reference >**](../api/order.md)

## Troubleshooting

- Ensure you have the correct ID number when sending the
`PUT` request, or you can update the wrong `order`.
- **Couldn't resolve host error**: make sure you input your
server URL into the command correctly.
- **Returned a response of `{}`**: make sure you input the
correct ID number, as you may have entered one that doesn't
exist.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
