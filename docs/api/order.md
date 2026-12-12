---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
nav_order: 3
parent: API Reference
has_children: true
has_toc: false
# tags used by AI files
description: Information about the `order` resource
topic_type: reference
tags: 
    - api
categories:
    - api-reference
ai_relevance: high
importance: 8
prerequisites: 
    - /docs/quickstart
related_pages: 
    - get-orders
    - add-order
examples: []
api_endpoints: 
    - /orders
version: "v1.0"
last_updated: "2026-12-06"
# vale  on
# markdownlint-enable
---

# `order` resource

Base endpoint:

```shell
{server_url}/orders
```

Contains information about the `orders` resource of the API.

An `order` contains all necessary information about
a pizza order:

* Order identication numbers

* Order status and ETA

* Associated store ID

* Order type (delivery or pickup)

* Items in the order

* Order cost totals and fees

Before you can create an `order` resource in the service,
you must have an existing `store` resource to assign it to.

Learn more about the [store](/store.md) resource.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/orders` | List all orders |
| POST | `/orders` | Create aa order |
| GET | `/orders/{id}` | List a specific order |
| PATCH | `/orders/{id}` | Update an order |
| PUT | `/orders/{id}` | Overwrite an order |
| DELETE | `/orders/{id}` | Delete an order |

## Resource properties

| Property name | Type | Description |
| ------------- | ----------- | ----------- |
| `id` | number | The order's unique record ID |
| `order_id` | number | The order's unique record ID |
| `status` | string | Status of the order - `received`, `preparing`, `ready_for_pickup`, `out_for_delivery`, or `delivered` |
| `store_id` | string | Unique ID of a store (the store associated with the order) |
| `type` | string | The order type - `delivery` or `pickup` |
| `items` | object | Object containing order items |
| `sku` | string | The pizza SKU |
| `size` | string | Pizza size |
| `qty` | number | Quantity of pizzas |
| `toppings` | array | Toppings included on the pizza |
| `line_total` | number | Cost for the order pre-tax and fees |
| `subtotal` | number | Subtotal of the order |
| `delivery_fee` | number | Fee for delivery (if applicable) |
| `total` | number | Total cost of order with tax and fees |
| `eta_minutes` | number | Estimated time of order arrival |
| `scheduled_for` | number | If a scheduled order, the time for completion in 00:00 format |
| `created_at` | string | Time and date of order creation in YYYY-MM-DDT:00:00:000 format |

## Query parameters

Filter `/orders` by URL query parameters:

| Parameter name | Parameter value | Example |
| ------------- | ----------- | ----------- |
| `store_id` | {store_id} | `/orders?store_id=st_104` |
| `type` | `pickup` or `delivery` | `/orders?type=delivery` |
| `status` | `received`, `out_for_delivery`, `ready_for_pickup`, `preparing`, or `delivered` | `/orders?status=ready_for_pickup` |

## Example `order` resource

```json
    {
      "id": "ord_8f3a21",
      "order_id": "ord_8f3a21",
      "status": "received",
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
    }
```

## Read operations

* [List all orders](get-orders.md)
* [Retrieve an order](get-order-by-id.md)

## Create operations

* [Create an order](add-order.md)

## Edit operations

* [Update an order](edit-order.md)

## Delete operations

* [Delete an order](delete-order.md)
