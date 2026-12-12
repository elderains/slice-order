---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order tutorials
nav_order: 5
# tags used by AI files
description: List orders according to status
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
last_updated: "2026-12-11"
# vale  on
# markdownlint-enable
---
# List Orders by status

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How to look up all SliceOrder pizza `orders`
assigned a specific `status`.

The `GET` method combined with a query
parameter allows you to retrieve
a filtered list of `orders` in the service.

This can be useful for when you need to see
a list of `received` orders that are awaiting
preparation, `prepared` orders that need to be
picked up or delivered, etc.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: Get the list of orders

1. Make sure your local service is running, or start it by using this command, if it's not.

    ```shell
    cd <your-github-workspace>/slice-order/api
    json-server -w pizzaSlicedb.json
    ```

2. Request a list of orders
with the following `curl` command, substituting
your actual server URL for
`{server_url}` and the `{status}` for an eligible
value. See the [`order` API reference](../api/order.md#resource-properties)
for a list of properties and values.

    ```bash
    curl http://{server_url}/orders?status={status_value}
    ```

The response should be a list of `orders`
whose `status` value matches what you put
in the request. In this example, the
value is `received`:

```json
   {
    "id": "ord_2c7d90",
    "order_id": "ord_2c7d90",
    "status": "received",
    "store_id": "st_104",
    "type": "pickup",
    "items": [
      {
        "sku": "build_your_own",
        "size": "medium",
        "qty": 2,
        "toppings": [
          "mushrooms",
          "extra_cheese"
        ],
        "line_total": 25.5
      }
    ],
    "subtotal": 25.5,
    "delivery_fee": 0,
    "total": 25.5,
    "eta_minutes": 20,
    "scheduled_for": null,
    "created_at": "2026-11-10T19:15:30Z"
  }
```

## Wrap-up and next steps

Fabulous &mdash; you retrieved a list of `orders`
according to their status.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**Add your first order >**](add-an-order-tutorial.md)

- [**Update an order tutorial >**](edit-an-order-tutorial.md)

## Troubleshooting

- **Returned a response of `{}`**: make sure you input
the command correctly, and didn't misspell "orders".

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../api-reference.md)
| Copyright &copy; elderains
