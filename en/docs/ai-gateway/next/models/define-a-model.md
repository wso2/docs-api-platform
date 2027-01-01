---
title: "Define a Model"
description: "Define a Model on the AI Gateway: its targets, how the gateway reaches each provider, routing between targets, Model policies, and the errors clients see."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/define-a-model/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/define-a-model.md
tags:
  - ai-gateway
  - models
  - llm-provider
  - routing
author: Choreo AI & Agent Management Documentation Team
last_updated: 2027-01-01
content_type: "how-to"
---

# Define a Model

A Model is the name clients send in a request, and the list of provider models that can answer for it. This page covers each part of a Model's definition, and the rules the gateway enforces when you save one.

This page is for the **platform administrator** who decides where each Model runs.

## Prerequisites

- A running AI Gateway, with `ADMIN_USERNAME` and `ADMIN_PASSWORD` exported in the shell you run these commands from. See [Install the gateway](../setup-and-deployment/install-the-gateway.md).
- A model endpoint to serve the Model. The gateway's default endpoint, `openai`, serves OpenAI clients. See [Configure model endpoints](model-endpoints.md).
- At least one deployed LLM provider. See [Create and configure an LLM provider](../gateway-artifacts/llm-provider/create-and-configure-an-llm-provider.md).

## The Model definition

The following definition serves the Model `gpt-4o` on the `openai` endpoint, from one OpenAI provider:

```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: Model
metadata:
  name: gpt-4o
spec:
  displayName: GPT-4o
  version: v1.0
  modelName: gpt-4o
  endpoints: [openai]
  targets:
    - name: gpt-4o
      provider: openai-prod
```

A Model's `spec` takes the following fields:

