---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order resource
nav_order: 2
# tags used by AI files
description: Get all `order` resources
topic_type: reference
tags: 
    - api
categories:
    - api-reference
ai_relevance: high
importance: 8
prerequisites: 
    - quickstart
related_pages: 
    - order
examples: GET /orders/
test:
    test_apps:
        - json-server@0.17.4
    server_url: localhost:3000
    local_database: /api/pizzaSlicedb.json
    testable:
        - GET example
api_endpoints: 
    - /orders
version: "v1.0"
last_updated: "2026-12-06"
# vale  on
# markdownlint-enable
---

# List all orders

Returns an array of `order` resources that contains
all orders within the API.

Base endpoint:

```shell
{server_url}/orders
```

## Parameters

None.

## Request headers

| Header | Value | Required |
| ------ | ----- | -------- |
| `Accept` | `application/json` | No |

## Examples

### `GET` example request

```bash
curl -G -H "Accept: application/json" \
    --url "http://localhost:3000/orders"
```

### `GET` example response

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
    },
    {
      "id": "ord_5e1a44",
      "order_id": "ord_5e1a44",
      "status": "out_for_delivery",
      "store_id": "st_101",
      "type": "delivery",
      "items": [
        {
          "sku": "pepperoni_classic",
          "size": "large",
          "qty": 1,
          "toppings": [
            "extra_cheese"
          ],
          "line_total": 14.5
        }
      ],
      "subtotal": 14.5,
      "delivery_fee": 2,
      "total": 16.5,
      "eta_minutes": 12,
      "scheduled_for": null,
      "created_at": "2026-11-10T19:20:44Z"
    },
    {
      "id": "ord_9b3f68",
      "order_id": "ord_9b3f68",
      "status": "ready_for_pickup",
      "store_id": "st_103",
      "type": "pickup",
      "items": [
        {
          "sku": "margherita",
          "size": "medium",
          "qty": 2,
          "toppings": [],
          "line_total": 22
        }
      ],
      "subtotal": 22,
      "delivery_fee": 0,
      "total": 22,
      "eta_minutes": 0,
      "scheduled_for": null,
      "created_at": "2026-11-10T19:50:02Z"
    }
```

## Returns

Returns all [`order`](order.md) objects.

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success:** Requested data returned successfully |
| 400 | **Error:** Bad request |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
