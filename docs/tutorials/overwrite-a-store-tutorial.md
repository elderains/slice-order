---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store tutorials
nav_order: 6
# tags used by AI files
description: PUT a store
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
    - PUT /stores
version: "v1.0"
last_updated: "2026-12-08"
# vale  on
# markdownlint-enable
---
# Tutorial - Update a Store

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

If there is an occasion where you need to fully
replace a store resource, such as for a store relocation
with changes in service fees or hours, you can do so
using this tutorial.

Note that fields omitted using this method can result
in unintentionally clearing properties and may cause
validation errors. Consider the `PATCH` method for
smaller updates to specific properties, as omitted
fields remain unchanged.

**In this tutorial, you'll learn**:

- How to overwrite an entire `store` resource
using the `PUT` method.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: PUT or replace a store's information

1. Before you attempt the request for the store info
you need to have the ID number if you don't already.
To get an ID number, see the [List all stores tutorial](get-all-stores-tutorial.md).

2. Overwrite an existing `store` resource by specifying
the store's `id` and providing new property values.

Use the following `curl` command, substituting
your actual server URL for
`{server_url}`, the store `id` for `{id}`,
and `property` and `value` for the information
you need to change:

    ```bash
    curl -X PUT http://{server_id}/stores/{id} \
         -H "Content-Type: application/json" \
        -d '{
            "property1": "value1",
            "property2": "value2"
            }'
    ```

**Example request:**

    ```bash
    curl -X PUT http://localhost:3000/stores/st_107 \
     -H "Content-Type: application/json" \
     -d '{
          "id": "st_107",
            "name": "SliceOrder Downtown II",
            "address": {
                "line1": "86 Pike St",
                "city": "Seattle",
                "state": "WA",
                "zip": "98101"
                },
            "order_types": [
                "pickup",
                "delivery"
            ],
            "delivery_fee": 4,
            "hours": {
                "open": "12:00",
                "close": "23:00"
            },
            "timezone": "America/Los_Angeles",
            "open_now": true,
            "state": "WA"
        }'
    ```

3. Review the response and confirm the correct properties
were updated and nothing was omitted. In the example above,
the address, delivery fee, and hours were updated.

    ```json
    {
    "id": "st_107",
    "name": "SliceOrder Downtown II",
    "address": {
        "line1": "86 Pike St",
        "city": "Seattle",
        "state": "WA",
        "zip": "98101"
        },
    "order_types": [
        "pickup",
        "delivery"
    ],
    "delivery_fee": 4,
    "hours": {
        "open": "12:00",
        "close": "23:00"
    },
    "timezone": "America/Los_Angeles",
    "open_now": true,
    "state": "WA"
        }
    ```

## Wrap-up and next steps

Neato &mdash; you replaced an existing store's
information by sending a `PUT` request.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**Update a store >**](edit-a-store-tutorial.md)

- [**`Store` API reference >**](../api/store.md)

## Troubleshooting

- Ensure you have the correct ID number when sending the
`PUT` request, or you can update the wrong `store`.
- **Couldn't resolve host error**: make sure you input your
server URL into the command correctly.
- **Returned a response of `{}`**: make sure you input the
correct ID number, as you may have entered one that doesn't
exist.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
