---
title: "Access Keys"
description: "Create, rotate, and revoke the Access Keys that let a control plane publish APIs, MCP servers, and agents into an API Portal & AI Hub organization."
canonical_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/access-keys/
md_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/access-keys.md
tags:
  - cloud
  - api-portal
  - authentication
  - platform-api
author: Choreo API Management Documentation Team
last_updated: 2026-12-17
content_type: "how-to"
---

# Access Keys

An Access Key lets a control plane publish into one organization of the portal. The Platform API publishes APIs and MCP servers this way, and the AI Control Plane publishes its MCP servers and agents. An admin of the organization creates the key in **Settings** → **Access Keys** and pastes it into the control plane.

The control plane sends the key in the `Authorization` header of every call:

```
Authorization: SharedKey <key>
```

The portal accepts two kinds of shared key:

| Key | Made by | Lands in | Use it for |
|---|---|---|---|
| **Access Key** | An organization's admin, in **Settings** → **Access Keys** | That organization | Any portal. It is the only way to publish into an organization other than `organization.handle` on a [multi-organization](../setting-up/authentication/multi-organization.md) portal |
| **Instance key** | The operator, as a hash in `config.toml` (`[api_portal.internal_auth] hash`) | `organization.handle` | A single-organization portal set up before Access Keys existed |

An Access Key decides the organization by itself. The portal looks the key up and acts in the organization it belongs to. No header or body field can move the call to another organization, so a key holder can only ever publish into the organization whose admin created the key.

The key belongs to a portal organization, not to a control plane. Any control plane that holds the key publishes into that organization.

## Give a control plane a key

1. Sign in to the portal as an admin of the organization the control plane should publish into.
2. Navigate to **Settings** and select the **Access Keys** tab.
3. Click **Create key**.
4. Name the key after the control plane that will use it, for example `AI Control Plane (production)`, and click **Create key**.
5. Copy the key. It is shown only once: the portal keeps only its SHA3-256 hash and can't show it again. If the key is lost, [rotate it](#rotate-a-key) and enter the new key in the control plane.
6. In the control plane, add the portal with its URL and paste the key as its **Access key**.

!!! tip
    Give each control plane its own key. You can then see which one called last (**Last used**) and cut one off without touching the others.

## Rotate a key

Keys don't expire. Each named key in the list is a *key group* that holds one key, or more while you rotate it. To replace a key without downtime:

1. Click the key in the list to open it, then click **Rotate**. A new key is created and shown once, above the list of the group's keys. The old key keeps working.
2. In the control plane, edit the portal and enter the new key.
3. When the new key shows a **Last used** time, and the old one stops changing, click **Remove** on the old key.

A group holds at most three keys by default, and its last key can't be removed: delete the whole group instead. To change the limit, set it in `config.toml` (a whole number, at least 2) and restart the portal:

```toml
[api_portal.access_keys]
max_keys_per_group = 3
```

With the shipped `config.toml`, you can set `APIP_AP_ACCESS_KEYS_MAX_KEYS_PER_GROUP=3` instead. Lowering the limit removes no keys: a group over the new limit keeps its keys, and can be rotated again once it is below it.

## Revoke a key

To cut a control plane off, delete its key group. Calls with any of its keys are refused with `401` from then on. What the control plane already published stays in the portal.

An organization can have up to 10 Access Keys (key groups).

## What an Access Key can do

An Access Key has the same rights as the instance key: both authenticate as the `platform-api-system` role in `role-to-scope-mapping.yaml`. That role publishes APIs, MCP servers, and agents, with their content, subscription plans, meters, and webhook subscribers.

A key can't create, list, or delete Access Keys, even with authorization turned off. While authorization is on, it can't do anything else an admin does either.

!!! warning
    - **The rights cover the whole organization.** A key can change or remove listings and webhook subscribers that another control plane, or an admin, created in the same organization. Give a key only to a control plane you trust with the organization's listings, and use a separate portal organization to keep two control planes apart.
    - **With `auth.authorization.enabled = false`, scopes aren't checked,** so a key can reach the other admin operations of its organization.

