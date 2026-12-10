---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store tutorials
nav_order: 4
# tags used by AI files
description: PATCH a store
topic_type: tutorial
tags:
    - api
categories: 
    - tutorial
ai_relevance: high
importance: 6
prerequisites: 
    - /quickstart
related_pages: []
examples: []
api_endpoints: 
    - PATCH /stores
version: "v1.0"
last_updated: "2026-11-19"
# vale  on
# markdownlint-enable
---
# Tutorial - Update a Store

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

There may be occasions where you need to update
store hours or delivery types in the API.

**In this tutorial, you'll learn**:

- How to update the opening time for a specific store
using the `PATCH` method.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: PATCH or edit a store's information

1. Before you attempt the request for the store info
you need to have the ID number if you don't already.
To get an ID number, see the [List all stores tutorial](get-all-stores-tutorial.md).

2. Update an existing `store` resource by specifying
the store's `id` and providing a new property value.

Use the following `curl` command, substituting
your actual server URL for
`{server_url}`, the store `id` for `{id}`,
and `property` and `value` for the information
you need to change:

    ```bash
    curl -X PATCH http://{server_id}/stores/{id} \
         -H "Content-Type: application/json" \
        -d '{"property": "value"}'
    ```

**Example request:**

    ```bash
    curl -X PATCH http://localhost:3000/stores/st_107 \
         -H "Content-Type: application/json" \
         -d '{"hours": {"open":"09:00"}}'
    ```

3. Review the response and confirm the correct properties
were updated. In the example above, the response body
would reflect an `open` value of `09:00`.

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

## Wrap-up and next steps

Awesome &mdash; you edited an existing store's
information by sending a `PATCH` request.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**Add your first store >**](add-a-store-tutorial.md)

- [**`Store` API reference >**](../api/store.md)

## Troubleshooting

- Ensure you have the correct ID number when sending the
`PATCH` request, or you can update the wrong `store`.
- If the response includes a new, unexpected value, you
likely mistyped the property (this refers to `open` in the example above) and added a new property.
- **Couldn't resolve host error**: make sure you input your
server URL into the command correctly.
- **Returned a response of `{}`**: make sure you input the
correct ID number, as you may have entered one that doesn't
exist.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
