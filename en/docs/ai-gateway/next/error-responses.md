---
title: "Error responses"
description: "How the AI Gateway returns errors on LLM providers and LLM proxies in the OpenAI error format, and how to turn the format off."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/error-responses/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/error-responses.md
tags:
  - ai-gateway
  - llm-provider
  - llm-proxy
  - error-handling
  - openai
  - configuration
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-09
content_type: "concept"
---

# Error responses

When a request to an [LLM provider](gateway-artifacts/llm-provider/index.md) or an [LLM proxy](gateway-artifacts/llm-proxy.md) fails at the gateway, because a policy rejects it or the gateway can't reach the LLM service, the gateway returns the error in the OpenAI error format. On this page, LLM provider and LLM proxy mean the gateway API types (`LlmProvider` and `LlmProxy`), and LLM service means the upstream service they call, such as OpenAI. This page explains which errors use the format, what the client receives, and how to turn the format off.

## Why the gateway uses the OpenAI error format

Most clients of an LLM provider or LLM proxy are OpenAI SDKs. An OpenAI SDK reads an error only from the OpenAI error envelope. Without it, the SDK raises an exception with no usable message, and the developer can't tell an invalid API key from a rate limit or a guardrail block.

So the gateway returns the errors it produces on these APIs in this shape, with the `Content-Type` header set to `application/json`. For example, a request with an invalid gateway API key gets the status `401` and this body:

```json
{"error":{"message":"Invalid API key","type":"authentication_error","param":null,"code":"900901"}}
```

The OpenAI error format is on by default, for every LLM provider and LLM proxy on the gateway. You can't change it for a single API. It doesn't apply to other API types: REST APIs, MCP proxies, and agents keep their own error bodies.

## Which errors use the OpenAI error format

The format applies to errors that the gateway produces. An error that came from the LLM service itself passes through unchanged.

| Error | What the client receives |
|---|---|
| A policy rejects the request or response, for example an authentication failure (`401`), a rate limit (`429`), or a guardrail block (`422`) | The OpenAI error envelope, with the status the policy set. The gateway builds it from the fault code and message the policy reports, or, when the policy reports none, from the message in the policy's own error body. A guardrail also adds an `error.guardrail` block. |
| A policy writes a body that is already in the OpenAI error format, or writes an empty body | The body as the policy wrote it |
| The gateway can't reach the LLM service, for example because the connection is refused (`503`) or times out (`504`) | The OpenAI error envelope, with the type `server_error` and the gateway's fault code: `101503` when the connection fails, `101504` when the LLM service times out, or `303001` when no healthy upstream is available. In some cases the body is empty, see [Limitations](#limitations). |
| The gateway fails to run a policy chain, or can't decode a request body | The OpenAI error envelope, with a generic message and an `error_id` field. The same ID is in the `x-error-id` response header. |
| One of the API's [fault policies](https://wso2.com/api-platform/docs/api-gateway/next/policies/fault-policies/) writes the error body | The body as the fault policy wrote it |
| The LLM service returns its own error, with or without a body | The LLM service's response, unchanged |
| A successful response, or a `HEAD` request | Unchanged |

The gateway never changes the HTTP status code of an error. It changes only the body and its `Content-Type` header.

## Fields in the error envelope

The `error` object has these fields:

| Field | Value |
|---|---|
| `message` | The error message. When the failure has no message, the gateway writes a sentence for the status code. |
| `type` | The OpenAI error type for the status code. See the following table. |
| `param` | Always `null`. |
| `code` | The fault code of the failure, for example `"900901"`, or `null` when no fault code applies. |
| `guardrail` | Present only when a guardrail blocked the request or response. Holds `interveningGuardrail` (the guardrail's name), `action`, `actionReason`, and `direction` (`REQUEST` or `RESPONSE`). It also carries the guardrail's assessments, when the guardrail's `showAssessment` parameter allows it. |
| `error_id` | Present only when the gateway fails to run a policy chain or can't decode a body. Not present for a policy rejection or an unreachable LLM service. Matches the `x-error-id` response header and the gateway logs. |

The gateway sets `type` from the HTTP status code:

| Status code | `type` |
|---|---|
| `401` | `authentication_error` |
| `403` | `permission_error` |
| `429` | `rate_limit_error` |
| `400`, `404`, `405`, `409`, `413`, `415`, `422` | `invalid_request_error` |
| Any other status | `server_error` |

The shipped guardrails reject with `422`, so a guardrail block has the type `invalid_request_error`. The following response is from the Word Count guardrail, rejecting a prompt that has too many words:

```json
{
  "error": {
    "message": "Violation of applied word count constraints detected",
    "type": "invalid_request_error",
    "param": null,
    "code": "906201",
    "guardrail": {
      "interveningGuardrail": "word-count-guardrail",
      "action": "GUARDRAIL_INTERVENED",
      "actionReason": "Violation of applied word count constraints detected",
      "direction": "REQUEST"
    }
  }
}
```

For the fault codes and types that policies report, see [Fault codes and types](https://wso2.com/api-platform/docs/api-gateway/next/policies/fault-policies/#fault-codes-and-types).

## Turn off the OpenAI error format

Turn the format off when your clients parse the error bodies that policies write themselves, for example a guardrail's `{"type":"WORD_COUNT_GUARDRAIL","message":{...}}` body. With the format off, the gateway sends each error as the policy or the gateway produced it. The setting applies to every LLM provider and LLM proxy on the gateway. The API's fault policies still run when the format is off.

Set `enable_openai_format` to `false` in the gateway configuration (`config.toml`):

```toml
[policy_engine.llm_errors]
enable_openai_format = false
```

When you deploy with Helm, add the same block to `gateway.config_toml` in your values file:

```yaml
gateway:
  config_toml: |
    [policy_engine.llm_errors]
    enable_openai_format = false
```

Apply the change:

- Docker Compose: run `docker compose restart` in the directory that holds your `docker-compose.yaml`.
- Helm: run `helm upgrade` with your values file. The gateway pods restart when the configuration changes.

To check the change, send a request that a policy rejects. With the format off, the response body is the policy's own body instead of the `{"error":{...}}` envelope. For how the gateway loads `config.toml`, see [Gateway Configuration and Environment Interpolation](setup-and-deployment/configuration.md).

!!! note
    Gateway releases before this one returned the policies' own error bodies on LLM APIs. If you upgrade a gateway whose clients parse those bodies, turn the format off until the clients read the OpenAI error envelope.

## Limitations

- The `type` field depends only on the status code. A `4xx` status that isn't in the table, such as `402` or `451`, has the type `server_error`.
- A request that matches no API isn't reshaped, because the gateway can't tell what kind of API it was for.
- After a streamed response has started, the status and headers have already reached the client, so a later failure can't become an HTTP error or an OpenAI error envelope.
- When the gateway can't reach the LLM service, and the API has no policy that processes response bodies, the gateway's reply can have no body. The client then receives the status code with an empty body.

## Related topics

- [Fault policies](https://wso2.com/api-platform/docs/api-gateway/next/policies/fault-policies/)
- [Guardrails](guardrails/index.md)
- [Token Based Rate Limiting](token-based-rate-limiting.md)
- [Timeouts and Resilience](timeouts-and-resilience.md)
