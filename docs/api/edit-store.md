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
    - docs/store
    - docs/get-stores
    - docs/overwrite-store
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
last_updated: "2026-11-28"
# vale  on
# markdownlint-enable
---

# `PATCH` or edit a store by ID

<!-- vale write-good = NO -->
<!-- vale Google.Passive = NO -->
<!-- vale Google.Headings = NO -->
<!-- vale Google.Parens = NO -->
<!-- vale Google.Acronyms = NO -->

Returns an edited array of store data reflecting
changes to the properties specified in the `PATCH`
request for the store specified with the `id`.

Endpoint:

```shell
{server_url}/stores/{id}
```

Contains information about `store` resource for the API.

There must be an existing `store` in the service.

## Parameters

| Parameter name | Type | Description |
| ------------- | ----------- | ----------- |
| `id` | number | The ID number of the task resource |

## Request headers

| Header | Value | Description |
| ------------- | ----------- | ----------- |
| `Content-Type` | `application/JSON` | Tells the server you are sending data in JSON format. |

## Request example

```bash
curl -X PATCH http://localhost:3000/stores/st_107 \
     -H "Content-Type: application/json" \
     -d '{"hours": {"open":"09:00"}}'
```

## Response example

```bash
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

## Response status

| HTTP status value | Description |
| ------------- | ----------- |
| 200 | **Success**: requested data returned successfully |
| 404 | **Error**: specified user record not found |
| ECONNREFUSED | Service is offline. Start, or restart the service and try again. |
