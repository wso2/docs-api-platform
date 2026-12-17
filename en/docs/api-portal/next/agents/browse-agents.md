---
title: "Browse agents in the API Portal & AI Hub"
description: "Browse and search the agent catalog, read how to use an agent, and open its definition files and documents."
canonical_url: https://wso2.com/api-platform/docs/api-portal/next/agents/browse-agents/
md_url: https://wso2.com/api-platform/docs/api-portal/next/agents/browse-agents.md
tags:
  - cloud
  - api-portal
  - agents
author: Choreo API Management Documentation Team
last_updated: 2026-12-17
content_type: "how-to"
---

# Browse agents

Agents have their own catalog, laid out the same way as the API and MCP server listings.

## Browse the catalog

Click **Agents** in the sidebar. The entry appears only when the portal serves agents. The page lists the agents in the current [view](../admin-settings/manage-views.md), newest first. An agent appears only if one of its labels is mapped to that view.

Each agent gets a card showing:

- Its icon (or initials), name, and version
- An **AI Ready** badge, when the view's AI features are on and the agent is visible to AI clients
- A **Deprecated** badge, when the agent has been deprecated
- The description
- A badge for each way it can be used: **A2A**, **REST**, **Events**, **Run it yourself**

Click a card to open the agent.

## Search and filter

Type a term into the search bar (**Search agents and skills**) and press <kbd>Enter</kbd>. A term matches an agent's name, description, tags, skills, and protocol label. When the match is a skill, the card says which one, for example *Matches skill "Draft a reply"*.

To narrow the list by way of use, open the filter next to the search bar, tick one or more of **A2A**, **REST**, **Events**, and **Run it yourself**, and click **Apply**. Ticking several shows agents that offer any of them. **Clear** removes the filter.

## Read an agent

An agent's page opens with a header carrying the name, version, badges, description, and tags, and these buttons:

- **Documentation**: opens the agent's documentation page.
- **Try with AI**: gives you a prompt that points an AI assistant at the agent's Markdown description. Shown when the view's AI features are on and the agent is visible to AI clients.
- **Install**: jumps to the run-it-yourself instructions. Shown for agents you run yourself.

Below the header, the page has these sections:

| Section | Contents |
|---|---|
| **How to use this agent** | One tab per way of use. See [the tabs](#how-to-use-this-agent) below |
| **Skills** | What the agent can do, each with its description, tags, and example prompts |
| **Authentication** | What the agent's own definition files say about signing in, and an example request. Called **Example request** when the files declare no authentication |
| **About** | The agent's models and its agent ID in its identity provider, when the publisher gave them |

A publisher can upload a landing page for the agent. It then replaces the How to use, Skills, and Authentication sections.

### How to use this agent

| Tab | Shows |
|---|---|
| **A2A** | The production and sandbox URLs, the Agent Card URL, and the transports and capabilities from the Agent Card |
| **REST** | The production and sandbox URLs, the protocol label, and the operations in the OpenAPI document |
| **Events** | The broker and the channels from the AsyncAPI document, each marked **SEND** (you publish to it) or **RECEIVE** (you subscribe to it) |
| **Run it yourself** | The publisher's instructions for running the agent in your own environment |

Each address has a copy button. The page shows only what the definition files declare: the portal reads them but never rewrites them.

## Read the documentation

Click **Documentation** to open the documentation page. The left pane lists the agent's definition files under **Specification**, each with a **Download** button, followed by the documents the publisher attached.

As on an API's documentation page, the Agent Card shows the agent's public address in its interfaces, and the OpenAPI document shows it in its top-level `servers`. An AsyncAPI document keeps its broker addresses.

## What AI clients see

When the view's AI features are on, every published agent that is visible to AI clients is also offered to AI tools, as APIs and MCP servers are: in `llms.txt`, as a Markdown document, and in the organization's ARD manifest. See [AI agent discovery](../ai-agent-discovery.md#agents).

## Related

- [Connect to an agent](connect-to-an-agent.md): see what the agent asks for, and call it
- [Agents](overview.md): what an agent is and how it reaches the catalog
- [AI agent discovery](../ai-agent-discovery.md): the full set of AI-facing endpoints
