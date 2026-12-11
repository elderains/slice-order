---
# markdownlint-disable
# vale off
# tags used by just-the-docs theme
layout: default
nav_order: 3
has_children: true
has_toc: false
# tags used by AI files
description: API Reference Documentation
topic_type: reference
tags: 
    - api
categories:
    - api-reference
ai_relevance: high
importance: 8
prerequisites: 
    - /docs/quickstart
related_pages: 
    - stores
    - orders
examples: []
api_endpoints: 
    - /orders
    - /stores
version: "v1.0"
last_updated: "2026-12-06"
# vale  on
# markdownlint-enable
---

# API Reference Documentation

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
