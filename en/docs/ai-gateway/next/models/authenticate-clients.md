---
title: "Authenticate Model clients"
description: "Issue API keys that reach every Model on a model endpoint, or a single Model, and manage their lifecycle through the AI Gateway management API."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/authenticate-clients/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/authenticate-clients.md
tags:
  - ai-gateway
  - models
  - model-endpoint
  - authentication
  - api-keys
author: Choreo AI & Agent Management Documentation Team
last_updated: 2027-01-01
content_type: "how-to"
---

# Authenticate Model clients

A model endpoint that authenticates with `api-key-auth` accepts two kinds of API key. An endpoint key reaches every Model on one endpoint, and a Model key reaches one Model. This page shows you how to choose between them, issue them, and manage them.

This page is for the **platform administrator** who issues keys, and the **AI developer** whose client sends them.

## Prerequisites

- A running AI Gateway, with `ADMIN_USERNAME` and `ADMIN_PASSWORD` exported in the shell you run these commands from. See [Install the gateway](../setup-and-deployment/install-the-gateway.md).
- A model endpoint that authenticates with `api-key-auth`. The default endpoint, `openai`, does, and so does any endpoint that omits `policies`. See [Authentication](model-endpoints.md#authentication).
- `jq`, which the commands use to read the key from the response.

## Choose a key

The two kinds of key differ in what they reach:

| Key | Issued on | Reaches | The catalog lists |
|---|---|---|---|
| Endpoint key | The model endpoint | Every Model the endpoint serves, on that endpoint only | Every Model the endpoint serves |
| Model key | The Model | That Model only, on every endpoint that serves it and authenticates with `api-key-auth` | That Model only |

Use an endpoint key for an application that chooses between many Models. Use a Model key for an application that should reach one Model and nothing else.

## Issue an endpoint key

Create a key on the endpoint and keep its value in a shell variable, rather than printing it to your terminal:

```bash
ENDPOINT_KEY=$(curl -s -X POST \
  http://localhost:9090/api/management/v1/model-endpoints/openai/api-keys \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"name":"team-a"}' \
  | jq -r '.apiKey.apiKey')
```

Replace *`openai`* with the endpoint's name and *`team-a`* with a name for the key.

## Issue a Model key

Create a key on the Model in the same way:

```bash
MODEL_KEY=$(curl -s -X POST \
  http://localhost:9090/api/management/v1/models/gpt-4o/api-keys \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"name":"gpt-4o-app"}' \
  | jq -r '.apiKey.apiKey')
```

Replace *`gpt-4o`* with the Model's name and *`gpt-4o-app`* with a name for the key.

A Model can have keys only while at least one endpoint it names authenticates with `api-key-auth`. Otherwise, the request to create a key returns `409`.

For either kind of key, the gateway returns the key's value only when it creates or regenerates the key. Store the value securely. If you lose it, regenerate the key rather than trying to read it back.

## Send the key

A client sends the key in the header that the endpoint's `api-key-auth` policy reads. On the `openai` endpoint, that's the `Authorization` header with the `Bearer` prefix, which OpenAI client libraries send:

```bash
curl -s -k https://localhost:8443/openai/v1/chat/completions \
  -H "Authorization: Bearer $MODEL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "Hello"}]}'
```

Set the request's `model` to the Model's `modelName`, which can differ from the Model name in the key's path. To send an endpoint key, use `$ENDPOINT_KEY` in place of `$MODEL_KEY`.

An OpenAI client library takes the endpoint's URL as its base URL and the key as its API key. For example, set `base_url` to `https://<gateway-host>:8443/openai/v1` in the OpenAI Python library.

## What a key can't reach

The gateway answers a key's out-of-scope requests as though the key were invalid, so a key can't be used to discover which Models exist:

- A Model key used for another Model, or for a model that doesn't exist, gets the same `401` as an invalid key.
- An endpoint key works only on its own endpoint.
- The endpoint's catalog lists only the Models the key can reach.

## Manage keys

The management API exposes the same five key operations on Models and model endpoints. Each one requires basic authentication and the `admin` or `consumer` role. Replace *`{id}`* with the Model's or the endpoint's name, and *`{apiKeyName}`* with the key's name:

| Operation | On a Model | On a model endpoint | What it does |
|---|---|---|---|
| Create | `POST /models/{id}/api-keys` | `POST /model-endpoints/{id}/api-keys` | Generates a key and returns its value. |
| List | `GET /models/{id}/api-keys` | `GET /model-endpoints/{id}/api-keys` | Lists the keys, without their values. |
| Regenerate | `POST /models/{id}/api-keys/{apiKeyName}/regenerate` | `POST /model-endpoints/{id}/api-keys/{apiKeyName}/regenerate` | Issues a new value and returns it. The previous value stops working. |
| Update | `PUT /models/{id}/api-keys/{apiKeyName}` | `PUT /model-endpoints/{id}/api-keys/{apiKeyName}` | Sets a value you supply, for a key issued outside the gateway. |
| Revoke | `DELETE /models/{id}/api-keys/{apiKeyName}` | `DELETE /model-endpoints/{id}/api-keys/{apiKeyName}` | Revokes the key, so it can no longer authenticate requests. |

Deleting a Model revokes its Model keys, and deleting a model endpoint revokes its endpoint keys.

For the full request and response reference, see [Model management](../reference/management-api/model-management.md) and [Model endpoint management](../reference/management-api/model-endpoint-management.md).

Use a separate key for each client and each environment, so revoking one key doesn't interrupt the others. Regenerate a key when you rotate credentials, and revoke it immediately if you believe it's exposed.

## Related topics

- [Configure model endpoints](model-endpoints.md): set the header an endpoint reads its key from.
- [Define a Model](define-a-model.md): the Models that keys reach.
- [Authenticate clients](../authenticate-clients.md): client authentication on the AI Gateway's other artifacts.
