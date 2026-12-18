---
title: "Subscription plans overview"
description: "How subscription plans and their conditions limit what each subscriber can use, from creating a plan to enforcing it on the gateway."
canonical_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/overview/
md_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/overview.md
tags:
  - api-control-plane
  - subscription-plans
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-18
content_type: "concept"
---

# Subscription plans overview

A *subscription plan* is a usage tier that subscribers choose when they subscribe to an API, for example Bronze, Gold, or Platinum. A plan's conditions say how much a subscriber can use in each time window. They limit how many requests the subscriber makes, how many MCP tools they call, or how many LLM tokens they consume.

Plans are defined once for the organization. Each API then attaches the plans it offers, and the gateway enforces the subscriber's plan on every request.

## How plans work

| Step | Who | Where | What happens |
|---|---|---|---|
| 1. Create plans | Organization admin | **Manage** > **Subscription Plans** | Define each plan's conditions, and optionally its pricing and expiry. See [Create and manage subscription plans](create-subscription-plans.md). |
| 2. Attach plans to an API | API developer | API > **Develop** > **Usage Plans** | Choose the plans the API offers. The console offers to attach the policies those plans need. This page is for REST and GraphQL APIs. An MCP proxy offers the plans in its `subscriptionPlans` field instead. See [Attach plans to an API](attach-plans-to-an-api.md). |
| 3. Deploy | API developer | API > **Deploy** | The gateway receives the API with its policies, and its existing subscriptions, each with its plan. |
| 4. Publish | API publisher | API > **Publish** > **Subscription Plans** | Choose which of the attached plans each API Portal lists. On a portal with nothing saved yet, the attached plans that are active, not deprecated, and not expired start selected. |
| 5. Subscribe | API consumer | API Portal | The consumer picks a plan and gets a subscription token, sent in the `Subscription-Key` header. |
| 6. Enforce | Gateway | Policies on the API | The subscription policies check the subscription and count usage against the plan's conditions. |

!!! note
    A condition takes effect on an API only when the policy that enforces it is attached to that API. A plan with no conditions is unlimited: a subscription is still required, but its usage is not limited.

## Conditions

A plan holds up to 20 conditions. There are three built-in condition types, and you can add your own custom conditions.

| Condition | What it counts | Applies to | Enforced by |
|---|---|---|---|
| **Request count** | Each request to the API | REST and GraphQL APIs, and MCP proxies, where every MCP message counts, not only tool calls. LLM proxies don't take plans yet. | `subscription-validation` v1 (one window), or `subscription-request-ratelimit` (every window) |
| **Tool-call count** | Each MCP `tools/call` request | MCP proxies | `subscription-tool-ratelimit` |
| **Token count** | LLM tokens in each response: total, prompt, or completion tokens | LLM proxies, once plans can be attached to them. LLM proxies don't take plans yet: neither the console nor the Platform API attaches a plan to one. | `subscription-token-ratelimit` |
| **Custom** | Anything you define, as key-value pairs | Any API | A policy you write, which reads the condition |

A plan has at most one condition of each built-in type. For details of the enforcing policies, see [Subscription plan policies](../../../api-gateway/next/policies/subscription-plan-policies.md).

### Limits and time windows

Each built-in condition has one to ten limits. A limit is a count in a time window, for example 100 requests per minute or 1,000,000 tokens per month.

- A window is a number of minutes, hours, days, or months. A month is counted as 30 days.
- Two limits of one condition can't cover the same length of time. For example, 60 minutes and 1 hour clash.
- When a condition has several limits, every limit applies. A subscriber who uses up any of them is limited until that window resets.

!!! example
    A Gold plan with a request count of 100 per minute and 5,000 per day allows bursts of up to 100 requests a minute. The subscriber still can't make more than 5,000 requests in a day.

### What happens when a limit is reached

Each built-in condition has a **Block requests when quota is reached** setting:

