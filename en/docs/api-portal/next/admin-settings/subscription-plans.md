---
title: "Configure subscription plans in the API Portal & AI Hub"
description: "Define the plans subscribers can choose, with request, tool-call, token and custom conditions, and attach them to your published APIs."
canonical_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/subscription-plans/
md_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/subscription-plans.md
tags:
  - cloud
  - api-portal
  - subscription-plans
author: Choreo API Management Documentation Team
last_updated: 2026-12-10
content_type: "how-to"
---

# Subscription plans

A *subscription plan* is a named usage tier, such as Bronze, Gold or Platinum, that developers choose when they subscribe to an API or MCP server. A plan's conditions say how much a subscriber can use: how many requests, MCP tool calls or LLM tokens in each time window. Plans are optional: you can attach one or more to an API you publish, or none.

Plans created in the API Control Plane appear here when an API that offers them is published to the portal. Plans created here are sent to the control plane.

## View plans

Navigate to **Settings** and select the **Subscription Plans** tab under **ORGANIZATION**. Each row shows the plan's name, a one-line description, its handle, its conditions and its pricing.

- Conditions show one chip per limit, for example **Requests** `100 / min` or **Tokens** `50,000 / day`. Up to two chips are shown, fewer when they don't fit; hover over **+N** to see the rest.
- A plan with no conditions shows **Unlimited**.
- A description that doesn't fit is cut with "…"; hover over it to read all of it.

## Add a plan

1. In **Settings** > **Subscription Plans**, click **+ Add plan**. The **Add subscription plan** page opens.
2. Under **Details**, fill in:

    | Field | Description |
    |---|---|
    | **Name** | Required. The name shown to developers on the plan card, for example `Gold`. |
    | **Handle** | Optional. The identifier developers and API definitions use to refer to the plan, for example `gold`. Use letters, numbers, hyphens and underscores, up to 40 characters. It fills in from the name as you type; clear it before saving to get a generated UUID instead. It can't be changed after the plan is created. |
    | **Description** | Optional. What subscribers get on this plan. Developers see it on the plan card. |
    | **External reference ID** | Optional. The plan's reference in the API Control Plane: the handle of the matching control-plane plan. It defaults to this plan's handle. When the portal is connected to the API Control Plane, the portal sends it as the plan's handle in subscription events, so it must match a plan there. If it doesn't, the API Control Plane can't find the plan, the subscription never reaches the gateway, and calls with its token are refused. |

3. Under **Conditions**, choose a condition type. To add more, click **+ Add condition**.

    | Condition | Description |
    |---|---|
    | **Request count** | Limits how many requests a subscriber makes. |
    | **Tool-call count** | Limits how many MCP tools a subscriber calls. |
    | **Token count** | Limits how many LLM tokens a subscriber uses. |
    | **Custom** | Your own condition, read by a policy you write. |

    A plan can have one condition of each built-in type; one that is already in the plan is marked **Added**. Leave **Conditions** empty for an unlimited plan.

4. Click a condition to open it, and set its limits:

    - Enter the count and its window, for example `100` per `1` **Minute**. Windows are in minutes, hours, days or months. A month is counted as 30 days.
    - Click **+ Add limit** for another window, for example `5000` per `1` **Day**. A condition has one to ten limits, and no two can cover the same length of time.
    - Turn **Block requests when quota is reached** on to reject requests over the limit with `429`. Turn it off to let them through and count them as overage, which can then be charged. A token count is known only when the response arrives, so the request that uses up a token limit can go over it. With blocking on, requests are rejected from the next one.
    - For a token count, choose **Tokens counted**: total, prompt or completion tokens.

5. For a custom condition, enter:

    - **Condition name**: lowercase letters, digits and hyphens, for example `region-limit`.
    - The key-value pairs the policy reads, for example `zone` = `eu`.
    - Optional: **Custom policy (optional)**, the name and version of the policy that enforces the condition, for example `region-guard` `v1`. It must be attached to the API to take effect.