A plan or meter change made with any shared key (the instance key or an Access Key) raises no `subscription_plan.*` or `meter.*` [webhook event](../references/webhook-event-catalog.md). Other control planes in the organization don't hear about it.

With `[api_portal.multi_organization]` off, only keys of this portal's own organization (`organization.handle`) are accepted. Keys created in other organizations while it was on are refused with `401` until it is turned back on.

## Turn Access Keys off

Access Keys are on by default. To turn them off, set this in `config.toml` (or `APIP_AP_ACCESS_KEYS_ENABLED=false` with the shipped `config.toml`) and restart the portal:

```toml
[api_portal.access_keys]
enabled = false
```

Then:

- Only the instance key is accepted. An Access Key is refused with `401`.
- **Settings** has no **Access Keys** tab, and the `/access-keys` REST API answers `404`.
- Keys already created are kept, and work again once the setting is `true`. Deleting an organization still deletes its keys.

### Hide the tab only

To keep the keys working but leave their tab out of **Settings**, set this (or `APIP_AP_SETTINGS_HIDDEN_SECTIONS=access-keys`) and restart the portal:

```toml
[api_portal.settings]
hidden_sections = ["access-keys"]
```

Add `"webhooks"` to the list (comma-separated in the environment variable) to hide **Webhooks** too. This changes only the page: keys are still accepted, webhooks are still delivered, and both can still be managed through the REST API.

## Upgrade an existing database

The keys live in two tables, `access_key_groups` and `access_keys`.

- **SQLite:** the portal creates them at startup.
- **PostgreSQL and SQL Server:** run the schema file (`database/schema.postgres.sql` or `database/schema.sqlserver.sql`) before you start the upgraded portal. Every statement in it is guarded, so running it again on an existing database adds only what is missing.

Without the tables, the instance key still works, but Access Keys can't be created or used: those calls fail with an error. If you don't want the feature, turn it off as above.

The portal stores, for each key, its SHA3-256 hash, its last four characters (shown as a hint), its group, who created it and when, and when it was last used (updated at most every five minutes). It never stores the key itself.

## Manage keys through the REST API

Admins with the `dp:access_key:manage` scope (granted to the `dp_admin` and `ap_admin` roles) can manage keys through the [Access Keys REST API](../rest-api/access-keys.md):

| Method and path | Does |
|---|---|
| `POST /access-keys` with `{"displayName": "..."}` | Creates a group with its first key. The response holds the key as `key`, and its ID as `keyId`. This is the only time the key is returned. `409` if the organization already has 10 |
| `GET /access-keys` | Lists the organization's groups, each with its keys: the last four characters (`keyHint`), when it was created, and when it was last used. Never the key |
| `GET /access-keys/{accessKeyId}` | One group with its keys |
| `POST /access-keys/{accessKeyId}/rotate` | Adds a new key to the group, returned once as `key`. `409` (`ACCESS_KEY_ROTATION_LIMIT`) if the group already holds `max_keys_per_group` keys |
| `DELETE /access-keys/{accessKeyId}/keys/{keyId}` | Removes (revokes) one key. `409` for the group's last key |
| `DELETE /access-keys/{accessKeyId}` | Deletes the group and revokes all its keys |

With `auth.authorization.mode = "scope"`, these scopes come from the identity provider's token. On Asgardeo, `production/scripts/register_asgardeo_scopes.sh` registers them when it creates the API resource, but a resource registered by an earlier release doesn't have them. Add `dp:access_key:read`, `dp:access_key:create`, `dp:access_key:delete`, and `dp:access_key:manage` to it in Asgardeo (**API Resources** → **Scopes**) and assign them to the role. The default `role` mode needs nothing: the scopes come from `role-to-scope-mapping.yaml`.

## Related

- [Control plane connection](../deployment/control-plane-connection.md): how the portal and a control plane work together
- [Serve multiple organizations](../setting-up/authentication/multi-organization.md): one portal, many organizations
- [Access Keys REST API](../rest-api/access-keys.md): every operation and field
