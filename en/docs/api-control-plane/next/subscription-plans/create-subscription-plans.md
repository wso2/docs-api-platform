---
title: "Create and manage subscription plans"
description: "Create subscription plans with request, tool-call, token, and custom conditions in the API Control Plane, and edit, deactivate, or deprecate them."
canonical_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/create-subscription-plans/
md_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/create-subscription-plans.md
tags:
  - api-control-plane
  - subscription-plans
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-18
content_type: "how-to"
---

# Create and manage subscription plans

Subscription plans belong to the organization, so every API in it can offer them. You manage them in **Manage** > **Subscription Plans**. For the concepts, see [Subscription plans overview](overview.md).

## Before you begin

You need permission to manage the organization's subscription plans. To create paid plans, set up billing and the meters you want to charge for first.

## View plans

Select **Manage** > **Subscription Plans**. The list shows each plan's:

| Column | What it shows |
|---|---|
| **Name** | The plan name that subscribers see. |
| **Conditions** | One chip for each limit or custom condition, for example **Requests** `100 / min` or **Tokens** `50,000 / day`. Up to three chips are shown; hover over **+N** to see the rest. A plan with no conditions shows **Unlimited**. |
| **Pricing** | Free, or the plan's price. |
| **Status** | Whether the plan is active. Only active plans can be attached to APIs. A deprecated plan shows **Deprecated** and is listed after the current plans. |
| **Actions** | A switch to activate or deactivate the plan, and actions to edit or deprecate it. A deprecated plan can only be viewed. |

Use **Search plans** to filter the list by name.

## Create a plan

1. Select **Manage** > **Subscription Plans**, and then select **Create plan**.
2. Enter the plan details:

    - **Plan name**: Required, for example `Gold`. It must be unique in the organization, including the names of deprecated plans. It can't be changed once an API Portal offers the plan or it has subscribers.
    - **Description**: Optional. What subscribers get on this plan, up to 1,023 characters. API Portals show it on the plan card.

3. Under **Conditions**, select **Add condition**, and then choose a condition type:

    - **Request count**: Limits how many requests a subscriber makes.
    - **Tool-call count**: Limits how many MCP tools a subscriber calls.
    - **Token count**: Limits how many LLM tokens a subscriber uses.
    - **Custom**: Your own condition, read by a policy you write.

    A plan can have one condition of each built-in type. A type the plan already has is marked **Added** in the menu.

4. For a built-in condition, set its limits:

    1. Enter the **Count**, and then the **Window length** and **Window unit** (**Minute**, **Hour**, **Day**, or **Month**). For example, `100` per `1` `Minute`.
    2. To add another window, select **Add limit**. A condition can have up to ten limits, each of a different length.
    3. Set **Block requests when quota is reached**:
        - **On**: reject requests that exceed the limit with `429`. For a token count, the request that uses up the quota still succeeds, and later requests are rejected.
        - **Off**: let them through and report them as over quota, so overage can be charged.
    4. For a token count, choose **Tokens counted**: **Total tokens**, **Prompt tokens**, or **Completion tokens**.

5. For a custom condition:

    1. Enter the **Condition name**, using lowercase letters, digits, and hyphens, starting with a letter, for example `region-limit`.
    2. Select **Add value** to add each key-value pair the policy reads, for example `zone` = `eu`.
    3. Optional: under **Custom policy (optional)**, enter the **Policy name** and **Policy version** of the policy that enforces the condition, for example `region-guard` `v1`. If you leave **Policy version** empty, `v1` is used.
        - With a policy named, the console offers to attach that policy whenever the plan is attached to an API, with the policy's `conditionName` parameter set to this condition's name.
        - With no policy named, the console offers nothing for this condition. You attach the policy that enforces it yourself, on the API's **Policies** page.

        For both cases, see [Enforce a custom condition](attach-plans-to-an-api.md#enforce-a-custom-condition).

6. Optional: set the pricing, and an **Expiry date** after which the plan stops accepting subscriptions.
7. Select **Add plan**.

Leave **Conditions** empty for an unlimited plan.

!!! tip "Validation"
    The console checks each field as you type and shows what to fix. Counts and window lengths must be whole numbers of at least 1.

## Edit a plan

1. In **Manage** > **Subscription Plans**, select the plan's **Edit** action.
2. Change the fields, and then select **Save changes**.

What you can change depends on where the plan is offered. Attaching a plan to an API locks nothing: the API shows the plan's current name.

| The plan is | Name | Conditions and expiry | Description and status | Pricing |
|---|---|---|---|---|
| Not offered, or attached to APIs only | Can change | Can change | Can change | Can't change |
| In an API Portal publication draft | Locked | Can change | Can change | Can't change |
| Published to an API Portal, or has subscribers | Locked | Locked | Can change | Can't change |

A locked field is read-only in the dialog, with the reason under it, for example **Offered in a portal draft or publication, or has subscriptions, so the name can't change.** To change a locked value, create a new plan, attach it, and move subscribers to it.

A changed plan is sent to the gateways that already hold it, those of APIs with subscriptions on it. Other gateways get it with its subscriptions: when a subscription is made or changed, when an API is deployed, and when the gateway reconnects. See [How plans reach the gateway](overview.md#how-plans-reach-the-gateway). API Portals get the updated plan the next time an API that offers it is published to them.

## Activate or deactivate a plan

Use the switch in the **Actions** column. An inactive plan can't be attached to more APIs or offered in a new API Portal publication. APIs that already offer it keep it listed on **Usage Plans** as **Inactive**. You can detach it at any time: it then leaves the API's drafts, and a live listing keeps it until the API is next published to that portal.

## Deprecate a plan

The console doesn't delete plans. You deprecate a plan you no longer want to offer, and its current subscribers keep it.

Through the REST API, `POST /subscription-plans/deprecate` with `{"id": "<plan id>"}` deprecates a plan. `DELETE /subscription-plans/{subscriptionPlanId}` deletes a plan only while nothing uses it. No API attaches it, no API Portal draft or publication offers it, and it has no subscriptions. Otherwise, the request fails with `409 SUBSCRIPTION_PLAN_IN_USE`.

1. Select the plan's **Deprecate** action. When APIs have the plan attached, the dialog says how many, for example **It is attached to 3 APIs, which can no longer publish it.**
2. Type the plan name to confirm, and then select **Deprecate**.

A deprecated plan:

- keeps working for its current subscribers, on every gateway;
- can't be changed, attached to more APIs, offered in a new publication, or subscribed to;
- stays on the APIs and API Portal listings that already offer it, marked **Deprecated**, until you remove it there. Once removed, it can't be added again;
- keeps its name, so no other plan in the organization can take it.

Deprecating a plan can't be undone. To replace it, create a plan with a new name, attach it, and publish it.

## Next steps

- [Attach plans to an API](attach-plans-to-an-api.md)
- [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md)