6. Under **Pricing**, keep the plan free, or turn on **Paid plan** to charge for it. See [Pricing](#pricing).
7. Click **Add plan**.

!!! note
    A condition takes effect on an API only where the policy that enforces it is attached to the API on the gateway. See [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md).

### Identifiers

A plan carries three separate identifiers:

- **Plan handle**: the id used in Management API paths and in the `subscriptionPlans` references on an API. Set it in the **Handle** field, or supply it as `id` when creating a plan through the [Management API](../rest-api/subscription-plans.md). A plan created without one gets a generated UUID as its handle.
- **Database UUID**: the portal's own internal key. It is never exposed in the API.
- **External reference ID**: the plan's handle in the API Control Plane, set in the form. It defaults to the plan handle.

### Pricing

A paid plan is priced at a **Flat rate** or **Usage based**, in the currency you choose, and charged every month or year. A usage-based price names a meter and a pricing model: **Per unit**, **Volume tiers** or **Graduated tiers**. To charge for usage, add a meter first.

Pricing can't be changed once the plan is created. To create a paid plan, set up billing first.

## Edit or deprecate a plan

Click a plan's name or the pencil icon to edit it, and then click **Save changes**. The **Handle** field is read-only when you edit a plan. Saving with conditions replaces all of the plan's conditions.

Once a plan has subscriptions, only its description can change, so its subscribers keep the name and conditions they subscribed to. The plan's other fields are read-only, and a request that changes them gets `409` with the code `PLAN_SUBSCRIBED`. To offer different limits, create a new plan and move subscribers to it.

The settings page doesn't delete plans. Click a plan's **Deprecate** icon, and then **Deprecate plan**, to stop offering it (the REST API's `POST /subscription-plans/deprecate`). A plan nothing uses, that no API offers and with no subscriptions, can be deleted through the REST API (`DELETE /subscription-plans/{planId}`); see [Subscription Plans](../rest-api/subscription-plans.md). A deprecated plan:

- keeps working for its current subscribers, who can still use and regenerate their keys;
- is marked **Deprecated** in place of its edit and deprecate icons, is listed after the current plans, and can't be edited;
- isn't shown on API pages, and can't be subscribed to, chosen in a plan change or checked out;
- stays on the APIs that already offer it, but can't be added to another API.

Deprecating can't be undone. When the portal is connected to the API Control Plane, it reports the deprecation there (`subscription_plan.deprecated`), and the control plane deprecates its copy of the plan too. A plan deleted through the REST API is reported as `subscription_plan.deleted`, and the control plane deletes its copy.

## Attach plans to an API

Subscription plans aren't available on every API automatically. When creating or editing an API in [Manage APIs](manage-apis.md), select which plans apply under **Applicable Subscription Plans**. If no plans are attached, the API is accessible without a subscription plan.

An API refers to a plan by its handle. If you publish or update an API with a handle that doesn't match any plan in your organization, the portal rejects the request with `400 Bad Request` and names the unknown handle:

```json
{
  "status": "error",
  "code": "COMMON_VALIDATION_ERROR",
  "message": "Bad Request",
  "errors": [{ "message": "Subscription plans not found: small." }]
}
```

Create the plan first, or correct the handle, and publish again. A rejected create stores nothing, and a rejected update leaves the API's existing plans unchanged.

You can take a plan off an API even when it has subscriptions. Its subscribers keep the plan, and the API's page shows it to them as **No longer offered**. New subscriptions and plan changes use only the plans the API offers.

APIs published from the API Control Plane bring the plans their publisher chose. See [Attach subscription plans to an API](../../../api-control-plane/next/subscription-plans/attach-plans-to-an-api.md).

## Plans created before conditions

Plans saved by earlier releases keep working after the upgrade:

| Earlier limit | Shown as |
|---|---|
| Request limits | A **Request count** condition, with each limit as a window, shortest first |
| A total token limit | A **Token count** condition counting total tokens |
| Event or bandwidth limits | Not shown. They stay stored as they are. |

Editing only a plan's name or description leaves it stored as it was. Saving its conditions or limits moves it to conditions, and keeps its event and bandwidth limits stored.

!!! warning "PostgreSQL and SQL Server"
    Before you start the upgraded portal, run its migration script for your database (`postgres.sql` or `sqlserver.sql`, under `portals/api-portal/migrations/storage/`). The schema files don't add columns to an existing database. The script is safe to run again. Until it has run, plans keep their request and total token limits, other conditions are refused with `503`, and deprecating a plan is refused with `503`. For more information, see [Upgrade plans created before conditions](../../../api-control-plane/next/subscription-plans/upgrade-existing-plans.md).
