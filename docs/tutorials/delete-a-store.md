---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
parent: Tutorials
nav_order: 5
# tags used by AI files
description: Delete a store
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
    - DELETE /stores
version: "v1.0"
last_updated: "2026-12-04"
# vale  on
# markdownlint-enable
---
# Tutorial - Delete a Store

<!-- vale Google.Acronyms = off -->
SliceOrder is a REST API for pizza franchises
to manage orders and menus.

**In this tutorial, you'll learn**:

- How delete [stores](../api/store.md)
from the API.

The `DELETE` method utilized here allows you to delete
`store` resources from the service.

## Prerequisites

Make sure you've completed the [Quickstart guide](../../docs/quickstart.md)
topic on the development system you'll use for this tutorial.

## Step 1: Send a `DELETE` Request

1. Make sure your local service is running, or start it by using this command, if it's not.

    ```bash
    cd <your-github-workspace>/slice-order/api
    json-server -w pizzaSlicedb.json
    ```

2. `DELETE` a store with the following `curl`
command, substituting your actual server URL for
`{server_url}` and the specific store's `{ID}` value.
Confirm you are entering the correct `ID` value, or
risk deleting the wrong store:

    ```bash
    curl -X DELETE {server_url}/stores/{ID} \
    ```

3. The response body will contain an empty JSON
object, confirming the `store` was deleted:

    ```json
    {}
    ```

## Wrap-up and next steps

Okay &mdash; you deleted a `store` by
sending a `DELETE` request.

In the future, if you'd like to make changes to a
store, see the **[Edit a store tutorial](edit-a-store.md)** *(coming soon)*.

If you encountered an error, refer to the
**Troubleshooting** section below.

### Related topics

- [**Get a list of all stores >**](../tutorials/get-all-stores.md)

## Troubleshooting

- **Could not connect to server**: make sure you input your
own **server url** where noted in the command.

***
[**Tutorials**](/docs/tutorials/tutorials.md) |
[**API Reference**](/docs/index.md#api-reference-docs)
| Copyright &copy; elderains
