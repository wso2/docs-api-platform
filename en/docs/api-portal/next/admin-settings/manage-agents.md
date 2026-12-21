---
title: "Manage agents in the API Portal & AI Hub"
description: "Add, edit, publish, deprecate, and delete the AI agents exposed in the API Portal & AI Hub, from Settings → Agents."
canonical_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/manage-agents/
md_url: https://wso2.com/api-platform/docs/api-portal/next/admin-settings/manage-agents.md
tags:
  - cloud
  - api-portal
  - agents
author: Choreo API Management Documentation Team
last_updated: 2026-12-17
content_type: "how-to"
---

# Manage agents

The **Agents** tab in the API Portal's Settings page manages the AI agents the portal exposes. From it you can add, edit, publish, deprecate, and delete an agent.

The tab appears only when the portal serves agents: the operator adds `agents` to `enabled_types` in `config.toml`. See [Artifact types](../setting-up/artifact-types.md).

## Adding an agent

1. Navigate to **Settings** and select the **Agents** tab under **CONTENT**.
2. Click **Add Agent**. This opens a four-step form: **Interfaces**, **Details**, **Skills and identity**, and **Assets**.
3. Complete each step as described below, then save.

The portal checks the whole form when you save. Every problem it finds is listed in the form, naming the field.

### Interfaces

Pick how developers use the agent. Choose one or more; an agent has at most one interface of each kind, each with its definition file.

| Interface | Means | Fields |
|---|---|---|
| **A2A** | Called over the A2A protocol | Production URL (required), Sandbox URL, Agent Card URL, and the **Agent Card** (`.json`, required) |
| **REST** | Called over HTTP | Production URL (required), Sandbox URL, Protocol (a free-text label), and the **OpenAPI document** (`.yaml`, `.yml`, or `.json`, required) |
| **Events** | Reached through a message broker | The **AsyncAPI document** (2 or 3, required) |
| **Run it yourself** | Developers install and run it themselves | The **Setup guide** (`.md`, required), shown on the agent page as written |

A few things to know:

- **The Agent Card fills the details of a new agent.** Its name, version, and description fill the next step; change them there to use your own. Once the agent is saved, a new card doesn't change them. The card's skills, transports, and authentication are shown on the agent page.
- **The Agent Card URL is optional.** Leave it empty and developers see `<production URL>/.well-known/agent-card.json`, the standard A2A location. The portal stores the URL you give but never fetches it.
- **The portal stores definition files exactly as uploaded.** Put your gateway's URLs in the Agent Card or OpenAPI document before uploading it.
- **When you edit an agent,** each interface shows that its file is on file. Attach a new file only to replace it.

### Details

| Section | Contents |
|---|---|
| **General** | Thumbnail (PNG or JPG), name, version, description, handle, and agent visibility |
| **Labels and tags** | Labels decide which [views](manage-views.md) list the agent. Tags help people find it in search |
| **Ownership** | The business and technical owners, and their email addresses |

The sections after **General** are optional and start folded.

- The **handle** is the agent's URL slug. It is made from the name and version, as for APIs. You can edit it before the agent is created, but not after.
- **Agent visibility** is **Visible** or **Hidden**. Hidden agents stay on the portal's pages but out of everything AI tools read. See [AI agent discovery](../ai-agent-discovery.md#agents).
- Labels are created in the **Labels** tab first. See [Manage labels](manage-labels.md).

### Skills and identity

Everything in this step is optional.

- **Skills**: what the agent can do, each with a name, description, tags, and example prompts. Developers see them on the agent page, and AI tools read them. With an A2A interface, the skills come from the Agent Card and are shown read-only here; to change them, attach a new card in the **Interfaces** step.
- **Model and identity**: the models the agent runs on (a provider, a model name, or both) and its agent ID in its identity provider. Both are shown in the **About** box of the agent page.

### Assets

Add documents for developers: guides or references as Markdown files (`.md`). You can upload several.

Or import a content package instead: one ZIP of up to 10 MB, with a `web/api-content.md` landing page (Markdown only) and a `docs/` folder of documents. The landing page replaces the generated overview on the agent page, as for APIs. Saving a ZIP removes the current documents, landing page, and thumbnail and uses the ZIP's content instead. The agent's definition files are kept.

Files in this step are uploaded when you save.

## Editing, publishing, and deleting

Each agent in the list shows its name, handle, ways of use, version, and status (**Published** or **Deprecated**). The row's **⋮** menu has these actions:

- **Edit** reopens the form with the agent's current details. Fields the form doesn't show, such as the provider or annotations set through the REST API, are kept.
- **Deprecate** keeps the agent listed, marked as deprecated. You can publish it again at any time with **Publish**.
- **Delete** removes the agent from the portal with its definition files and documents. This can't be undone.

To delete several agents, select them with the checkboxes and click **Delete selected** in the bulk action bar.

## Publishing from a file or a control plane

As for APIs and MCP servers, Settings has no import from a file. To publish an agent from its files, send the `agent.yaml` document with its definition files, or one ZIP, to the REST API. See the [Agents REST API](../rest-api/agents.md).

A control plane, such as the AI Control Plane, can publish its agents into the portal for you. Give it an [Access Key](access-keys.md).

## What developers see

Once published, an agent appears in the **Agents** catalog of every view its labels map to. Its page shows how to use it and its skills. See [Browse agents](../agents/browse-agents.md).

## Related

- [Agents](../agents/overview.md): what an agent is and how it reaches the catalog
- [Agents REST API](../rest-api/agents.md): publish agents from a tool or a pipeline
- [Artifact types](../setting-up/artifact-types.md): turn agents on
