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

You need the portal administrator role, which opens **Settings**. A subscription's token is shown only to its owner, and only its owner can regenerate it.

## View the subscriptions

In **Settings**, under **MANAGE**, select **Subscriptions**. The table lists every subscription in the organization:

| Column | What it shows |
|---|---|
| **Subscriber** | The developer who owns the subscription. |
| **Name** | The API or MCP server subscribed to. |
| **Type** | The API type, such as **REST** or **MCP**. |
| **Plan** | The subscription's plan. A paid plan is marked **Paid**, and a deprecated plan is marked **Deprecated**. |
| **Status** | **Active**, **Suspended**, or the date a cancelled paid subscription ends. |
| **Subscribed at** | When the subscription was made. |

To narrow the list:

- Type in the search box to match a subscriber, an API, or a plan.
- Choose a type, such as **REST** or **MCP**, in the type filter. It lists the types the subscriptions have.
- Choose a plan in the plan filter. It lists every plan of the organization, and a deprecated plan is marked **(deprecated)**.
- Choose **Active** or **Suspended** in the status filter.

Each row's actions are in its **Subscription actions** menu (the three dots).

## Change a subscription's plan

1. In the subscription's actions menu, select **Switch plan**.
2. In the **Change plan** dialog, choose the new plan, and then click **Change plan**.

The subscription token stays the same. The new plan's limits apply once the change reaches the gateways.

You can choose only a free, current plan that the API offers. Paid and deprecated plans are listed but can't be chosen. You can't switch a paid subscription. To move to or from a paid plan, the subscriber unsubscribes and then subscribes again, through checkout for a paid plan. See [Switch to a different plan](../consume-an-api/manage-subscriptions.md#switch-to-a-different-plan).

## Suspend or resume a subscription

1. In the subscription's actions menu, select **Suspend**, or **Resume** for a suspended subscription.
2. Click **Suspend** or **Resume** to confirm.

A suspended subscription's token stops working at the gateways until you resume it. Nothing is deleted. The change reaches the gateways through the portal's webhook to the control plane. A delivery is attempted once, with no retry. If a suspension's delivery fails, the token keeps working at the gateways. If a resumption's delivery fails, the token stays blocked. Check the delivery history, see [Webhook Events](../rest-api/webhook-events.md). You can't suspend a paid subscription, because the billing provider keeps charging it. Unsubscribe it instead.

## Unsubscribe a subscription

1. In the subscription's actions menu, select **Unsubscribe**.
2. Click **Unsubscribe** to confirm.

A free subscription is removed. Its token stops working once the deletion reaches the gateways through the webhook to the control plane. If that delivery fails, the token keeps working at the gateways. You can't undo this. A paid subscription is cancelled with the billing provider:

- On a plan charged a flat fee, it stays active, and its token keeps working, until the end of the period already paid for.
- On a plan charged by usage, it ends right away.

## Use the REST API

The subscription endpoints that developers use act on any subscription in the organization when the token has `dp:organization_subscription:read` (list and read) or `dp:organization_subscription:manage` (also update, change the plan, and delete). The `dp_admin` role grants `dp:organization_subscription:manage`. See [Subscriptions](../rest-api/subscriptions.md).
