---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order tutorials
nav_order: 3
# tags used by AI files
description: Get an order by ID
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
    - GET /orders
version: "v1.0"
last_updated: "2026-12-08"
# vale  on
# markdownlint-enable
---
# Tutorial - Retrieve an Order by ID

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How to look up a specific order.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: GET the order information

Before you attempt the request for the order info,
you need to have the ID number if you don't already.
To get an ID number, see the [List all orders tutorial](get-all-orders-tutorial.md).
At that point, you'll have the order information anyway,
but in the future if you know the order ID number, you can
retrieve the information by following below:

1. Request the order information with the curl
command below, substituting `{server_url}` for your
server and `{id}` for the order you need info for:

    ```bash
    curl -G -H "Accept: application/json" \
    --url "http://{server_url}/orders/{id}"
    ```

    **Example Request**

     ```bash
    curl -G -H "Accept: application/json" \
    --url "http://localhost:3000/orders/ord_000005"
    ```

2. The response should include the information
for the order `id` you specified in the request,
similar to this example:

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
            "extra_cheese"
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

Incredible &mdash; you retrieved an order's
information using the  `GET` method.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**List all orders tutorial >**](get-all-orders-tutorial.md)

- [**Order API reference >**](../api/order.md)

## Troubleshooting

- **Couldn't resolve host error**: make sure you input your
server URL into the command correctly.
- **Returned a response of `{}`**: make sure you input the
correct ID number, as you may have entered one that doesn't
exist.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
