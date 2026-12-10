---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store tutorials
nav_order: 3
# tags used by AI files
description: Get a store by ID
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
    - GET /stores
version: "v1.0"
last_updated: "2026-12-05"
# vale  on
# markdownlint-enable
---
# Tutorial - Retrieve a store by ID

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

A useful function of the app is to retreive location,
hours, and delivery information for
a [store](../api/store.md).

**In this tutorial, you'll learn**:

- How to retrieve details for a specific store location.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: GET the store information

Before you attempt the request for the store info,
you need to have the ID number if you don't already.
To get an ID number, see the [List all stores tutorial](get-all-stores-tutorial.md).
At that point, you'll have the store information anyway,
but in the future if you know the store ID number, you can
retrieve the information by following below:

1. Request the store information with the curl
command below, substituting `{server_url}` for your
server and `{id}` for the store you need info for:

    ```bash
    curl -G -H "Accept: application/json" \
    --url "http://{server_url}/stores/{id}"
    ```

    **Example Request**

     ```bash
    curl -G -H "Accept: application/json" \
    --url "http://localhost:3000/stores/st_102"
    ```

2. The response should include the information
for the store `id` you specified in the request,
similar to this example:

```json
{
  "id": "st_102",
  "name": "SliceOrder Ballard",
  "address": {
    "line1": "5300 Ballard Ave NW",
    "city": "Seattle",
    "state": "WA",
    "zip": "98107"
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

## Wrap-up and next steps

Way to go &mdash; you retrieved a store's
information using the  `GET` method.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**List all stores tutorial >**](get-all-stores-tutorial.md)

- [**Store API reference >**](../api/store.md)

## Troubleshooting

- **Couldn't resolve host error**: make sure you input your
server URL into the command correctly.
- **Returned a response of `{}`**: make sure you input the
correct ID number, as you may have entered one that doesn't
exist.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
