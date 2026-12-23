---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: store tutorials
nav_order: 3
# tags used by AI files
description: Get an open store for delivery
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
# Find a nearby Store that will deliver now

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How to find a store near you that is
currently open and will deliver.

The `GET` method combined with query
parameters allow you to retrieve
a filtered list of `stores` in the service.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: Get the store(s)

1. Make sure your local service is running, or start it by using this command, if it's not.

    ```bash
    cd <your-github-workspace>/slice-order/api
    json-server -w pizzaSlicedb.json
    ```

2. Request a store(s)
with the following `curl` command, substituting
your actual server URL for
`{server_url}` and your zip code for `{zip}`:

    ```bash
   curl "http://{server_url}/stores?zip={zip}&order_types=delivery&open_now=true"
    ```

If the request succeeds (i.e. there was a
match to all your parameters), the response
will list any `stores`
whose `order_types` value is `delivery`,
`open_now` value is `true`, and reflects
the zip code you entered. In this example,
the zip is `98104`:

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
  }

  ```

## Wrap-up and next steps

Nicely done &mdash; you retrieved a list of
nearby, open stores offering delivery using the  `GET` method.

If you got stuck, refer to the **Troubleshooting** section below.

### Related topics

- [**List all stores tutorial >**](get-all-stores-tutorial.md)

- [**Store API reference >**](../api/store.md)

## Troubleshooting

- **Returned a response of `[]`**: double check that you
input the parameter values correctly;
this response indicates the request succeeded, but did not
find any matching values. If it comes up empty after a check,
there are no `stores` meeting your criteria currently.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../api-reference.md)
| Copyright &copy; elderains
