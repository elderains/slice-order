---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store resource
nav_order: 5
# tags used by AI files
description: Overwrite existing `store` resource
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
    - api/edit-store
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
last_updated: "2026-11-28"
# vale  on
# markdownlint-enable
---

# `PUT` or overwrite a store by ID

<!-- vale write-good = NO -->
<!-- vale Google.Passive = NO -->
<!-- vale Google.Headings = NO -->
<!-- vale Google.Parens = NO -->
<!-- vale Google.Acronyms = NO -->

Returns an overwritten array of store data reflecting
the changes in the `PUT` request for the store
specified with the `id`.

Endpoint:

```shell
{server_url}/stores/{id}
```

Contains information about a `store` resource in the API.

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
curl -X PUT http://localhost:3000/stores/st_104 \
     -H "Content-Type: application/json" \
     -d '{
         "id": "st_104",
         "name": "SliceOrder SeaTac",
         "address": {
            "line1": "17801 International Blvd",
            "city": "SeaTac",
            "state": "WA",
            "zip": "98158"
        },
        "order_types": [
            "pickup",
            "delivery"
        ],
         "delivery_fee": 2,
         "hours": {
        "open": "11:00",
        "close": "22:00"
        },
        "timezone": "America/Los_Angeles",
        "open_now": true
         }'
```

### `PUT` example response

```json
{
  "id": "st_104",
  "name": "SliceOrder SeaTac",
  "address": {
    "line1": "17801 International Blvd",
    "city": "SeaTac",
    "state": "WA",
    "zip": "98158"
  },
  "order_types": [
    "pickup",
    "delivery"
  ],
  "delivery_fee": 2,
  "hours": {
    "open": "11:00",
    "close": "22:00"
  },
  "timezone": "America/Los_Angeles",
  "open_now": true
}
```

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success**: requested data returned successfully |
| 400 | **Error:** Bad request |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
