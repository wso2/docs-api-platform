---
title: "Connect to an agent"
description: "See what an agent asks for, and call it over A2A or REST, connect to its events, or run it yourself."
canonical_url: https://wso2.com/api-platform/docs/api-portal/next/agents/connect-to-an-agent/
md_url: https://wso2.com/api-platform/docs/api-portal/next/agents/connect-to-an-agent.md
tags:
  - cloud
  - api-portal
  - agents
author: Choreo API Management Documentation Team
last_updated: 2026-12-17
content_type: "how-to"
---

# Connect to an agent

To use an agent you need three things: its address, the credentials it asks for, if any, and a client that speaks its protocol. The agent's page shows the first two and gives an example request for the third.

## Check what the agent asks for

The **Authentication** section on the agent's page shows what the agent's own definition files declare: the Agent Card for A2A, the OpenAPI document for REST. For example, an OAuth2 token from a given issuer, or an API key in a named header. When the files declare nothing, the section is called **Example request** and shows only the call.

The portal shows these requirements as the publisher declared them. It doesn't issue the agent's credentials: get them from the issuer the agent names.

## Call the agent

Use the tab for the way you want to use the agent.

### A2A

The **A2A** tab lists the production and sandbox URLs, the transports the Agent Card declares, and the **Agent Card** URL. An A2A client reads the Agent Card from that URL and then calls the agent at the address for its transport.

The example request sends a "Hello" message over the card's JSON-RPC or HTTP+JSON transport, in the form of the card's A2A protocol version (`message/send` for 0.3, `SendMessage` for 1.0). It carries the authentication header the card declares. For an A2A 0.3 agent over JSON-RPC that takes a bearer token:

```bash
curl -X POST 'https://gw.example.com/invoice-triage' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your-token>" \
  -d '{"jsonrpc":"2.0","id":1,"method":"message/send","params":{"message":{"role":"user","messageId":"msg-1","parts":[{"kind":"text","text":"Hello"}]}}}'
```

When the Agent Card prefers gRPC, the example uses its next transport. For gRPC, use a client generated from the A2A protocol definitions, at the gRPC address listed under **Transports**.

!!! note
    The **Agent Card** URL is the one the publisher gave. When they gave none, the portal shows `<production URL>/.well-known/agent-card.json`, the standard A2A location.

### REST

The **REST** tab lists the production and sandbox URLs and the operations in the agent's OpenAPI document. The example request calls the first operation. Open **Documentation** to read the whole OpenAPI document or download it.

### Events

An event-driven agent isn't called directly. You publish messages to its channels and read the messages it sends, on its broker. The **Events** tab lists the broker address and each channel, marked **SEND** (you publish to it) or **RECEIVE** (you subscribe to it). The message formats are in the AsyncAPI document, under **Documentation**.

### Run it yourself

The **Run it yourself** tab shows the publisher's instructions, typically the requirements, how to install, configure, and run the agent, and its environment variables. The agent then runs in your own environment, with your own credentials.

## Check the connection

Before you wire the agent into your own code or agent, send the example request from the agent's page with your credentials. A successful response confirms the address and the credentials. If the call is refused, check that:

- the credentials match what the **Authentication** section asks for
- you call the production or sandbox URL the page shows, not the Agent Card URL

## Related

- [Browse agents](browse-agents.md): find an agent and read how to use it
- [Agents](overview.md): what an agent is and the ways it can be used
