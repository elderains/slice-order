---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order resource
nav_order: 5
# tags used by AI files
description: Overwrite existing `order` resource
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
    - get-orders
    - edit-order
examples: []
test:
    test_apps:
        - json-server@0.17.4
    server_url: localhost:3000
    local_database: /api/pizzaSlicedb.json
    testable:
        - PUT example
api_endpoints: 
    - /stores
version: "v1.0"
last_updated: "2026-12-06"
# vale  on
# markdownlint-enable
---

# `PUT` or overwrite an order by ID

<!-- vale write-good = NO -->
<!-- vale Google.Passive = NO -->
<!-- vale Google.Headings = NO -->
<!-- vale Google.Parens = NO -->
<!-- vale Google.Acronyms = NO -->

Returns an overwritten array of order data reflecting
the changes in the `PUT` request for the order
specified with the `id`.

Endpoint:

```shell
{server_url}/orders/{id}
```

Contains information about an `order` resource in the API.

This will overwrite an existing resource in the API or create
a new resource if the specified `id` does not already exist.

## Parameters

| Parameter name | Type | Description |
| ------------- | ----------- | ----------- |
| `id` | number | The ID number of the task resource |

## Request headers

| Header | Value | Description |
| ------------- | ----------- | ----------- |
| `Content-Type` | `application/JSON` | Tells the server you are sending data in JSON format. |

## Examples

### `PUT` example request

```bash
curl -X PUT http://localhost:3000/orders/ord_000005 \
  -H "Content-Type: application/json" \
  -d '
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
          "toppings": ["extra_cheese"],
          "line_total": 22
        }
      ],
      "subtotal": 22,
      "delivery_fee": 2,
      "total": 24,
      "eta_minutes": 30,
      "scheduled_for": null,
      "created_at": "2026-12-06T19:42:10Z"
         }'
```

### `PUT` example response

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

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success**: requested data returned successfully |
| 400 | **Error:** Bad request |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
