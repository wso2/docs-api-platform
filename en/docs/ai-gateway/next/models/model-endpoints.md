---
title: "Configure model endpoints"
description: "Configure the AI Gateway's default model endpoint, create model endpoints of your own, and set the transformers that let an endpoint reach each provider."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/model-endpoints/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/model-endpoints.md
tags:
  - ai-gateway
  - models
  - model-endpoint
  - transformers
  - configuration
author: Choreo AI & Agent Management Documentation Team
last_updated: 2027-01-01
content_type: "how-to"
---

# Configure model endpoints

A model endpoint is the API that clients call to reach Models. It has a URL context, a wire format, its own policies and API keys, and a catalog of the Models it serves. This page covers the gateway's default endpoint, endpoints you create, and the transformers that connect an endpoint to providers of other formats.

This page is for the **platform administrator** who sets up the endpoints that applications call.

## The default model endpoint

On startup, the gateway provisions one model endpoint, `openai`, with these properties:

- It's served at `/openai/v1` by default.
- It speaks the OpenAI format.
- It authenticates clients with `api-key-auth`, reading the key from `Authorization: Bearer <key>`. OpenAI client libraries send this header.
- It has a transformer entry for each provider template the gateway ships with. See [Transformers on the default endpoint](#transformers-on-the-default-endpoint).

### Configure the default endpoint

The gateway controller reads the default endpoint's settings from the `[controller.models.endpoint]` table in its `config.toml`:

```toml
[controller.models.endpoint]
provision = true
context = "/openai/v1"
max_request_body_bytes = 0
```

The table takes the following settings:

| Setting | Default | Description |
|---|---|---|
| `provision` | `true` | Whether the gateway provisions the default endpoint, `openai`. |
| `context` | `/openai/v1` | The context the default endpoint is served at. It must be an absolute path with no trailing slash, and it can't be `/` or a path the gateway reserves. |
| `max_request_body_bytes` | `0` | The largest request body that any model endpoint accepts, not only the default one. `0` means the value of `router.http_listener.per_connection_buffer_limit_bytes`. A larger value than that listener limit is refused at startup, so raise both together. |

The gateway controller refuses to start when one of these values is invalid, whether or not provisioning is on. For how the controller loads `config.toml`, see [Gateway configuration and environment interpolation](../setup-and-deployment/configuration.md).

On Kubernetes, set the same values in the gateway Helm chart under `gateway.config.controller.models.endpoint`:

```yaml
gateway:
  config:
    controller:
      models:
        endpoint:
          provision: true
          context: /openai/v1
          max_request_body_bytes: 0
```

### What provisioning controls

While `provision` is `true`, the gateway owns the `openai` endpoint:

- You can't create or delete `openai` through the management API.
- Its context comes from the `context` setting, not from the endpoint's own `spec`.
- You can still change its policies, transformers, display name, and resilience settings.

The gateway writes the default endpoint's transformers once, when it first creates the endpoint. A gateway upgrade never rewrites them, so your changes to them persist.

With `provision = false`, `openai` is an ordinary endpoint. You can create it yourself, change its context, or delete it.

### When another artifact serves the context

The gateway never takes over a context that another artifact serves. Suppose another API, LLM provider, or LLM proxy serves the configured context on the same virtual host. Then the gateway starts without provisioning `openai` there, or without moving `openai` there. The controller logs a warning naming that artifact, which keeps serving its context.

This check also applies on the first start after an upgrade. If an artifact already serves `/openai/v1`, move that artifact or set another `context`. An `openai` endpoint that the gateway provisioned earlier at another context stays there. To stop the warning without provisioning the endpoint, set `provision = false`.

## Create a model endpoint

Create an endpoint when applications need a context, format, or policy set of their own. The following definition creates an OpenAI endpoint for partner applications, on its own host:

```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: ModelEndpoint
metadata:
  name: partners
spec:
  displayName: Partner Model Endpoint
  version: v1.0
  context: /partners/v1
  vhost: partners-ai.example.com
  inboundTemplate: openai
  transformers:
    - template: anthropic
      type: openai-to-anthropic-transformer
      version: v0
      params:
        anthropicVersion: "{apiVersion:2023-06-01}"
      upstreamPaths: [/v1/messages]
```

Save it as `partners.yaml`, then post the file to the management API:

```bash
curl -X POST http://localhost:9090/api/management/v1/model-endpoints \
  -H "Content-Type: application/yaml" \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  --data-binary @partners.yaml
```

This endpoint serves Models whose providers are on the `openai` or `anthropic` template. To serve a Model on it, list `partners` in the Model's `endpoints`.

Only the `admin` role can create, update, or delete model endpoints. The `admin` and `developer` roles can list and read them.

## Endpoint fields

A model endpoint's `spec` takes the following fields:

| Field | Required | Description |
|---|---|---|
| `displayName` | Yes | A readable name, unique among the gateway's model endpoints. |
| `version` | Yes | The endpoint's version, in the form `v1.0`. |
| `context` | Yes, except on the default endpoint | The path the endpoint is served at. No other endpoint or API can use the same context on the same virtual host. |
| `vhost` | No | The virtual host the endpoint is served on. Defaults to the gateway's default virtual host. |
| `inboundTemplate` | No | The wire format clients send: `openai` (the default), `anthropic`, or `gemini`. See [Formats](#formats). |
| `policies` | No | Policies that run first on every request to the endpoint. See [Authentication](#authentication). |
| `faultPolicies` | No | Policies that run when any request on the endpoint fails, after the Model's own fault policies. |
| `transformers` | No | How the endpoint reaches providers that don't speak its format. See [Transformers](#transformers). |
| `resilience` | No | Route timeouts for the endpoint's operations. See [Timeouts and resilience](../timeouts-and-resilience.md). |
| `deploymentState` | No | `deployed` (the default) or `undeployed`. See [Change, undeploy, and delete an endpoint](#change-undeploy-and-delete-an-endpoint). |

## Formats

The `inboundTemplate` field decides the operations the endpoint serves, where it reads the model name, and the shape of its errors and catalog:

| `inboundTemplate` | Operations, under the endpoint's context | Model read from | Header clients usually send the key in |
|---|---|---|---|
| `openai` | `POST /chat/completions`, and the catalog at `GET /models` | The body's `model` member | `Authorization: Bearer <key>` |
| `anthropic` | `POST /v1/messages`, and the catalog at `GET /v1/models` | The body's `model` member | `x-api-key` |
| `gemini` | `POST /v1beta/models/{model}:generateContent` and `POST /v1beta/models/{model}:streamGenerateContent`, and the catalog at `GET /v1beta/models`. Each is also served under `/v1`. | The path | `x-goog-api-key` |

The gateway rewrites the model name for the target before it forwards the request. On a Gemini endpoint, it rewrites the model segment of the path. On other endpoints, it rewrites the body's `model` member.

An endpoint's catalog lists the Models it serves, in the endpoint's format. A client holding a Model key sees only that key's Model.

## Authentication

When you omit `policies`, the endpoint authenticates clients with `api-key-auth`, reading the key from `Authorization: Bearer <key>`. An explicit list replaces that default and is used exactly as you give it. So `policies: []` serves the endpoint without authentication.

An Anthropic or Gemini endpoint usually reads the key from the header its clients send. Set `policies` for that header:

```yaml
  inboundTemplate: anthropic
  policies:
    - name: api-key-auth
      version: v1
      params:
        key: x-api-key
        in: header
```

A rate limit in an endpoint's `policies` is shared by every Model on the endpoint. For the keys an endpoint accepts, see [Authenticate clients](authenticate-clients.md).

## Transformers

A provider whose template matches the endpoint's format needs no transformer. Any other provider needs a *transformer*: a policy that converts the endpoint's format to the provider's and back. An endpoint lists its transformers in `spec.transformers`.

For each provider a Model targets, the endpoint uses the first of these that applies:

1. The entry that names the provider, with `provider: <provider-name>`.
2. The entry that names the provider's template or template group, with `template: <template>`.
3. No transformer, when the provider's template is the endpoint's format.

When none of these applies, the endpoint can't serve the Model, and the gateway refuses to deploy the Model with `400`. The error names the endpoint, its format, and the provider.

### Transformer entry fields

Each entry takes the following fields:

| Field | Description |
|---|---|
| `provider` or `template` | The providers the entry applies to. Set exactly one. An entry that names a provider wins over one that names its template. |
| `type` | The name of an installed transformer policy, or `none` for a provider that already speaks the endpoint's format. |
| `version` | The transformer policy's major version, such as `v1`. Required unless `type` is `none`. |
| `params` | Parameters passed to the transformer. A string value can include `{apiVersion}` or `{apiVersion:<default>}`, which the gateway fills from the provider's `spec.upstream.apiVersion`. The gateway sets `providerId` itself. |
| `upstreamPaths` | The paths the transformer writes to the provider. They can include `{upstreamModel}`, the target's `name`, and `{apiVersion}`. The gateway uses them only to check that a provider reached through its route allows these paths. |

### Transformers on the default endpoint

The gateway creates the `openai` endpoint with these transformer entries:

| Provider template | Transformer | Provider `upstream.apiVersion` |
|---|---|---|
| `openai` | None needed | Not used |
| `azure-openai` | `openai-to-azure-openai-transformer`. The target's `name` is the deployment name. | Required |
| `anthropic` | `openai-to-anthropic-transformer` | Optional, defaults to `2023-06-01` |
| `gemini` | `openai-to-gemini-transformer` | Optional, defaults to `v1beta` |
| `awsbedrock` | `openai-to-bedrock-transformer`, using the Bedrock Converse API | Not used |
| `mistralai` | `openai-to-mistral-transformer` | Not used |

If the gateway build doesn't include one of these transformer policies, the gateway leaves its entry out.

An endpoint you create starts with only the entries you give it, so copy the ones it needs from the default endpoint's entries. The transformers the gateway ships all read the OpenAI format. An Anthropic or Gemini endpoint can still serve a provider of another format. Install a transformer policy for that provider, and add an entry that names its template or the provider.

The gateway doesn't check which format a transformer reads. An OpenAI transformer on an Anthropic endpoint is accepted, and it then mistranslates the requests it handles.

## Change, undeploy, and delete an endpoint

The gateway protects the Models an endpoint serves when you change or remove the endpoint:

- **Update:** the gateway refuses an update that would stop the endpoint serving a Model it serves, with `409` naming the Model. Removing a transformer that a Model's provider needs, or changing the format, are examples.
- **Undeploy:** set `deploymentState: undeployed` to stop serving the endpoint and keep its configuration. Its Models and keys are kept, and the Models keep serving on their other endpoints.
- **Delete:** the gateway refuses to delete an endpoint that a deployed Model names. Remove the endpoint from those Models first. Deleting an endpoint revokes its endpoint keys.

## Context conflicts

When you create or update a model endpoint, the gateway checks that no other endpoint or API serves its context on the same virtual host.

Other kinds of artifact don't check model endpoints. An API created later at a model endpoint's context isn't refused, and requests to that context can then reach either artifact. The gateway controller logs the conflict at startup. Move one of the two artifacts to resolve it.

## Related topics

- [Define a Model](define-a-model.md): the Models an endpoint serves, and how each provider is reached.
- [Authenticate clients](authenticate-clients.md): endpoint keys and Model keys.
- [Model endpoint management](../reference/management-api/model-endpoint-management.md): the management API operations for model endpoints and their keys.
- [Transform requests and responses](../transform-requests-and-responses.md): the transformer policies that convert between provider formats.
- [Provider templates](../reference/llm-templates.md): the template names that `inboundTemplate` and transformer entries refer to.
