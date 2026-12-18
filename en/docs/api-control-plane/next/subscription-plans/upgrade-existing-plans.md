---
title: "Upgrade plans created before this version (conditions)"
description: "What to do when you upgrade to a release with subscription plan conditions, and what happens to your existing plans."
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

# Upgrade plans created before this version (conditions)

This release lets a plan limit more than requests. A plan can now have [conditions](overview.md#conditions) for requests, MCP tool calls, LLM tokens, and your own custom rules, each with several time windows.

Your existing plans keep working after the upgrade. Their limits stay the same, their subscribers aren't affected, and you don't need to recreate anything.

## Before you upgrade

- **Upgrade the Platform API before the API Portal.** If the API Portal is upgraded first, a plan given several request windows in the portal can lose all but its first window.
- **Check your databases.** If you use PostgreSQL or SQL Server, you run a script for each component, as described below. With SQLite, there's nothing to do.

## Step 1: Upgrade the databases

Skip this step if you use SQLite. Each component upgrades its own SQLite database when it starts.

For PostgreSQL or SQL Server, run each component's upgrade script before you start its new release. The scripts are in the [api-platform repository](https://github.com/wso2/api-platform), in a version for each database (`postgres.sql` and `sqlserver.sql`):

| Component | Script folder |
|---|---|
| Platform API | `platform-api/migrations/storage/next/`, at the tag of the release you upgrade to |
| API Portal | `portals/api-portal/migrations/storage/next/`, at the tag of the release you upgrade to |
| Gateway | `gateway/migrations/storage/`, in the folder named for the release you upgrade to. If you skip releases, run each release's script in order. |

The scripts are safe: you can run them again, they remove nothing, and the current release keeps working after they run.

!!! warning "If you start the new release without running the script"
    Your plans keep working, and nothing is lost. But until you run the script, you can't save the new kinds of conditions, add a plan description, or deprecate a plan. Run the script, and then save the plan again.

## Step 2: Upgrade the components

Upgrade the Platform API, then the API Portal, then the gateways. You can upgrade them one at a time: each one keeps working with the earlier release of the others. New kinds of conditions, such as tool-call and token limits, take effect only on gateways that have been upgraded.

## Your plans after the upgrade

Each existing plan shows its limits as conditions:

| Before the upgrade | After the upgrade |
|---|---|
| A request limit, for example 1,000 per hour | A **Request count** condition of 1,000 per 1 hour, with the same blocking setting |
| No limit | No conditions: the plan is unlimited |
| API Portal: several request limits | One **Request count** condition, with each limit as a time window |
| API Portal: a total token limit | A **Token count** condition that counts total tokens |
| API Portal: event or bandwidth limits | Not shown. Gateways didn't enforce them before either. |

You can edit these plans as before. Once a plan has conditions, you manage it with conditions from then on.

## Enforce every time window

Your APIs keep enforcing plans as they did before. To enforce every time window of a plan, and the new tool-call and token limits, move each API to the newer subscription policies. See [Move an API to subscription-validation v2](attach-plans-to-an-api.md#move-an-api-to-subscription-validation-v2).

## Roll back

If you go back to the earlier release:

- Plans you haven't changed since the upgrade keep their limits.
- Plans you created or changed after the upgrade lose their limits, so their subscribers aren't limited.
- Tool-call, token, and custom conditions stop being enforced.

Before you roll back, note the plans you created or changed after the upgrade, so you can set their limits again in the earlier release.