| Field | Required | Description |
|---|---|---|
| `displayName` | Yes | A readable name for the Model. |
| `version` | Yes | The Model's version, in the form `v1.0`. |
| `modelName` | Yes | The name clients send. It's unique across the gateway's Models and matched exactly, including case. |
| `endpoints` | Yes | The model endpoints that serve the Model. On any other endpoint, the Model is unknown. |
| `targets` | Yes | The provider models that can answer for the Model. See [Targets](#targets). |
| `routing` | With more than one target | The routing policy that chooses a target for each request. See [Route between targets](#route-between-targets). |
| `policies` | No | Policies that run on every request for the Model. See [Apply policies to a Model](#apply-policies-to-a-model). |
| `faultPolicies` | No | Policies that run when a request for the Model fails. |
| `deploymentState` | No | `deployed` (the default) or `undeployed`. An undeployed Model stops serving on every endpoint, and the gateway keeps its configuration. |

## Deploy, update, and delete a Model

Save the definition as `gpt-4o.yaml`, then deploy the Model by posting the file to the management API:

```bash
curl -X POST http://localhost:9090/api/management/v1/models \
  -H "Content-Type: application/yaml" \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  --data-binary @gpt-4o.yaml
```

Update it with `PUT /models/{name}`, and delete it with `DELETE /models/{name}`. Deleting a Model also revokes its API keys.

Only the `admin` role can create, update, or delete Models. The `admin` and `developer` roles can list and read them.

## Rules the gateway enforces on save

The gateway checks a Model against its endpoints and providers when you save it:

- **Every endpoint the Model names must exist.** The endpoint can be deployed or undeployed. A save that names an endpoint the gateway doesn't have is refused with `400`, so create the endpoint first.
- **Every endpoint must be able to serve every provider.** For each of the Model's providers, each endpoint needs a transformer entry or a matching format. A save that fails this check is refused with `400`, and the error names the endpoint and the reason. See [Transformers](model-endpoints.md#transformers).
- **A Model holds the endpoints it names.** The gateway refuses to delete an endpoint that a deployed Model names. Remove the endpoint from those Models first.
- **A Model holds the providers it targets.** The gateway refuses to delete or undeploy a provider that any Model targets, with `409` naming the Models.

The gateway checks an undeployed Model's endpoints only when you deploy it. An undeployed Model doesn't hold its endpoints. If one of them is deleted, remove it from the Model before you save the Model again.

A change to a provider isn't checked against the Models that target it. If the change leaves an endpoint unable to serve a Model, the Model keeps serving on its other endpoints. The gateway controller logs the reason, `Model is not served on this model endpoint`.

## Targets

Each target is one model on one LLM provider:

- **`name`**: the model the provider is asked for, as the provider knows it. For an Azure OpenAI provider, it's the deployment name.
- **`provider`**: the name of a deployed LLM provider.
- **`alias`**: an optional short name that a routing policy can use for the target. It defaults to `name`, and it's unique within the Model. When two targets serve the same model through different providers, give at least one of them an alias.
- **`auth`**: the credential the gateway presents to a provider reached through its own route. See [Providers that keep their route](#providers-that-keep-their-route).

The pair of `provider` and `name` is unique within a Model.

## Choose how the gateway reaches a provider

A provider's `exposure` field decides how the gateway calls it for a Model. Set `exposure` on the provider, not on the Model.

### Providers for Models only

A provider with `exposure: none` publishes no route of its own and issues no API keys. The gateway calls its upstream directly, with the provider's own upstream credential. Use this option for a provider that exists only to serve Models:

{% raw %}
```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: LlmProvider
metadata:
  name: openai-prod
spec:
  displayName: OpenAI for Models
  version: v1.0
  template: openai
  exposure: none
  upstream:
    url: https://api.openai.com/v1
    auth:
      type: api-key
      header: Authorization
      value: 'Bearer {{ secret "openai-key" }}'
```
{% endraw %}

A provider with `exposure: none` takes no `context`, `vhost`, `accessControl`, policies, or fault policies. A target on such a provider takes no `auth`.

### Providers that keep their route

A provider with `exposure: route`, the default, keeps serving its own route. The gateway reaches it through that route over its loopback interface, so the provider's own policies run on Model traffic too.

The target presents a credential that the provider's route accepts, in the same `auth` block an LLM proxy uses for its provider. When the provider's route authenticates with `api-key-auth`, issue a key on the provider and give it to the target:

{% raw %}
```yaml
  targets:
    - name: gpt-4o
      provider: shared-openai
      auth:
        type: api-key
        header: X-API-Key
        value: '{{ secret "shared-openai-model-key" }}'
```
{% endraw %}

The target's credential is write-only, and the gateway never returns it on a read. An update that omits the credential keeps the stored one, as long as the target keeps its provider and its alias. A target without an alias keeps its credential while it keeps its `name`. So give a target an alias if you expect to move it to another model.

A provider reached through its route has three further requirements:

- Its `accessControl` must allow the paths the endpoint calls it on. The endpoint's transformer entry lists them in `upstreamPaths`.
- It must be served on a virtual host that the gateway can name, not a wildcard pattern.
- It can't authenticate its route with JSON Web Tokens (JWT), basic authentication, mutual TLS (mTLS), or subscriptions. For a provider that does, set its `exposure` to `none` instead.

### The provider's API version

Some providers need an API version when the gateway translates a Model request for them. Set it in the provider's `spec.upstream.apiVersion`:

| Provider template | `upstream.apiVersion` |
|---|---|
| `azure-openai` | Required. The Azure OpenAI `api-version`, for example `2024-10-21`. |
| `gemini` | Optional. Defaults to `v1beta`. |
| `anthropic` | Optional. The `anthropic-version` header, which defaults to `2023-06-01`. |

The provider's own route doesn't use this value. A deployed Model is refused when an endpoint's transformer needs an API version that has no default and the provider doesn't set it.

## Route between targets

A Model with more than one target needs a routing policy in `routing`. Any model routing policy works, and its `params` are the policy's own, as the [Policy Hub](https://wso2.com/api-platform/policy-hub) describes them.

The following Model sends three of every four requests to OpenAI and the fourth to Anthropic:

```yaml
spec:
  modelName: chat
  endpoints: [openai]
  targets:
    - name: gpt-4o
      provider: openai-prod
      alias: primary
    - name: claude-sonnet-4-5
      provider: anthropic-prod
      alias: secondary
  routing:
    policy:
      name: model-weighted-round-robin
      version: v1
    params:
      models:
        - model: primary
          weight: 3
        - model: secondary
          weight: 1
```

Where a parameter names a model (`model`, `defaultModel`, or `modelName`), give a target's alias or its `name`. Where a parameter names a provider (`provider`, `defaultProvider`, or `providerName`), give the target's provider name. A provider parameter is optional.

The gateway matches each choice the routing policy makes to a target, using the first of these rules that applies:

1. A provider and model name that belong to one target.
2. A target's alias, or its `name` when it has no alias, with no provider or with that target's own provider.
3. A provider that only one target uses.
4. A model name that only one target uses.
5. The first target on the provider the policy named. If the policy named none of the Model's providers, the first target in the list.

The request goes to the matched target, and the gateway asks its provider for the target's `name`.

The gateway checks `params` against the policy's parameter schema when you save the Model. It doesn't check that the values name a target. A value that matches no target, such as a misspelled alias, falls through to the last rule.

Keep the following in mind for specific routing policies:

- **`llm-header-router`** names only a provider. Its mappings give the target's provider name in `provider` and `defaultProvider`.
- **The cost-based router** matches `modelBudgets[].model` against the model the client asked for, which is the Model's `modelName`, not a target.
- **A provider with an `oauth2` upstream credential** can share a Model with other providers only when the router names the provider before the gateway reads the request body. That holds for a round-robin router whose entries give `provider`, and for `llm-header-router`.
- **A retry goes to the same target.** The gateway doesn't fail a request over to another target.

For the routing policies themselves, see [Load balancing and failover](../routing/routing-policies/load-balancing-and-failover.md) and [LLM header routing](../routing/routing-policies/llm-header-routing.md).

## Apply policies to a Model

A Model's `policies` run on every request for the Model. They run after the endpoint's own policies, which authenticate the client, and before routing.

Model policies see the request and the response in the endpoint's format, whichever provider serves the request. A token-based rate limit or a guardrail on a Model therefore behaves the same whatever its targets are. It also works on endpoints of any format.

Where you attach a rate limit decides what it counts:

| Rate limit in | Counts |
|---|---|
| A Model's `policies` | Requests for that Model only |
| A model endpoint's `policies` | Requests for every Model on that endpoint, together |

A Model's `faultPolicies` run when a request for the Model fails, before the endpoint's own fault policies.

## Errors clients see

The model endpoint answers some requests itself, without reaching a provider. It answers in its own format, and only after its own policies have run. On an endpoint that authenticates clients, which is the default, an unauthenticated client therefore can't discover which Models exist. An endpoint with `policies: []` doesn't authenticate clients, so any caller can discover its Models. See [Authentication](model-endpoints.md#authentication).

On an OpenAI endpoint, the error `code` names the reason:

| Request | Status | OpenAI `code` |
|---|---|---|
| The body isn't a JSON object | `400` | `invalid_json` |
| The request names no Model | `400` | `missing_model` |
| The request gives the model more than once, or not as a string | `400` | `invalid_model` |
| The request names a Model the endpoint doesn't serve | `404` | `model_not_found` |

An Anthropic endpoint answers with an Anthropic error body, such as `{"type": "error", "error": {"type": "not_found_error", ...}}` for a Model it doesn't serve. A Gemini endpoint answers with a Google API error body, such as `{"error": {"code": 404, "status": "NOT_FOUND", ...}}`.

Fault policies and analytics see these errors with a gateway error code and the same message:

| Error | Gateway error code |
|---|---|
| A Model the endpoint doesn't serve | `960006` |
| A missing or invalid model, or a body that isn't JSON | `960001` |
| A missing or invalid model on a Gemini endpoint, which reads it from the path | `960005` |

A fault policy such as `error-response-formatter` reads these values as `${Code}` and `${Message}`. The client receives the body in the endpoint's format, unless a fault policy writes a body of its own.

## What analytics report

The gateway reports each request under the model endpoint that received it, with these values:

- **Provider:** the provider that served the request, not the endpoint's template.
- **Model:** the model that served the request, as its provider named it, for example `gpt-4o-mini-2024-07-18`.
- **Requested model:** the Model's `modelName`.
- **`modelAnalytics`:** the Model, the target that served the request, and the model its provider was asked for. The target appears by its alias, or by its `name` when it has none.

A request to a provider reached through its route is reported once, by the model endpoint.

## Related topics

- [Configure model endpoints](model-endpoints.md): the endpoints that serve Models, and the transformers they need.
- [Authenticate clients](authenticate-clients.md): issue keys that reach one Model or every Model on an endpoint.
- [Model management](../reference/management-api/model-management.md): the management API operations for Models and their keys.
- [Authenticate backends](../authenticate-backends.md): store a provider's upstream credential as a gateway secret.
- [Token-based rate limiting](../token-based-rate-limiting.md): the rate limit policies you can attach to a Model.
