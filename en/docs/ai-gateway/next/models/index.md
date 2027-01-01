---
title: "Models"
description: "How Models and model endpoints let clients call an AI model by name while the AI Gateway decides which LLM provider serves each request."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/models.md
tags:
  - ai-gateway
  - models
  - model-endpoint
  - llm
  - routing
author: Choreo AI & Agent Management Documentation Team
last_updated: 2027-01-01
content_type: "concept"
---

# Models

A Model lets clients call an AI model by name, while the AI Gateway decides which large language model (LLM) provider serves each request. A client sends its request to a model endpoint and names a Model in it. The gateway then forwards the request to one of that Model's targets.

This page is for the **platform administrator** who decides where models run, and the **AI developer** whose applications call them.

## Why use Models

An application that calls a provider directly is tied to that provider's URL, key, and request format. Moving it to another provider, or adding a second provider, means changing the application.

With Models, an application names the model it wants, and the platform decides where that model runs. You can then make the following changes without touching any client:

- Move a Model from one provider to another.
- Split a Model's traffic across providers, or across models on one provider.
- Serve one Model on endpoints of different formats, such as OpenAI and Anthropic.
- Apply the same rate limits, guardrails, and analytics to a Model, whichever provider serves it.

Clients keep their endpoint, their key, and their request format through all of these changes.

## How Models and model endpoints work together

Two artifacts serve AI models from the gateway:

- A *model endpoint* (`kind: ModelEndpoint`) is the API clients call. It has a URL context, a wire format, its own policies and API keys, and a catalog of the Models it serves.
- A *Model* (`kind: Model`) is the name clients send in a request. It lists the model endpoints that serve it, and its targets.

A *target* is one model on one of your LLM providers that can answer for the Model. It pairs a deployed `LlmProvider` with the model name that provider knows, such as an Azure OpenAI deployment name.

The following diagram shows a request for the Model `gpt-4o` on the gateway's default endpoint, `openai`:

```text
client
  |  POST /openai/v1/chat/completions   {"model": "gpt-4o", ...}
  v
model endpoint "openai" (OpenAI format)
  |  the endpoint's policies, such as api-key-auth
  v
Model "gpt-4o"
  |  the Model's policies, then its routing policy chooses a target
  +--> target: provider "openai-prod", model "gpt-4o"
  +--> target: provider "azure-eu",    deployment "gpt-4o-deployment"
```

The gateway handles each request in this order:

1. The model endpoint runs its policies, which authenticate the client by default.
2. The gateway reads the model name from the request. OpenAI and Anthropic clients send it in the body's `model` member, and Gemini clients send it in the path.
3. The gateway runs the Model's own policies.
4. The Model's routing policy chooses a target. A Model with one target always uses it.
5. If the target's provider doesn't speak the endpoint's format, the endpoint's transformer for that provider converts the request and the response.
6. The gateway sends the request to the target's provider and asks it for the target's model name.
7. The response names the Model the client asked for, whichever target answered it.

## How the gateway reaches a provider

Each target names an LLM provider, and the provider's `exposure` field decides how the gateway calls it:

| Provider `exposure` | How the gateway calls the provider | Credential the gateway presents |
|---|---|---|
| `none` | Directly, in one hop | The provider's own upstream credential |
| `route` (default) | Through the provider's own route, in two hops, so the provider's policies also run | The credential in the target's `auth` |

A provider with `exposure: none` publishes no route of its own and issues no API keys. Clients can reach it only through the Models that target it. Use it for a provider that exists only to serve Models. For both options in detail, see [Define a Model](define-a-model.md#choose-how-the-gateway-reaches-a-provider).

## The default model endpoint

On startup, the gateway provisions one model endpoint, `openai`, at `/openai/v1`. The endpoint has three properties that make it work with OpenAI client libraries without extra setup:

- It speaks the OpenAI format.
- It authenticates clients with API keys sent as `Authorization: Bearer <key>`, which is the header OpenAI client libraries send.
- It has transformers for the provider templates the gateway ships with, so a Model on `openai` can target an OpenAI, Azure OpenAI, Anthropic, Gemini, AWS Bedrock, or Mistral AI provider.

The gateway controller's configuration decides whether the gateway provisions `openai`, and at which context. For the settings, see [Configure model endpoints](model-endpoints.md#the-default-model-endpoint).

## Limitations

Keep the following limitations in mind when you plan a deployment:

- An OpenAI endpoint serves chat completions (`POST <context>/chat/completions`) and the model catalog. An Anthropic endpoint serves Messages, and a Gemini endpoint serves `generateContent` and `streamGenerateContent`.
- The transformers the gateway ships all read the OpenAI format. On an Anthropic or Gemini endpoint, a provider on another template needs a transformer policy that you install.
- The gateway doesn't check which format a transformer reads. It accepts an OpenAI transformer on an Anthropic endpoint, and that transformer then mistranslates the requests it handles.
- A retry goes to the same target. The gateway doesn't fail a request over to another target.
- Providers on the `azureai-foundry` template can't be Model targets.
- The gateway logs, but doesn't refuse, a change to an LLM provider that leaves a model endpoint unable to serve a Model.
- Cost reporting for AWS Bedrock and Gemini targets can miss the model name, because their templates read it from the request path.
- A streamed response object or event line larger than 10 MB is forwarded as the provider sent it, naming the provider's model rather than the Model.
- You manage Models and model endpoints on each gateway, through its management API or the gateway operator. AI & Agent Control Plane doesn't distribute them to gateways.

## In this section

The pages in this section take you from a first Model to a production setup:

| Page | What it covers |
|---|---|
| [Quick start guide](quick-start-guide.md) | Serve an OpenAI model as a Model on the default endpoint, issue a key, and call it. |
| [Define a Model](define-a-model.md) | Targets, provider exposure, routing between targets, Model policies, and the errors clients see. |
| [Configure model endpoints](model-endpoints.md) | The default endpoint's settings, endpoints of your own, wire formats, and transformers. |
| [Authenticate clients](authenticate-clients.md) | Endpoint keys and Model keys: what each one reaches, and how to issue and manage them. |
| [Manage Models on Kubernetes](kubernetes.md) | The `Model` and `ModelEndpoint` custom resources, Secret-backed credentials, and deletion order. |

## Related topics

- [Gateway artifacts](../gateway-artifacts/index.md): how Models relate to LLM providers, LLM proxies, MCP proxies, and agents.
- [Create and configure an LLM provider](../gateway-artifacts/llm-provider/create-and-configure-an-llm-provider.md): the providers that Model targets name.
- [Routing](../routing/index.md): routing policies, which a Model uses to choose between its targets.
