---
title: "Manage every subscription in the API Portal & MCP Hub"
description: "See every subscription in your organization, and change a subscription's plan, suspend or resume it, or unsubscribe it."
canonical_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/manage-subscriptions/
md_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/manage-subscriptions.md
tags:
  - cloud
  - api-portal
  - subscriptions
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-10
content_type: "how-to"
---

# Manage subscriptions

As an administrator, you can see every subscription in your organization and act on any of them. Each developer sees only their own subscriptions, under **Subscriptions** in the sidebar. See [Manage subscriptions](../consume-an-api/manage-subscriptions.md).

## Before you begin

You need the admin role. It grants the `dp:subscription:admin` scope, which lets you read and change subscriptions you don't own. A subscription's token is shown only to its owner, and only its owner can regenerate it.

## View the subscriptions

In **Settings**, under **MANAGE**, select **Subscriptions**. The table lists every subscription in the organization:

| Column | What it shows |
|---|---|
| **Subscriber** | The developer who owns the subscription. |
| **Name** | The API or MCP server subscribed to. |
| **Type** | API or MCP server. |
| **Plan** | The subscription's plan. A paid plan is marked **Paid**. |
| **Status** | Active or Suspended. |
| **Subscribed at** | When the subscription was made. |

To narrow the list:

- Type in the search box to match a subscriber, an API or a plan.
- Choose **APIs** or **MCP servers** in the type filter.
- Choose a plan in the plan filter. It lists every plan of the organization; a deprecated plan is marked **(deprecated)**.
- Choose **Active** or **Suspended** in the status filter.

## Change a subscription's plan

1. On the subscription's row, select **Change plan**.
2. Choose the new plan, and then select **Change plan**.

The subscription token stays the same. The new plan's limits apply once the change reaches the gateways, usually within seconds.

Only free plans that the API offers are listed, and a paid subscription can't be moved. To move to or from a paid plan, the subscriber unsubscribes and then subscribes again, through checkout for a paid plan. See [Switch to a different plan](../consume-an-api/manage-subscriptions.md#switch-to-a-different-plan).

## Suspend or resume a subscription

1. On the subscription's row, select **Suspend** (or **Resume** for a suspended subscription).
2. Confirm.

A suspended subscription's token stops working at the gateways until you resume it. Nothing is deleted. A paid subscription can't be suspended, because the billing provider keeps charging it: unsubscribe it instead.

## Unsubscribe a subscription

1. On the subscription's row, select **Unsubscribe**.
2. Confirm.

A free subscription is removed, and its token stops working at the gateways. This can't be undone. A paid subscription is cancelled with the billing provider: on a plan charged a flat fee it stays active, and its token keeps working, until the end of the period already paid for; on a plan charged by usage it ends right away.

## Use the REST API

The subscription endpoints that developers use act on any subscription in the organization when the token has `dp:subscription:admin`. See [Subscriptions](../rest-api/subscriptions.md).
