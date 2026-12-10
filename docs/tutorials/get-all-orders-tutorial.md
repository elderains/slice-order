---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order tutorials
nav_order: 2
# tags used by AI files
description: Get all `order` resources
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
# Tutorial - List All Orders

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How to look up all SliceOrder pizza orders.

The `GET` method utilized here allows you to retrieve
a list of `orders` in the service.

This can be useful for generating reports,
predicting inventory needs, monitoring
trends in pizza preferences, etc.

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
`{server_url}`:

    ```bash
    curl {server_url}/orders
    ```

The response should be a list of `orders` and their
associated properties, like ID, status, store ID, type
pizza items, price totals, etc.:

```json
 {
    "id": "ord_8f3a21",
    "order_id": "ord_8f3a21",
    "status": "preparing",
    "store_id": "st_104",
    "type": "delivery",
    "items": [
    {
        "sku": "margherita",
        "size": "large",
        "qty": 1,
        "toppings": [],
        "line_total": 12.5
    }
    ],
    "subtotal": 12.5,
    "delivery_fee": 2,
    "total": 14.5,
    "eta_minutes": 35,
    "scheduled_for": null,
    "created_at": "2026-11-10T19:42:10Z"
  },
  {
    "id": "ord_2c7d90",
    "order_id": "ord_2c7d90",
    "status": "preparing",
    "store_id": "st_102",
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

Groovy &mdash; you retrieved a list of `orders`.

In the future, if you'd like to request the information
for a *specific* order, try the **[Retrieve an order by ID tutorial](get-an-order-by-id-tutorial.md)**.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**Add your first order >**](add-an-order-tutorial.md)

- [**Update an order tutorial >**](edit-a-order-tutorial.md)

## Troubleshooting

- **Returned a response of `{}`**: make sure you input
the command correctly, and didn't misspell "orders".

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
