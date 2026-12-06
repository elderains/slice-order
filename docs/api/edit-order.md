---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order resource
nav_order: 4
# tags used by AI files
description: Edit existing `order` resource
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
    - overwrite-order
examples: []
test:
    test_apps:
        - json-server@0.17.4
    server_url: localhost:3000
    local_database: /api/pizzaSlicedb.json
    testable:
        - PATCH example
api_endpoints: 
    - /orders
version: "v1.0"
last_updated: "2026-12-06"
# vale  on
# markdownlint-enable
---

# `PATCH` or edit an order by ID

<!-- vale write-good = NO -->
<!-- vale Google.Passive = NO -->
<!-- vale Google.Headings = NO -->
<!-- vale Google.Parens = NO -->
<!-- vale Google.Acronyms = NO -->

Endpoint:

```shell
{server_url}/orders/{id}
```

Updates the specified `order` resource by
resetting values of certain properties.

There must be an existing `order` in the service.

## Parameters

| Parameter name | Type | Description |
| ------------- | ----------- | ----------- |
| `id` | number | The ID number of the order resource |

## Request headers

| Header | Value | Description |
| ------------- | ----------- | ----------- |
| `Content-Type` | `application/JSON` | Tells the server you are sending data in JSON format. |

## Examples

### Request example

```bash
curl -X PATCH http://localhost:3000/orders/ord_8f3a21 \
     -H "Content-Type: application/json" \
     -d '{"status": "preparing"}'
```

### Response example

```bash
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
}
```

## Returns

Returns the `order` resource if the update succeeded.

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success**: requested data returned successfully |
| 400 | **Error:** Bad request |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
