---
# markdownlint-disable
# vale off

layout: default
nav_order: 2
# tags used by AI files
description: SliceOrder Quickstart
topic_type: overview
tags: 
    - introduction
categories: 
    - tutorial
ai_relevance: high
importance: 9
prerequisites: []
related_pages: 
    - /api/index
examples: []
api_endpoints: []
version: "v1.0"
last_updated: "2026-11-19"
# test:
#   test_apps:
#     - json-server@0.17.4
#   server_url: localhost:3000
#   local_database: /api/pizzaSlicedb.json
#   testable:
#     - GET example / 200
#     - POST example / 201
# vale  on
# markdownlint-enable
---

# Quickstart

<!-- vale Google.Acronyms = off -->
Get started with the SliceOrder API by setting up a
local server and retrieving information from the
database.

## Prerequisites

Below are the steps required before you can start
the tutorials for **SliceOrder**. Expect this
preparation to take about 20 minutes to complete.

To complete the tutorials in this section, you need the following:

<!-- vale Google.Acronyms = NO -->

* Background in REST API functionality.
* A [GitHub account](https://github.com).
* A clone of the `slice-order` repo: [https://github.com/elderains/slice-order/](https://github.com/elderains/slice-order/)
* A current copy of the database (`api/pizzSlicedb.json`,
obtained when you cloned this repo).
* Version 0.17.4 of [json-server](https://www.npmjs.com/package/json-server/v/0.17.4).
* A **terminal to run curl** or the **[Postman desktop app](https://www.postman.com/downloads/)**.
        Because you run the **SliceOrder** on your development system with an `http://localhost`
        host name, the web-version of Postman can't perform the exercises.

<!-- vale Google.Acronyms = YES -->

## Test your development system

1. Create and checkout a test branch of your clone of the `slice-order` repository. Then, start the server.
  
    a. `cd` to your Github repository workspace.

    b. Change to the `slice-order` directory:

     ```bash
    cd slice-order
    ```

    c. Create a new branch called `tutorial-test`:

    ```bash
    git checkout -b tutorial-test
    ```

     d. Change to the `api` directory:

    ```bash
    cd api
    ```

    e. Start the server:

    ```bash
    json-server -w pizzaSlicedb.json
    ```

    If you installed the software correctly, you should see the service start and display the URL of the
    service: `http://localhost:3000`.

2. Make a test call to the service.

   ```bash
   curl http://localhost:3000/stores
   ```
  
3. If the service is running correctly, you should see a list of stores in the app, like in this example:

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

### Troubleshooting

If you received an error, one of the following common causes
is likely:

* A typo in a command.
* You aren't in the correct directory.
* A required software component didn't install correctly.
* A required software component isn't up to date.

### Success

If you see the list of stores from the service, you're ready
to start using SliceOrder:

[**Start a Tutorial**](/tutorials/tutorials.md) |
[**API Reference**](api-reference.md)

***

Copyright &copy; elderains
