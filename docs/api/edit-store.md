---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store resource
nav_order: 4
# tags used by AI files
description: Edit existing `store` resource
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
    - api/store
    - api/get-stores
    - api/overwrite-store
examples: []
test:
    test_apps:
        - json-server@0.17.4
    server_url: localhost:3000
    local_database: /api/pizzaSlicedb.json
    testable:
        - PATCH example
api_endpoints: 
    - /stores
version: "v1.0"
last_updated: "2026-12-05"
# vale  on
# markdownlint-enable
---

# `PATCH` or edit a store by ID

<!-- vale write-good = NO -->
<!-- vale Google.Passive = NO -->
<!-- vale Google.Headings = NO -->
<!-- vale Google.Parens = NO -->
<!-- vale Google.Acronyms = NO -->

Endpoint:

```shell
{server_url}/stores/{id}
```

Updates the `store` resource referenced by `id` by
resetting values of specified properties.

There must be an existing `store` in the service.

## Parameters

| Parameter name | Type | Description |
| ------------- | ----------- | ----------- |
| `id` | number | The ID number of the store resource |

## Request headers

| Header | Value | Description |
| ------------- | ----------- | ----------- |
| `Content-Type` | `application/JSON` | Tells the server you are sending data in JSON format. |

## Examples

### `PATCH` example request

```bash
curl -X PATCH http://localhost:3000/stores/st_107 \
     -H "Content-Type: application/json" \
     -d '{"hours": {"open":"09:00"}}'
```

### `PATCH` example response

```json
{
  "id": "st_107",
  "name": "SliceOrder Downtown II",
  "address": {
    "line1": "999 3rd Ave",
    "city": "Seattle",
    "state": "WA",
    "zip": "98104"
  },
  "order_types": [
    "pickup",
    "delivery"
  ],
  "delivery_fee": 2,
  "hours": {
    "open": "09:00",
    "close": "22:00"
  },
  "timezone": "America/Los_Angeles",
  "open_now": true,
  "state": "WA"
}
```

## Returns

Returns the edited `store` resource if the update succeeded.

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success**: requested data returned successfully |
| 400 | **Error:** Bad request |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
