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

**Usage Plans** is available for REST and GraphQL APIs. For an MCP proxy, set the plans it offers in its `subscriptionPlans` field through the Platform API. Then add the policies that enforce them, as described in [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md).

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

    - Select **Attach policies** to add them to the API's global policies. The console adds `subscription-validation` ahead of the other subscription policies. If the API has an authentication policy, keep it before `subscription-validation`, so that a caller who doesn't send `Subscription-Key` is matched to their subscription through their application.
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
| Any plan, including one with no conditions (unlimited) | `subscription-validation`, which checks that the caller has an active subscription. If the API has none, the console attaches v2; an unlimited plan needs nothing more. If the API already has a version, the console keeps it and offers no other: an API with v1 keeps v1 until you migrate it (see below). |
| Request count, on an API that already has `subscription-validation` v1 | Nothing more. Version 1 enforces only one window of the condition: its first one-unit window, such as per 1 minute. If no window is one unit long, v1 counts the first window per one unit. |
| Request count, with `subscription-validation` v2 | `subscription-request-ratelimit`, which enforces every window. The console offers it in the same dialog as v2. v2 enforces no limit itself, so this policy is mandatory for plans with request limits: until it is attached, the page lists it under **You have not yet attached the following required policies:**, and selecting such a plan offers it. To move an API from v1 to v2, see [Move an API to subscription-validation v2](#move-an-api-to-subscription-validation-v2). Unlimited plans need only `subscription-validation`. |
| Custom condition that names its policy | That policy, at the version given in the plan, when the Policy Hub has it or a gateway has synced it. Otherwise, the console doesn't attach it, and a warning lists it instead. |
| Custom condition that names no policy | None. The console shows nothing for it: you attach its policy yourself. See [Enforce a custom condition](#enforce-a-custom-condition). |
| Tool-call count, token count | None. A REST or GraphQL API never sees MCP tool calls or LLM token counts, so these conditions don't apply to it. |

### Move an API to `subscription-validation` v2

The console keeps an API's `subscription-validation` v1. These steps replace it with v2 at the API level, so every operation then requires a subscription. If v1 is on only some of the API's resources, or configured differently on them, don't use these steps. Instead, on **Develop** > **Policies**, remove v1 from each of those resources, noting the header and the cookie that v1 reads on each one. Add v2 to the same resources with the same header and cookie, and add `subscription-request-ratelimit` v1 after it. Then save, and redeploy the API. If the available policies don't list v2, make the change in the API's YAML, see [Migrate from subscription-validation v1](../../../api-gateway/next/policies/subscription-plan-policies.md#migrate-from-subscription-validation-v1).

To replace v1 that applies to the whole API, follow these steps:

1. On **Develop** > **Policies**, note the header that v1 reads, if it isn't the default `Subscription-Key` header, and the cookie it reads, if any. Remove `subscription-validation` from the API, and then select **Save changes**. Don't redeploy the API yet.
2. Open **Develop** > **Usage Plans**. The warning under the heading lists `subscription-validation` `v2`. It also lists `subscription-request-ratelimit` `v1` if an attached plan has a request count condition. If no plan is attached, there's no warning: add `subscription-validation` v2 on **Develop** > **Policies** instead, select **Save changes**, and continue at step 5. Don't redeploy before v2 is saved.
3. In the warning, select **Attach**, and then select **Attach policies**. The console adds v2 ahead of the other subscription policies.
4. Select **Save changes**. Don't redeploy the API yet.
5. v2 is attached with the default `Subscription-Key` header and no cookie. If v1 read another header, a cookie, or both, set the same ones on v2 on **Develop** > **Policies**, and then select **Save changes**.
6. Check the plans you've detached from the API. If one has a request limit, and it still has subscribers or an API Portal still lists it, add `subscription-request-ratelimit` after v2 on **Develop** > **Policies**, and then select **Save changes**. The warning in step 2 covers only attached plans, so it doesn't list this policy for them.
7. Redeploy the API.

v2 enforces no limit itself, so `subscription-request-ratelimit` is mandatory for plans with request limits. Without it, those subscribers' requests aren't limited. For the YAML form of this change, see [Migrate from subscription-validation v1](../../../api-gateway/next/policies/subscription-plan-policies.md#migrate-from-subscription-validation-v1).

### Enforce a custom condition

The gateway doesn't enforce a custom condition itself. A custom policy that you write and add to the gateway reads the condition and enforces it.

Before you start:

- Write the policy, with the `conditionName` parameter that maps it to the condition's **Condition name**. See [Write a policy for a custom condition](../../../api-gateway/next/policies/subscription-plan-policies.md#write-a-policy-for-a-custom-condition).
- Build the policy into your gateway. See [Building Gateway with Custom Policies](../../../api-gateway/next/policies/custom-policies/building-gateway-with-custom-policies.md).
- Unless the Policy Hub has the policy, sync it from the gateway's **Policies** tab with **Sync**. The console attaches only a policy that the Policy Hub has or that a gateway has synced.

Then attach it in one of these two ways, depending on whether the plan names the policy.

=== "The plan names the policy"

    Use this when you entered a **Policy name** and **Policy version** on the condition, for example `region-guard` `v1`. The console then attaches and configures the policy for you.

    1. On **Develop** > **Usage Plans**, select the plan. If the API has no `subscription-validation` yet, the **Attach required policies?** dialog lists:
        - `subscription-validation v2`;
        - `region-guard v1`;
        - `subscription-request-ratelimit v1`, if the plan also has a request count condition.
    2. Select **Attach policies**. The console adds them to the API's global policies, with `subscription-validation` first. It also sets `region-guard`'s `conditionName` parameter to the condition's **Condition name**, for example `region-limit`, so you don't have to.
    3. Select **Save changes**, and then redeploy the API.

    !!! note "If the API already has `subscription-validation` v1"
        The dialog lists only `region-guard v1`, and the console keeps v1. `region-guard` enforces nothing with v1. So after step 3, **don't redeploy yet**: first [move the API to `subscription-validation` v2](#move-an-api-to-subscription-validation-v2), and then redeploy.

    Good to know:

    - **Several conditions, same policy:** if `region-limit` and `region-quota` both name `region-guard` v1, the console attaches the policy once per condition, each with its own `conditionName`.
    - **Not attached yet:** until `region-guard` is attached, the **Usage Plans** page lists it under **You have not yet attached the following required policies:**.
    - **Detaching:** when you detach the last plan that needs `region-guard`, the **Remove unused policies?** dialog offers to remove it.

=== "The plan names no policy"

    Use this when the condition has no **Policy name**. The console can't tell which policy enforces it, so it doesn't offer one or warn about it: you add and configure the policy yourself.

    1. On **Develop** > **Usage Plans**, select the plan. If the API has no `subscription-validation`, the **Attach required policies?** dialog offers `subscription-validation v2` and any other policies the plan needs. Select **Attach policies**.
    2. Select **Save changes**.
    3. If the API has `subscription-validation` v1, [move it to v2](#move-an-api-to-subscription-validation-v2), but **don't redeploy yet**.
    4. Open **Develop** > **Policies**, and add your policy to the API's **Global policies**, **after** `subscription-validation`. It then runs on every request that `subscription-validation` checks.
    5. Set the policy's `conditionName` parameter to the condition's **Condition name**, for example `region-limit`.
    6. Select **Save changes**, and then redeploy the API.

!!! warning
    A custom policy works only after `subscription-validation` `v2`. With v1, or with your policy placed before v2, it can't read the plan's conditions and enforces nothing.

For the policies that enforce every window and every kind of condition, see [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md).

### When `subscription-validation` is on the API's resources

If `subscription-validation` is attached to the API's resources (operations) rather than to the whole API:

- When every resource has it, configured the same way, it moves to the API level with the same version and parameters, rather than being added a second time. The **Attach required policies?** dialog marks it **Moved from the API's resources to the API**.
- When only some resources have it, or they configure it differently, nothing is attached. The **Attach the policies on the Policies page** dialog explains why. Select **OK**: the plans stay selected, and you attach the policies on **Develop** > **Policies**, to the resources that have `subscription-validation`.

### Policies that are still missing

While an attached plan needs a policy that the API doesn't have, the page shows the warning **You have not yet attached the following required policies:** with the list, under the page heading. For a custom condition's policy, the warning also appears when the policy is on the API but no instance of it has that condition's `conditionName`. A condition doesn't limit requests until its policy is attached and the API is redeployed.

## Detach plans

You can detach any plan, also one that an API Portal lists for this API. When you save, the plan is taken out of the API's drafts on every API Portal. A live listing keeps offering the plan until you publish the API to that portal again, and the subscriptions already on it keep working.

1. Clear the checkbox of each plan the API should no longer offer. To clear every plan, clear the checkbox in the table header (**Detach all plans**).

    If a plan you clear is inactive, expired, or deprecated, the **Remove this plan?** dialog warns that you can't attach it again after you save. Select **Remove** to continue, or **Cancel** to keep the plan.

2. If no remaining plan needs some of the API's subscription policies, the **Remove unused policies?** dialog lists them. A detached plan's subscribers keep using the API. So keep a policy that their plan still needs, such as `subscription-request-ratelimit`, until no API Portal lists the plan and its subscriptions end. A live listing keeps offering the plan until you publish the API to that portal again, and developers can still subscribe to it there:
    - Select **Remove policies** to remove them from the API's global policies when you save.
    - Select **Keep** to leave them on the API.
3. Select **Save changes**, and then redeploy the API.

## Choose the plans each API Portal lists

1. Open the API, and then select **Publish**. The page lists the API Portals you can publish to.
2. On the portal's card, open the publish page:
    - **API already on this portal:** select **Configure & Publish**.
    - **API not yet on this portal:** the card has a split button. Select its arrow, choose **Configure & Publish**, and then select the button.

    !!! note
        Selecting **Publish** on the split button publishes right away, without opening the publish page. The listing then offers every plan attached on **Usage Plans** that is active, not expired, and not deprecated.

3. Select the **Subscription Plans** tab. It shows one card per plan attached on **Usage Plans**, with:
    - the plan's name (hover over a long name to read all of it);
    - **Expires** _`date`_ under the name, if the plan has an expiry date;
    - the plan's description.

    A summary at the top shows how many are selected, for example **2 of 2 plans selected**. If the API has no plans attached, the tab shows **No usage plans attached** instead, with a link: **Attach plans in Develop › Usage Plans**.

4. Select the plans this API Portal should offer, and clear the others. **Select all** selects every active attached plan.
5. Select **Save Draft** to keep the selection for later, or **Publish** (**Republish** for an API already on the portal) to make it live.

### Which plans start selected

| Situation | What the tab selects |
|---|---|
| Nothing saved for this portal yet (no draft, no live listing) | Every active plan attached on **Usage Plans** |
| A draft exists | The draft's selection |
| No draft, but the API is live on the portal | The live listing's plans |

Later changes on **Usage Plans** update the selection like this:

- **You attach a plan:** if the API isn't published on this portal yet, the plan is added to the draft, already selected. Once the API is published there, the plan is listed but not selected.
- **You detach a plan:** it's removed from the draft. No other plan is selected in its place.
- **The API gets its first plans:** they aren't added to existing drafts. Each draft keeps its own selection.

A plan you cleared stays cleared, and a draft saved with no plans selected stays empty until you select some.

### Inactive, expired, and deprecated plans

These plans are greyed out with an **Inactive**, **Expired**, or **Deprecated** chip, and you can't select them.

- **Before the API's first publish on this portal**, they are cleared from the selection.
- **After the API is published**, a plan that the draft or the live listing already selects stays selected until you clear it. Once you clear it, you can't select it again.

You can save a draft that still selects one of these plans, but to publish you must first clear:

- any **deprecated** plan; and
- any **inactive** or **expired** plan that the live listing doesn't already offer.

### Plans the portal will stop offering

The tab shows a warning naming a plan when:

- the live listing offers it, but the draft doesn't select it; or
- the live listing offers it, but it's no longer attached to the API.

Publishing the draft removes that plan from the API Portal, and developers can no longer subscribe to it. To keep offering a plan that's no longer attached, attach it again on **Usage Plans**, and then select it here.

## Next steps

- [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md)
- [Upgrade plans created before this version (conditions)](upgrade-existing-plans.md)
