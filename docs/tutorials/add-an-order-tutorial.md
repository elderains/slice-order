---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order tutorials
nav_order: 1
# tags used by AI files
description: Add an order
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
    - POST /orders
version: "v1.0"
last_updated: "2026-12-08"
# vale  on
# markdownlint-enable
---
# Tutorial - Create an Order

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How add [orders](../api/order.md)
to the API.

The `POST` method utilized here allows you to create
new `order` resources in the service as customers
place their pizza orders.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: Input the order's properties

1. Copy and paste the code sample below into an editor
of your choice and edit or replace the values with
correct ones for a new order.

For a description of each property, see the [`order` reference](../api/order.md).
Make sure you give the new `order` a unique `id`
that is shared by the `order_id`.

```json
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
      "delivery_fee": null,
      "total": 22,
      "eta_minutes": 30,
      "scheduled_for": "18:00",
      "created_at": "2026-12-06T19:42:10Z"
```

## Step 2: Send your Request

1. Make sure your local service is running, or start it by using this command, if it's not.

    ```shell
    cd <your-github-workspace>/slice-order/api
    json-server -w pizzaSlicedb.json
    ```

2. `POST` a new order with the following `curl`
command, substituting your actual server URL for
`{server_url}` and your own order's values:

    ```bash
    curl -X POST {server_url}/orders \
    -H "Content-Type: application/json" \
    -d '
    {
     # paste your order properties/values here
    }'
    ```

3. The response body will confirm the request was
received. Note that the values should be the same
as you used in your **Request body**. It should
look similar to this:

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
      "delivery_fee": null,
      "total": 22,
      "eta_minutes": 30,
      "scheduled_for": "18:00",
      "created_at": "2026-12-06T19:42:10Z"  
    }
    ```

## Wrap-up and next steps

Rad &mdash; you added a new `order` by
sending a `POST` request.

In the future, if you'd like to make changes to an
order, see the **[Update an order tutorial](edit-an-order-tutorial.md)**.

If you encountered an error, refer to the
**Troubleshooting** section below.

### Related tutorials

- [**List all orders tutorial >**](get-all-orders-tutorial.md)

## Troubleshooting

- **Returned a response of `>`**: make sure you included the `
at the end of the command.

- **Could not connect to server**: make sure you input your
own **server url** where noted in the command.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
