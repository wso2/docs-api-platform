---
title: "Attach subscription plans to an API"
description: "Choose the subscription plans an API offers on the Usage Plans page, attach the policies that enforce them, and choose which plans each API Portal lists."
canonical_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/attach-plans-to-an-api/
md_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/attach-plans-to-an-api.md
tags:
  - api-control-plane
  - subscription-plans
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-18
content_type: "how-to"
---

# Attach subscription plans to an API

An API offers subscription plans in two places:

| Where | What you do |
|---|---|
| API > **Develop** > **Usage Plans** | Choose the plans the API offers, and attach the policies that enforce them. |
| API > **Publish** > **Configure & Publish** > **Subscription Plans** | Choose which of those plans each API Portal lists. |

**Usage Plans** is available for REST and GraphQL APIs. An MCP proxy has no **Usage Plans** page. Set the plans it offers in its `subscriptionPlans` field through the Platform API. Then add the policies that enforce them, as described in [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md). An LLM proxy doesn't take plans yet: neither the console nor the Platform API attaches a plan to one.

## Before you begin

- Create the plans in **Manage** > **Subscription Plans**. See [Create and manage subscription plans](create-subscription-plans.md).
- You need permission to update the API. Without it, or when the API is managed by a gateway, **Usage Plans** is read-only.

## The Usage Plans page

Open the API, and then select **Develop** > **Usage Plans**. Beside the **Usage Plans** heading, a summary shows how many plans are attached, for example **2 of 5 plans attached**. If the attached plans need policies that the API doesn't have yet, a warning under the heading lists them (see [Policies that are still missing](#policies-that-are-still-missing)).

The page lists the organization's active plans that haven't expired or been deprecated in a table:

| Column | What it shows |
|---|---|
| (checkbox) | Selected when the API offers the plan. |
| **Plan** | The plan's current name. A long name is cut short; hover over it to read all of it. A plan made inactive, expired, or deprecated after it was attached shows an **Inactive**, **Expired**, or **Deprecated** status chip under its name. It stays attached, and keeps serving the API's subscribers, until you clear it. Once you clear it and save, it leaves the list and can't be attached again. An inactive plan can be attached again once it is active. |
| **Description** | The plan's description on one line. A long description is cut short; hover over it to read all of it. |
| **Conditions** | One chip per limit, for example **Requests** `100 / min`. Hover over **+N** for the rest. A plan with no conditions shows **Unlimited**. |
| **Pricing** | Free, or the plan's price. |

Deprecated, expired, and inactive plans aren't offered for attaching. A deleted plan is no longer shown.

If no active plans exist, the page shows **No subscription plans**, with a pointer to **Manage** > **Subscription Plans**.

## Attach plans

1. Select the checkbox of each plan the API should offer. To select every plan, select the checkbox in the table header (**Attach all plans**).

2. If the plans need policies the API doesn't have yet, the **Attach required policies?** dialog lists them. It shows each policy's Policy Hub name, identifier, and version, for example **Subscription Validation**, `subscription-validation`, and `v2`:

    - Select **Attach policies** to add them to the API's global policies. The console places `subscription-validation` ahead of the other subscription policies, because they read what it records. If the API has an authentication policy that records the caller's application, keep that policy before `subscription-validation`. A request without `Subscription-Key` can then be matched to its subscription through its application.
    - Select **Skip** to attach the plans without them. You can add the policies later with **Attach** in the warning under the page heading, or on **Develop** > **Policies**.

    After you attach them, the page confirms: **Policies attached. Save and deploy the API to apply them.**

3. A bar at the bottom of the page shows the number of unsaved changes, for example **1 unsaved change**. Select **Save changes**. To undo your changes instead, select **Discard**.

    The plans and policies are saved together, and the page shows **Usage plans saved. Deploy the API to apply them on the gateway.**

4. Redeploy the API to its gateways, so that they get the new plans and policies. For a GraphQL API, see [Deploy a GraphQL API](../graphql-apis/deploy-graphql-api.md).

!!! note
    Nothing is deployed automatically. Until you redeploy the API, the gateway keeps its previous plans and policies.

### Which policies a plan needs

