---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store tutorials
nav_order: 3
# tags used by AI files
description: Get stores in a zip code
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
last_updated: "2026-12-11"
# vale  on
# markdownlint-enable
---
# Find Stores by zip code

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How to look up any stores in a zip code.

The `GET` method combined with a query
parameter allows you to retrieve
a filtered list of `stores` in the service.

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
`{server_url}` and a zip code for `{zip}`:

    ```bash
    curl {server_url}/stores/?address.zip={zip}
    ```

The response should be a list of `stores`
whose `zip` value matches your specified zip
code. In this example, the zip is `98104`:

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
    "order_types": "delivery",
    "delivery_fee": 2,
    "hours": {
      "open": "09:00",
      "close": "22:00"
    },
    "timezone": "America/Los_Angeles",
    "open_now": "true"
  },
  {
    "id": "st_108",
    "name": "SliceOrder Pioneer Square",
    "address": {
      "line1": "100 S. King St.",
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
      "open": "11:00",
      "close": "22:00"
    },
    "timezone": "America/Los_Angeles",
    "open_now": true
  }

  ```

## Wrap-up and next steps

Nicely done &mdash; you retrieved a list of
stores by zip code using the  `GET` method.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**Find an open store for delivery >**](get-an-open-store-for-delivery-tutorial.md)

- [**Store API reference >**](../api/store.md)

## Troubleshooting

- **Returned a response of `[]`**: make sure you input the parameter value (the zip code) correctly;
this indicates the request succeeded, but did not
find any matching values.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../api-reference.md)
| Copyright &copy; elderains
