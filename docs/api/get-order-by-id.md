---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order resource
nav_order: 2
# tags used by AI files
description: Get `order` resource by ID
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
    - get-orders
examples: GET /order/{id}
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

# Get an order by ID

Returns the `order` resource requested
by the `id` parameter, if it exists.

Base endpoint:

```shell
{server_url}/orders{id}
```

## Parameters

| Name | Type | Value | Description |
| ----- | ------ | ------ | ------------ |
| `id` | URL | number | The record ID of the `order` resource to return |

## Request headers

| Header | Value | Required |
| ------ | ----- | -------- |
| `Accept` | `application/json` | No |

## Examples

### `GET` example request

```bash
curl -G -H "Accept: application/json" \
    --url "http://localhost:3000/orders/ord_8f3a21"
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
  }
```

## Returns

Returns a specific [`order`](order.md) resource
based on `id`.

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success:** Requested data returned successfully |
| 400 | **Error:** Bad request |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