| Plan condition | Policy offered |
|---|---|
| Any plan, including one with no conditions (unlimited) | `subscription-validation`, which checks that the caller has an active subscription. If the API has none, the console attaches v2, which passes the plan's conditions to the policies after it; an unlimited plan needs nothing more. If the API already has a version, the console keeps it and offers no other: an API with v1 keeps v1 until you migrate it (see below). |
| Request count, on an API that already has `subscription-validation` v1 | Nothing more. Version 1 enforces only one window of the condition: its first one-unit window, such as per 1 minute. If no window is one unit long, v1 counts the first window per one unit, so it enforces 1,000 per 2 hours as 1,000 per hour. |
| Request count, with `subscription-validation` v2 | `subscription-request-ratelimit`, which enforces every window. The console offers it in the same dialog as v2. v2 enforces no limit itself, so this policy is mandatory for plans with request limits: until it is attached, the page lists it under **You have not yet attached the following required policies:**, and selecting such a plan offers it. To move an API from v1 to v2, see [Move an API to subscription-validation v2](#move-an-api-to-subscription-validation-v2). Unlimited plans need only `subscription-validation`. |
| Custom condition that names its policy | That policy, at the version given in the plan, when the Policy Hub has it or a gateway has synced it. Otherwise, the console doesn't attach it, and a warning lists it instead. |
| Custom condition that names no policy | None. The console shows nothing for it: you attach its policy yourself. See [Enforce a custom condition](#enforce-a-custom-condition). |
| Tool-call count, token count | None. A REST or GraphQL API never sees MCP tool calls or LLM token counts, so these conditions don't apply to it. |

A policy that several plans need is attached once. Two major versions of the same policy, such as `region-guard` v1 and v2, are both attached.

### Move an API to `subscription-validation` v2

The console keeps an API's `subscription-validation` v1. These steps replace it with v2 at the API level, so every operation then requires a subscription. If v1 is on only some of the API's resources, or configured differently on them, don't use these steps. Instead, on **Develop** > **Policies**, remove v1 from each of those resources, noting the header or cookie that v1 reads on each one. Add v2 to the same resources with the same header or cookie, and add `subscription-request-ratelimit` v1 after it. Then save, and redeploy the API. If the available policies don't list v2, make the change in the API's YAML, see [Migrate from subscription-validation v1](../../../api-gateway/next/policies/subscription-plan-policies.md#migrate-from-subscription-validation-v1).

To replace v1 that applies to the whole API, follow these steps:

1. On **Develop** > **Policies**, note the header or cookie that v1 reads, if it isn't the default `Subscription-Key` header. Remove `subscription-validation` from the API, and then select **Save changes**. Don't redeploy the API yet.
2. Open **Develop** > **Usage Plans**. The warning under the heading lists `subscription-validation` `v2`. It also lists `subscription-request-ratelimit` `v1` if an attached plan has a request count condition. If no plan is attached, there's no warning: add `subscription-validation` v2 on **Develop** > **Policies** instead, select **Save changes**, and continue at step 5. Don't redeploy before v2 is saved.
3. In the warning, select **Attach**, and then select **Attach policies**. The console places v2 before the policies that read what it records.
4. Select **Save changes**. Don't redeploy the API yet.
5. v2 is attached with the default `Subscription-Key` header. If v1 read another header or a cookie, set the same one on v2 on **Develop** > **Policies**, and then select **Save changes**.
6. Redeploy the API.

v2 enforces no limit itself, so `subscription-request-ratelimit` is mandatory for plans with request limits. Without it, those subscribers' requests aren't limited. The warning in step 2 looks only at the attached plans. A detached plan's subscribers keep using the API, and a live API Portal listing can still take new subscriptions to it. So if a detached plan has a request limit, and it has subscriptions or a live listing still offers it, add `subscription-request-ratelimit` yourself before you redeploy. For the YAML form of this change, see [Migrate from subscription-validation v1](../../../api-gateway/next/policies/subscription-plan-policies.md#migrate-from-subscription-validation-v1).

### Enforce a custom condition

The gateway doesn't enforce a custom condition itself. A custom policy that you write and add to the gateway reads the condition and enforces it.

Before you start:

- Write the policy, with the `conditionName` parameter that maps it to the condition's **Condition name**. See [Write a policy for a custom condition](../../../api-gateway/next/policies/subscription-plan-policies.md#write-a-policy-for-a-custom-condition).
- Build the policy into your gateway. See [Building Gateway with Custom Policies](../../../api-gateway/next/policies/custom-policies/building-gateway-with-custom-policies.md).
- Unless the Policy Hub has the policy, sync it from the gateway's **Policies** tab with **Sync**. The console attaches only a policy that the Policy Hub has or that a gateway has synced.

Then attach it in one of these two ways, depending on whether the plan names the policy.

=== "The plan names the policy"

    You entered the **Policy name** and **Policy version** when you created the condition, for example `region-guard` `v1`.

    1. On **Develop** > **Usage Plans**, select the plan. If the API has no `subscription-validation` yet, the **Attach required policies?** dialog lists `subscription-validation v2` and `region-guard v1`, and `subscription-request-ratelimit v1` too if the plan has a request count condition.
    2. Select **Attach policies**. The console adds them to the API's global policies, `subscription-validation` first, and sets the `conditionName` parameter of `region-guard` to the condition's **Condition name**, for example `region-limit`. You don't need to set it yourself.
    3. Select **Save changes**. If the API has `subscription-validation` v2, redeploy the API.

    If the API already has `subscription-validation` v1, the dialog lists only `region-guard v1`, and the console keeps v1. v1 doesn't pass the plan's conditions to the policies after it. So don't redeploy after step 3. First move the API to v2, as described in [Move an API to subscription-validation v2](#move-an-api-to-subscription-validation-v2), and then redeploy it.

    If several custom conditions name the same policy and version, for example `region-limit` and `region-quota` both naming `region-guard` v1, the console attaches the policy once for each condition, each with its own `conditionName`.

    Until `region-guard` is attached, the **Usage Plans** page lists it under **You have not yet attached the following required policies:**. When you detach the last plan that needs it, the **Remove unused policies?** dialog offers to remove it.

=== "The plan names no policy"

    The console doesn't know which policy enforces the condition, so it offers nothing and shows no warning for it.

    1. On **Develop** > **Usage Plans**, select the plan. If the API has no `subscription-validation`, the **Attach required policies?** dialog offers `subscription-validation` `v2` and any other policies the plan needs. Select **Attach policies**.
    2. Select **Save changes**.
    3. If the API has `subscription-validation` v1, move it to v2. See [Move an API to subscription-validation v2](#move-an-api-to-subscription-validation-v2), but don't redeploy yet.
    4. Open **Develop** > **Policies**, and add your policy to the API's **Global policies**, after `subscription-validation`. It then runs on every request that `subscription-validation` checks.
    5. Set the policy's `conditionName` parameter to the condition's **Condition name**, for example `region-limit`. The console doesn't set it for you, because the plan doesn't name the policy.
    6. Select **Save changes**, and then redeploy the API.

!!! warning
    A custom policy needs `subscription-validation` `v2` before it in the chain. Only v2 records the subscriber's plan conditions for the policies after it. With v1, or with the policy placed before it, the policy finds no conditions.

For the policies that enforce every window and every kind of condition, see [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md).

### When `subscription-validation` is on the API's resources

If `subscription-validation` is attached to the API's resources (operations) rather than to the whole API:

- When every resource has it, configured the same way, it moves to the API level with the same version and parameters, rather than being added a second time. The **Attach required policies?** dialog marks it **Moved from the API's resources to the API**.
- When only some resources have it, or they configure it differently, nothing is attached. The **Attach the policies on the Policies page** dialog explains why. Select **OK**: the plans stay selected, and you attach the policies on **Develop** > **Policies**, to the resources that have `subscription-validation`.

### Policies that are still missing

While an attached plan needs a policy that the API doesn't have, the page shows the warning **You have not yet attached the following required policies:** with the list, under the page heading. For a custom condition's policy, the warning also appears when the policy is on the API but no instance of it has that condition's `conditionName`. A condition doesn't limit requests until its policy is attached and the API is redeployed.

## Detach plans

You can detach any plan, also one that an API Portal lists for this API. When you save, the plan is taken out of the API's drafts on every API Portal, since a draft offers only the API's plans. In the same way, when an API that offered no plans gets its first plans, its drafts keep only those. A live listing keeps offering the plan until you publish the API to that portal again, and the subscriptions already on it keep working.

1. Clear the checkbox of each plan the API should no longer offer. To clear every plan, clear the checkbox in the table header (**Detach all plans**).

    If a plan you clear is inactive, expired, or deprecated, the **Remove this plan?** dialog warns that you can't attach it again after you save. Select **Remove** to continue, or **Cancel** to keep the plan.

2. If no remaining plan needs some of the API's subscription policies, the **Remove unused policies?** dialog lists them. A detached plan's subscribers keep using the API. So keep a policy that their plan still needs, such as `subscription-request-ratelimit`, until no API Portal lists the plan and its subscriptions end. A live listing keeps offering the plan until you publish the API to that portal again, and developers can still subscribe to it there:
    - Select **Remove policies** to remove them from the API's global policies when you save.
    - Select **Keep** to leave them on the API.
3. Select **Save changes**, and then redeploy the API.

## Choose the plans each API Portal lists

1. Open the API, and then select **Publish**. The page lists the API Portals you can publish to.
2. On the portal's card, select **Configure & Publish**. For an API not yet on that portal, the card has a split button: select the arrow, choose **Configure & Publish**, and then select the button. The publish page for that portal opens. Selecting **Publish** on the split button instead publishes right away, without the publish page: the listing offers the plans attached on **Usage Plans** that are active, not expired, and not deprecated.
3. Select the **Subscription Plans** tab. It lists the plans attached on **Usage Plans**, each as a card with its name, its expiry date (**Expires** _`date`_) under the name when the plan expires, and its description. A long name is cut short; hover over it to read all of it. A summary shows how many are selected, for example **2 of 2 plans selected**.

    An attached plan that is inactive, expired, or deprecated is greyed, with an **Inactive**, **Expired**, or **Deprecated** status chip, and can't be selected. Once the API is published on the portal, a plan the draft or the live listing already selects stays selected until you clear it; once cleared it can't be selected again. Before the first publish, such a plan is cleared from the selection. You can save the draft with it, but you can't publish with a deprecated plan selected, nor with an inactive or expired plan the live listing doesn't already offer: clear it first.

    If no plans are attached, the tab shows **No usage plans attached**, with **Attach plans in Develop › Usage Plans**.

    When nothing has been saved for this portal yet, no draft and no live listing, every active plan attached on **Usage Plans** starts selected. Once a draft or a live listing exists, the tab shows its selection instead; with no draft, the live listing's. A plan attached on **Usage Plans** later is added selected to a draft for a portal the API isn't published to yet, but listed unselected once the API is published there. Detaching a plan takes it out of the draft and selects nothing else; a plan you cleared in the draft stays cleared. This doesn't apply to an API's first plans. When an API that had no plans attached gets its first ones, they aren't added to its drafts: each draft keeps its selection, and only plans that aren't attached are taken out. A draft saved with no plans selected stays that way until you select them.

    If the draft doesn't select a plan the live listing offers, or the live listing offers a plan that is no longer attached, a warning names it: publishing the draft removes the plan from the API Portal, and developers can no longer subscribe to it. To keep offering a plan that is no longer attached, attach it again on **Usage Plans** and select it here.

4. Clear the plans that this API Portal shouldn't offer, or select more. **Select all** selects every active attached plan.
5. Select **Save Draft** to keep the selection, or **Publish** (**Republish** for an API already on the portal) to make it live.

A listing offers only plans attached to the API. Once the API has plans attached, the Platform API refuses a draft or a publish that offers another plan (`400`), also through the REST API. It also refuses an inactive, expired, or deprecated plan, unless the live listing offers it. Once the API is published on the portal, a plan the draft already selects is also kept. A publish is refused while a deprecated plan is selected (`409`), or an inactive or expired one the live listing doesn't offer (`400`).

## Next steps

- [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md)
- [Upgrade plans created before conditions](upgrade-existing-plans.md)
