---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store tutorials
nav_order: 3
# tags used by AI files
description: Get open Stores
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
# Retrieve a list of Stores open now

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How to look up which stores are currently
open.

The `GET` method combined with a query
parameter allows you to retrieve
a filtered list of `stores` in the service.

This is useful for when you quickly need to know
which stores are open.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: Get the list of stores

1. Make sure your local service is running, or start it by using this command, if it's not.

    ```shell
    cd <your-github-workspace>/slice-order/api
    json-server -w pizzaSlicedb.json
    ```

2. Request a list of stores
with the following `curl` command, substituting
your actual server URL for
`{server_url}`:

    ```bash
    curl {server_url}/stores/?open_now=true
    ```

**If you'd like to see a list of currently *closed* stores, simply replace `true` in the above request with `false`.**

The response should be a list of `stores`
whose `open_now` value is `true`:

```json
 {
    "id": "st_101",
    "name": "SliceOrder Capitol Hill",
    "address": {
      "line1": "1420 E Pine St",
      "city": "Seattle",
      "state": "WA",
      "zip": "98122"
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
  },
  {
    "id": "st_103",
    "name": "SliceOrder Fremont",
    "address": {
      "line1": "3500 Fremont Ave N",
      "city": "Seattle",
      "state": "WA",
      "zip": "98103"
    },
    "order_types": [
      "pickup"
    ],
    "delivery_fee": null,
    "hours": {
      "open": "11:00",
      "close": "21:00"
    },
    "timezone": "America/Los_Angeles",
    "open_now": true
  },
  {
    "id": "st_105",
    "name": "SliceOrder West Seattle",
    "address": {
      "line1": "5907 California Ave SW",
      "city": "Seattle",
      "state": "WA",
      "zip": "98136"
    },
    "order_types": [
      "pickup",
      "delivery"
    ],
    "delivery_fee": 2,
    "hours": {
      "open": "11:00",
      "close": "23:00"
    },
    "timezone": "America/Los_Angeles",
    "open_now": true
  }
  ```

## Wrap-up and next steps

Splendid &mdash; you retrieved a list of
open stores using the  `GET` method.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**List all stores tutorial >**](get-all-stores-tutorial.md)

- [**Store API reference >**](../api/store.md)

## Troubleshooting

- **Returned a response of `[]`**: make sure you input the parameter value (`true`/`false`) correctly;
this indicates the request succeeded, but did not
find any matching values.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../api-reference.md)
| Copyright &copy; elderains
