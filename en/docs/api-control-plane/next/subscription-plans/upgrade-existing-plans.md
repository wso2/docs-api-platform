---
title: "Upgrade plans created before conditions"
description: "Upgrade to subscription plan conditions: database migration scripts, how plans with a single request limit are read and updated, and mixed versions."
canonical_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/upgrade-existing-plans/
md_url: https://wso2.com/api-platform/docs/api-control-plane/next/subscription-plans/upgrade-existing-plans.md
tags:
  - api-control-plane
  - subscription-plans
  - upgrade
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-18
content_type: "how-to"
---

# Upgrade plans created before conditions

Earlier releases gave a control-plane plan a single request limit, such as 1,000 requests per hour. An API Portal plan had one or more request limits and a total token limit. This release stores a plan's limits as [conditions](overview.md#conditions). Plans created before the upgrade keep working with no data migration: their request and token limits are kept, and nothing has to be recreated. API Portal event and bandwidth limits, which earlier releases didn't enforce on gateways either, stay stored without effect.

While the components run different releases, an earlier Platform API can set a plan with several request windows back to its first window. See [Mixed versions during the upgrade](#mixed-versions-during-the-upgrade). To avoid that, upgrade the Platform API before the API Portal. Otherwise, don't publish APIs that offer such a plan to the portal until the Platform API is upgraded.

## Upgrade the databases

The control plane (Platform API), the API Portal, and the gateway each store plans in their own database. For PostgreSQL and SQL Server, upgrade each database before you start the component's upgraded release. SQLite needs no separate step: the component upgrades it when it starts.

The migration scripts are in the [api-platform repository](https://github.com/wso2/api-platform). Each component has a `postgres.sql` and a `sqlserver.sql` script:

| Component | SQLite | PostgreSQL and SQL Server |
|---|---|---|
| Platform API | Upgraded when the upgraded release starts. | Run the script for your database from `platform-api/migrations/storage/next/`, at the tag of the release you upgrade to. It adds a table for plan conditions, and the columns for a plan's description, origin, and deprecation. |
| API Portal | Upgraded when the upgraded release starts. | Run the script for your database from `portals/api-portal/migrations/storage/next/`, at the tag of the release you upgrade to. It adds a table for plan conditions and a column for deprecation. |
| Gateway | Upgraded when the upgraded release starts. | Run the script for your database from `gateway/migrations/storage/`, in the directory named for the release you upgrade to. Among its other steps, it adds a column for a plan's conditions. |

The gateway keeps one script directory per release. `gateway/migrations/migration.yaml` lists the releases in order. If you upgrade a gateway across several releases, run each later release's script in that order.

- Run the migration script, not the component's schema file. A schema file creates a new database only; it doesn't add columns to tables that already exist.
- The scripts are safe to run again: a second run changes nothing.
- They only add tables, columns, and indexes. Nothing is removed, and the earlier release keeps working against the upgraded database. So you can upgrade the database first and the component after it.
- In the Platform API and API Portal databases, keep the table that holds the plan limits of earlier releases (`subscription_plan_limits`). Plans that haven't been saved since the upgrade are still read from it, and new installations create it too.

!!! warning "If you start the upgraded release before running the migration script"
    Plans keep working, and nothing is lost. Until the script has run, each component saves only what its earlier storage can hold:

    - The Platform API saves request limits. It refuses other conditions, a plan description, and deprecating a plan, with `409` and the code `SUBSCRIPTION_PLAN_CONDITIONS_UNSUPPORTED`.
    - The API Portal saves request limits and total token limits that stop requests at the limit. It refuses other conditions, and deprecating a plan, with `503`. Other conditions include tool-call and custom conditions, prompt or completion token counts, and limits that let requests through.

    Run the migration script, and then save the plan again.

## How plans from earlier releases are read

Each component reads a plan saved by an earlier release as conditions. Reading a plan writes nothing to the database.

| Stored by the earlier release | Read as |
|---|---|
| A request limit, for example 1,000 per hour, that stops requests at the limit | A **Request count** condition: 1,000 per 1 hour, **Block requests when quota is reached** on |
| Platform API or gateway: a request limit that lets requests through past the limit | The same condition, with **Block requests when quota is reached** off |
| No limit | No conditions: the plan is unlimited |
| API Portal: several request limits | One **Request count** condition with each limit as a window, shortest first |
| API Portal: a total token limit (`TOTAL_TOKEN_COUNT`) | A **Token count** condition that counts total tokens |
| API Portal: event or bandwidth limits (`EVENT_COUNT`, `BANDWIDTH`) | No condition. They are not shown, and they are kept in the database as they are. |
| Gateway: a plan synced with a throttle limit | A **Request count** condition with that limit |

## What happens when a plan is updated

In the Platform API, the first save after the upgrade of a plan created before it moves the plan to condition storage. In the API Portal, a plan moves only when a save sends its conditions or limits. A save that changes only other fields leaves it where it is. Either way, the plan's limits stay the same unless you change them.

| You change | Result |
|---|---|
| Only the name, description, status, or expiry | **Platform API**: the plan keeps its limit, and is stored as conditions from now on. **API Portal**: the plan stays exactly as it was stored. |
| The limits, from a client that sends only `limits` | The request count condition is replaced with the new limits. The plan's other conditions are kept. |
| The conditions | The plan's conditions are replaced with the ones you send. |
| `limits` sent as an empty list | The request count condition is removed. The plan's other conditions are kept. |

In the API Portal, saving a plan's conditions or limits moves its request and total token limits to conditions. Its event and bandwidth limits stay in the database.

A plan that an API Portal offers, or that has subscribers, still can't change its name or conditions. See [Plans that are in use](overview.md#plans-that-are-in-use).

## Mixed versions during the upgrade

You can upgrade the components one at a time. Each one keeps working with the earlier release of the others.

| Combination | What happens |
|---|---|
| Upgraded Platform API, earlier gateway | The gateway still gets the plan's single throttle limit, taken from the request count condition, and `subscription-validation` v1 enforces it. Tool-call, token, and custom conditions need a gateway that supports conditions. |
| Upgraded gateway, earlier Platform API | The gateway reads the throttle limit it is sent as a request count condition. |
| Upgraded API Portal, earlier Platform API | The Platform API reads the plan's request limits, as before. It keeps one request limit per plan, so a plan given several request windows in the API Portal is set back to its first window the next time that Platform API publishes to the portal. |
| Upgraded Platform API, earlier API Portal | The API Portal gets the plan's request limits, as before. |
| Gateway operator | A gateway that doesn't support conditions doesn't store them. The operator then doesn't mark the `SubscriptionPlan` as **Programmed**. See [Define a plan with conditions](../../../api-gateway/next/deployment/deployment-modes/kubernetes/gateway-operator-management-crds.md#define-a-plan-with-conditions). |

## Plans with more than one window

`subscription-validation` v1 enforces a single limit per plan: the condition's first window of one unit, such as per 1 minute. When there is none, v1 takes the first window and counts it per one unit. So it enforces 1,000 per 2 hours as 1,000 per hour.

To enforce every window of a condition, use `subscription-validation` v2 with `subscription-request-ratelimit`. Token count and tool-call count conditions need v2 too, even with a single window. v1 doesn't pass the plan's conditions to the policies after it. With v2, add `subscription-token-ratelimit` v1 to each LLM API whose plans limit tokens. Add `subscription-tool-ratelimit` v1 to each MCP proxy whose plans limit tool calls. Keep `subscription-request-ratelimit` wherever a plan limits requests. See [Migrate from subscription-validation v1](../../../api-gateway/next/policies/subscription-plan-policies.md#migrate-from-subscription-validation-v1).

## Plans keep conditions once they have them

A plan created before conditions keeps working with its single request limit until you change it. Once a plan has conditions, manage it with conditions from then on. Going back to the single request limit fields isn't supported. For example, the gateway operator refuses a `SubscriptionPlan` change that goes back to `throttleLimitCount` and `throttleLimitUnit`.

## Roll back

An earlier release reads plan limits only from its own storage, so after a rollback:

- Plans that weren't saved after the upgrade keep their limits.
- Plans created after the upgrade have no request or token limits in the earlier release. Neither do plans whose limits were saved after the upgrade. Their subscribers aren't limited. In the Platform API, this includes plans saved after the upgrade for any change, such as a new description.
- API Portal event and bandwidth limits stay in the database, so the earlier release still has them. Gateways don't enforce them in either release.
- Tool-call, token, and custom conditions aren't enforced, because the earlier release doesn't have them.

Before you roll back, list the plans that were created or saved after the upgrade. Then you can set their limits again in the earlier release.