| Setting | Gateway behavior | Use it for |
|---|---|---|
| **On** (reject) | Requests over the limit get `429 Too Many Requests`, with `Retry-After` and rate-limit headers. Tokens are counted after each response, so the request that uses up a token quota still succeeds, and later requests get the `429`. A `429` sent because the limit couldn't be checked carries no rate-limit headers. This happens when the rate limiter's Redis store is unavailable and its `failure_mode` is `closed`. | Hard quotas. This is the default. |
| **Off** (allow) | Requests over the limit go through. The gateway marks each of them as over quota in analytics. | Pay-as-you-go plans that charge overage separately. |

### Usage reported to analytics

When the rate-limit policies count a request, they record in the request's analytics data whether it was within the plan's quota. Billing systems can use this to charge overage on plans that allow requests past their limit.

| Analytics key | Value |
|---|---|
| `x-wso2-subscription-quota-status-<condition>` | `within` or `over` |
| `x-wso2-subscription-quota-action-<condition>` | `allowed` or `rejected`. Present only when over the quota. |
| `x-wso2-subscription-quota-limit-<condition>` | The window that was exceeded, for example `5 requests per 1 minute`. Present only when over the quota. |

`<condition>` is the built-in condition's ID: `requests`, `tool-calls`, or `tokens`. If the rate limiter itself fails, for example when its Redis store is unavailable, the request is not recorded as over quota.

### Custom conditions

A custom condition has a name and any key-value pairs, up to 4 KB in all. The name uses lowercase letters, digits, and hyphens, starting with a letter, for example `region-limit`. The gateway passes the pairs to the policies on the API, so a policy you write can read and enforce them. You can also record the policy that enforces the condition, by name and version. The console then offers to attach that policy when the plan is attached to an API.

## Plans that are in use

Subscribers and API Portals rely on a plan once a portal offers it or someone subscribes to it. So parts of the plan lock:

- the name is locked while an API Portal publication draft or publication offers the plan, or it has subscribers;
- the conditions and expiry are locked while an API Portal publication offers the plan, or it has subscribers.

Attaching a plan to an API locks nothing. A current plan's description and status can always change; a deprecated plan can't change at all. Pricing never changes. To change what a plan allows, create a new plan, attach it, and move subscribers to it. For the full rules, see [Edit a plan](create-subscription-plans.md#edit-a-plan).

A plan you no longer offer is deprecated, and its subscribers keep it. Only a plan nothing uses can be deleted, through the REST API. See [Deprecate a plan](create-subscription-plans.md#deprecate-a-plan).

## How plans reach the gateway

A gateway gets a plan with its subscriptions:

- each subscription is sent to the gateways of its API together with its plan;
- deploying an API sends its existing subscriptions and their plans to that gateway;
- a gateway that reconnects pulls the plans its subscriptions are on, deprecated plans included;
- a changed plan is sent to the gateways that already hold it, those of APIs with subscriptions on it.

Creating or deprecating a plan sends nothing, and neither does changing a plan no subscription is on yet. Once a plan has subscriptions, its name, conditions, and expiry are locked. A later change, such as to its status, reaches the gateways but doesn't change the limits they enforce.

A gateway keeps one plan of each name, which is why plan names are unique in the organization, deprecated plans included.

On **Usage Plans**, you can detach any plan from an API, even one an API Portal lists. Detaching it takes it out of the API's drafts on every API Portal. A live listing keeps offering it until the API is published to that portal again. See [Detach plans](attach-plans-to-an-api.md#detach-plans).

## Plans created before conditions

Plans saved before conditions were introduced had a single request limit. They keep working without any data migration: each one is read as a request-count condition with the same limit, window, and blocking behavior. Once a plan has conditions, it is managed with conditions; it doesn't go back to a single request limit. For what changes when such a plan is edited, and the database steps for an upgrade, see [Upgrade plans created before conditions](upgrade-existing-plans.md).
