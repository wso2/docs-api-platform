---
title: "Gateway artifacts"
description: "The three resources you deploy on the AI Gateway: what an LLM provider holds, what an LLM proxy adds on top of it, and how an MCP proxy differs."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/gateway-artifacts/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/gateway-artifacts.md
tags:
  - ai-gateway
  - llm-provider
  - llm-proxy
  - mcp-proxy
  - artifacts
author: WSO2 API Platform Documentation Team
last_updated: 2026-08-26
content_type: "concept"
---

# Gateway artifacts

You deploy four kinds of resource on the AI Gateway, and a request passes through one or two of them on its way upstream.

An `LlmProvider` holds the connection to one AI backend service. An `LlmProxy` exposes that connection at a URL of your own and names the provider it consumes in `provider.id`; the gateway rejects a proxy whose `provider.id` doesn't match a deployed provider. An `Mcp` proxy routes Model Context Protocol traffic to an MCP server directly, so it names no provider at all. An `Agent` routes Agent2Agent (A2A) traffic to an agent, and also serves that agent's Agent Card.

## How LLM providers and LLM proxies differ

The split matters because the two LLM artifacts hold different things, and are usually deployed by different people:

| | `LlmProvider` | `LlmProxy` |
|---|---|---|
| Count | One per upstream service | Many on top of one provider |
| Holds | The provider template, the upstream URL, the credentials, and `accessControl` | A URL context, a `provider.id`, and its own policies |
| Deployed by | Platform administrators, who hold the upstream credentials | AI developers, who build one endpoint per application |

Deploy a provider once for each backend service you connect. Deploy a proxy for each application that needs its own URL, its own policies, or both. Several proxies consuming one provider is the ordinary case rather than the exception.

## Policy inheritance from provider to proxy

A request through an `LlmProxy` runs the proxy's policy chain first, then the provider's. Some settings are therefore available on both artifacts, and some belong to only one:

| Setting | Where you can set it |
|---|---|
| Upstream credentials | Provider only |
| `accessControl`, which decides the endpoints the provider exposes | Provider only |
| Guardrails | Either, and both chains run |
| Token limits and cost limits | Either, and both chains run |
| Client authentication | Either, and both chains run |

A limit set on the provider applies to every proxy that consumes it, so it caps the total. A limit set on one proxy caps only that proxy's traffic. Set both when one application must be held to a share of a budget the provider caps overall.

For the phase-by-phase order, and how the two chains reverse on the response path, see [Guardrail execution order](../guardrails/execution-order.md).

## Error responses

When a request to an LLM provider or LLM proxy fails at the gateway, for example because a policy rejects it or the gateway can't reach the upstream service, the client receives the error in the OpenAI error format. OpenAI SDKs read errors only in this format:

```json
{"error":{"message":"Invalid API key","type":"authentication_error","param":null,"code":"900901"}}
```

The gateway keeps the status code and sets `type` from it: `authentication_error` for `401`, `permission_error` for `403`, `rate_limit_error` for `429`, `invalid_request_error` for `400`, `404`, `405`, `409`, `413`, `415`, and `422`, and `server_error` for any other status. `code` is the fault code of the failure, or `null`, and `param` is always `null`. When a guardrail blocks a request or response, an `error.guardrail` block names the guardrail (`interveningGuardrail`) and says whether it blocked the request or the response (`direction`).

Some errors keep their own body:

- An error the upstream service returns passes through unchanged.
- A body written by one of the API's [fault policies](https://wso2.com/api-platform/docs/api-gateway/next/policies/fault-policies/) is sent as written.
- MCP proxies and agents keep their own error formats.

### Turn off the OpenAI error format

If your clients parse the error bodies that policies write themselves, for example a guardrail's `{"type":"WORD_COUNT_GUARDRAIL","message":{...}}` body, turn the OpenAI error format off. The setting applies to every LLM provider and LLM proxy on the gateway. Fault policies still run when the format is off.

Set `enable_openai_format` to `false` in the gateway configuration (`config.toml`):

```toml
[policy_engine.llm_errors]
enable_openai_format = false
```

With Helm, add the same block to `gateway.config_toml` in your values file:

```yaml
gateway:
  config_toml: |
    [policy_engine.llm_errors]
    enable_openai_format = false
```

To apply the change, run `docker compose restart` in the directory that holds your `docker-compose.yaml`, or run `helm upgrade` with your values file. For how the gateway loads `config.toml`, see [Gateway configuration and environment interpolation](../setup-and-deployment/configuration.md).

## In this section

| Page | What it covers |
|------|----------------|
| [LLM provider](llm-provider/index.md) | Connect the AI Gateway to an LLM backend: what an LLM Provider holds, who configures it, and a guide for every provider template it ships. |
| [LLM proxy](llm-proxy.md) | Expose an LLM provider through an LLM proxy and deploy one: its own URL context, per-application policies, and the provider rules it inherits. |
| [MCP proxy](mcp-proxy.md) | Route Model Context Protocol traffic through the AI Gateway with an MCP proxy, then deploy one and connect an MCP client to it. |
| [Agent governance](../agent-governance/index.md) | Front an Agent2Agent agent with an `Agent`: protocol bindings, Agent Card serving, and per-operation policies. |

## Related topics

- [How it works](../how-it-works.md) — where these artifacts sit in the request path.
- [Routing](../routing/index.md) — put one proxy in front of several providers or models.
- [MCP governance](../mcp-governance.md) — the policies that attach to an `Mcp` proxy.
