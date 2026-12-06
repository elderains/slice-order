---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order resource
nav_order: 6
# tags used by AI files
description: Delete existing `order` resource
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
examples: []
test:
    test_apps:
        - json-server@0.17.4
    server_url: localhost:3000
    local_database: /api/pizzaSlicedb.json
    testable:
        - DELETE example
api_endpoints: 
    - /stores
version: "v1.0"
last_updated: "2026-12-04"
# vale  on
# markdownlint-enable
---

# `DELETE` an order by ID

<!-- vale write-good = NO -->
<!-- vale Google.Passive = NO -->
<!-- vale Google.Headings = NO -->
<!-- vale Google.Parens = NO -->
<!-- vale Google.Acronyms = NO -->

Deletes the order resource specified by the `id`.

Endpoint:

```shell
{server_url}/orders/{id}
```

## Parameters

| Parameter name | Type | Description |
| ------------- | ----------- | ----------- |
| `id` | number | The ID number of the order resource |

## Request headers

| Header | Value | Description |
| ------------- | ----------- | ----------- |
| `Content-Type` | `application/JSON` | Tells the server you are sending data in JSON format. |

## Examples

### `DELETE` example request

```bash
curl -X DELETE http://localhost:3000/orders/ord_000006
```

### `DELETE` example response

```bash
{}
```

## Returns

Returns an empty JSON object upon success.

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success**: requested data returned successfully |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
