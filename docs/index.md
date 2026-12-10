---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
nav_order: 1
# tags used by AI files
description: Describes the SliceOrder API for a new user
topic_type: overview
tags: 
    - introduction
categories: 
    - tutorial
ai_relevance: high
importance: 9
prerequisites: []
related_pages: 
    - /quickstart
examples: []
api_endpoints: []
version: "v1.0"
last_updated: "2026-12-04"
# vale  on
# markdownlint-enable
---

# SliceOrder API

## It's Pizza Time

Welcome to SliceOrder, a cloud-hosted order management tool for
your pizza business.

### Keep track of your orders

Manage incoming orders and maintain a log of past orders to
inform sales and inventory data.

### Manage menus

Customers love variety, and menu management is easy with
SliceOrder. Each store location can have its own custom menu.

### Notifications for order status changes

SliceOrder utilizes webhooks to auto-update each order
status when it changes -- no need to submit a new request
to check the status.

## Get Started

Wondering where to begin? [Look up a store using the SliceOrder Quickstart guide](quickstart.md) to see how easy it is to use!

## Documentation

Looking for more information? Learn more here:

* [Quickstart guide](quickstart.md)
* [Tutorials](/tutorials/tutorials.md)
* [API Reference](#api-reference-documentation)

## Tutorials

Learn how to do common tasks with SliceOrder.

First, complete the [Quickstart guide](quickstart.md).
You only have to do this one time per development system.

After your system is ready, head to the
[Tutorials](/tutorials/tutorials.md) to learn more.

## API Reference Documentation

The API reference docs refer to a `{server_url}` when they
refer to the URL of a resource. The `{server_url}` value depends
on the installation of the service.

When run locally for testing, the `{server_url}` is
generally `http://localhost:3000`.

SliceOrder includes five primary resources:

| Resource | Description | Reference page |
| --- | --- | --- |
| `stores` | Stores and store locations | [`store` resource](/api/store.md) |
| `orders` | Orders include status, store, pizza details, and more | [`order` resource](/api/order.md) |
| `menus` | Menus available by store | *coming soon* |
| `toppings` | Available pizza toppings | *coming soon* |
| `webhook_endpoints` | Webhooks allow for automatic updates on order status | *coming soon* |
