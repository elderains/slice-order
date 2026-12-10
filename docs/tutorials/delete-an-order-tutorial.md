---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: order tutorials
nav_order: 6
# tags used by AI files
description: Delete an order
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
    - DELETE /orders
version: "v1.0"
last_updated: "2026-12-08"
# vale  on
# markdownlint-enable
---
# Tutorial - Delete an Order

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How to delete [orders](../api/order.md)
from the API.

The `DELETE` method utilized here allows you to delete
`order` resources from the service.

## Prerequisites

Make sure you've completed the [Quickstart guide](../quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: Send a `DELETE` Request

1. Make sure your local service is running, or start it
by using this command, if it's not.

    ```bash
    cd <your-github-workspace>/slice-order/api
    json-server -w pizzaSlicedb.json
    ```

2. Before you attempt to delete the order,
you need to have the ID number if you don't already.
To get an ID number, see the [List all orders tutorial](get-all-orders-tutorial.md).

3. `DELETE` an order with the following `curl`
command, substituting your actual server URL for
`{server_url}` and the specific order's `{ID}` value.
Confirm you are entering the correct `ID` value, or
risk deleting the wrong order:

    ```bash
    curl -X DELETE {server_url}/orders/{id} \
    ```

4. The response body will contain an empty JSON
object, confirming the `order` was deleted:

    ```json
    {}
    ```

## Wrap-up and next steps

Great job &mdash; you deleted an `order` by
sending a `DELETE` request.

In the future, if you'd like to make changes to an
order, see the **[Update an order tutorial](edit-a-order-tutorial.md)**.

If you encountered an error, refer to the
**Troubleshooting** section below.

### Related topics

- [**List all orders tutorial >**](../tutorials/get-all-orders-tutorial.md)

## Troubleshooting

- **Could not connect to server**: make sure you input your
own **server url** where noted in the command.

***
[**Tutorials**](tutorials.md) |
[**API Reference**](../index.md#api-reference-docs)
| Copyright &copy; elderains
