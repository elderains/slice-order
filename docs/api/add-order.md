---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order resource
nav_order: 3
# tags used by AI files
description: Add an `order` resource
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
    - order
examples: []
test:
    test_apps:
        - json-server@0.17.4
    server_url: localhost:3000
    local_database: /api/pizzaSlicedb.json
    testable:
        - POST example
api_endpoints: 
    - /stores
version: "v1.0"
last_updated: "2026-12-02"
# vale  on
# markdownlint-enable
---

# Create an order

Adds a new `order` resource to the database based on values set in the `POST` request.

Base endpoint:

```shell
{server_url}/orders
```

## Parameters

None.

## Request headers

| Header | Value | Required |
| ------ | ----- | -------- |
| `Content-Type` | `application/json` | No |

## Examples

### `POST` example request

```bash
curl -X POST http://localhost:3000/orders \
  -H "Content-Type: application/json" \
  -d '
  {
    "id": "ord_000006",
    "order_id": "ord_000006",
    "status": "received",
    "store_id": "st_106",
    "type": "delivery",
    "items": [
      {
        "sku": "pepperoni_classic",
        "size": "large",
        "qty": 1,
        "toppings": [],
        "line_total": 13.5
      }
    ],
    "subtotal": 13.5,
    "delivery_fee": 2,
    "total": 15.5,
    "eta_minutes": 30,
    "scheduled_for": null,
    "created_at": "2026-12-06T20:42:10Z"
  }'
```

### `POST` example response

```json
   {
    "id": "ord_000006",
    "order_id": "ord_000006",
    "status": "received",
    "store_id": "st_106",
    "type": "delivery",
    "items": [
      {
        "sku": "pepperoni_classic",
        "size": "large",
        "qty": 1,
        "toppings": [],
        "line_total": 13.5
      }
    ],
    "subtotal": 13.5,
    "delivery_fee": 2,
    "total": 15.5,
    "eta_minutes": 30,
    "scheduled_for": null,
    "created_at": "2026-12-06T20:42:10Z"
}'
```

## Returns

Returns a new [`order`](orders.md) resource.

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success:** Requested data returned successfully |
| 400 | **Error:** Bad request |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
