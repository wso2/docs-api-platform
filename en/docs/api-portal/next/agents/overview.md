---
title: "Agents in the API Portal & AI Hub"
description: "What an agent is in the API Portal & AI Hub, the ways an agent can be used, how agents reach the catalog, and how they differ from APIs and MCP servers."
canonical_url: https://wso2.com/api-platform/docs/api-portal/next/agents/overview/
md_url: https://wso2.com/api-platform/docs/api-portal/next/agents/overview.md
tags:
  - cloud
  - api-portal
  - agents
author: Choreo API Management Documentation Team
last_updated: 2026-12-17
content_type: "concept"
---

# Agents

An agent is an AI agent that developers and AI tools can find in the portal and then use. The API Portal & AI Hub lists agents next to APIs and MCP servers, in the same catalog, with the same views, labels, and documents.

Each agent says **how it is used**. An agent can be used in one or more of these ways:

| Way of use | Means | Comes with |
|---|---|---|
| **A2A** | Call it over the Agent2Agent (A2A) protocol | An Agent Card (JSON) |
| **REST** | Call it over HTTP | An OpenAPI document |
| **Events** | Send it events and read its events on a message broker | An AsyncAPI 2 or 3 document |
| **Run it yourself** | Run it in your own environment, for example as a container | A Markdown file with the publisher's instructions |

An agent can offer more than one way. For example, a hosted A2A endpoint **and** a container image to run yourself. Each way comes with its definition file, and the portal stores each file exactly as uploaded.

!!! note
    Agents are off by default. A portal serves agents only when its operator adds `agents` to `enabled_types`. Until then the **Agents** sidebar entry, the catalog, and every agent route are absent, and the `/agents` REST API answers `404`. See [Artifact types](../setting-up/artifact-types.md).

## How agents differ from APIs and MCP servers

An agent is stored as another artifact in the same catalog, so most of what you know about APIs and MCP servers carries over. The differences that matter:

| | API | MCP server | Agent |
|---|---|---|---|
| Contract | OpenAPI, AsyncAPI, GraphQL SDL, or WSDL | Tools, resources, and prompts | An Agent Card, OpenAPI, AsyncAPI, or run-it-yourself instructions, one per way of use |
| Catalog page | **APIs** | **MCP Servers** | **Agents** |
| Detail page | Endpoints, resources, scopes | MCP Server URL, tools, resources, prompts | One tab per way of use, skills, authentication |
| Consumed by | Application code | An MCP client | An A2A client, HTTP code, an event client, or your own runtime |
| Agent visibility | Set per API | Always agent-visible | Set per agent (**VISIBLE** or **HIDDEN**) |

## Skills

A skill is something the agent can do, such as "Draft a reply". Developers see the skills on the agent's page, and the catalog search matches them.

- An agent with an A2A interface takes its skills, name, version, and description from its Agent Card.
- Any other agent can list its skills itself. They are optional.

## How agents reach the hub

Agents enter the catalog in one of three ways. All three store the same artifact.

- **Added by an admin in Settings.** An admin adds the agent under **Settings** → **Agents**, with a four-step form. See [Manage agents](../admin-settings/manage-agents.md).
- **Published through the REST API.** A tool or a pipeline sends the agent with its definition files to `POST /agents`. See the [Agents REST API](../rest-api/agents.md).
- **Published by a control plane.** A control plane, such as the AI Control Plane, publishes the agents it manages into a portal organization. It authenticates with an [Access Key](../admin-settings/access-keys.md) that an admin of that organization created.

## Where to go next

- [Browse agents](browse-agents.md): find an agent and read how to use it
- [Connect to an agent](connect-to-an-agent.md): see what the agent asks for, and call it

## Related

- [Manage agents](../admin-settings/manage-agents.md): the admin side of adding and publishing agents
- [Agents REST API](../rest-api/agents.md): publish agents from a tool or a pipeline
- [AI agent discovery](../ai-agent-discovery.md): how AI clients find agents
- [Artifact types](../setting-up/artifact-types.md): whether this deployment serves agents
