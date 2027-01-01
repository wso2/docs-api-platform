---
title: "Models quick start guide"
description: "Serve an OpenAI model as a Model on the AI Gateway's default model endpoint, issue a Model key, and call it with an OpenAI request."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/quick-start-guide/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/quick-start-guide.md
tags:
  - ai-gateway
  - models
  - model-endpoint
  - quickstart
author: Choreo AI & Agent Management Documentation Team
last_updated: 2027-01-01
content_type: "quickstart"
---

# Quick start guide

This guide serves an OpenAI model through a Model on the gateway's default model endpoint, `openai`. You then issue a key for the Model and call it the way any OpenAI client would. It takes about ten minutes.

Clients call the Model `assistant`, and the gateway asks OpenAI for `gpt-4o-mini`. The name clients use stays the same when you later move the Model to another model or provider.

## Prerequisites

- A running AI Gateway, with `ADMIN_USERNAME` and `ADMIN_PASSWORD` exported in the shell you run these commands from. See [Install the gateway](../setup-and-deployment/install-the-gateway.md).
- An OpenAI API key.
- `jq`, which the commands use to read values from JSON responses.

The `curl` commands on this page pipe their YAML payload in through a shell heredoc (`--data-binary @- <<'EOF'`), which PowerShell doesn't support. On Windows, run them from Git Bash or Windows Subsystem for Linux (WSL). Alternatively, save the YAML between the `EOF` markers to a file and post that file with `curl.exe`.

## Check the default model endpoint

The gateway provisions the `openai` model endpoint on startup, unless its configuration turns provisioning off. Check that the endpoint exists and where it's served:

```bash
curl -s http://localhost:9090/api/management/v1/model-endpoints/openai \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  | jq 'if .kind == "ModelEndpoint" then {context: .spec.context, state: .status.state} else . end'
```

The command prints the endpoint's context, `/openai/v1` by default, and its state. If the context is different, use it in place of `/openai/v1` in the commands on this page.

If the command prints an error instead, the gateway didn't provision the endpoint. For the reasons and the settings, see [The default model endpoint](model-endpoints.md#the-default-model-endpoint).

## Create a provider for Models

Deploy an LLM provider with `exposure: none`. A provider like this publishes no route of its own, so clients can reach it only through the Models that target it. Replace *`<openai-api-key>`* with your OpenAI API key, keeping the `Bearer ` prefix:

```bash
curl -X POST http://localhost:9090/api/management/v1/llm-providers \
  -H "Content-Type: application/yaml" \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  --data-binary @- <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: LlmProvider
metadata:
  name: openai-models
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
      value: Bearer <openai-api-key>
EOF
```

A provider with `exposure: none` takes no `context`, `accessControl`, or policies. The gateway calls its upstream directly, with the credential in `upstream.auth`.

To keep the key out of the provider definition, store it as a gateway secret and reference it with {% raw %}`{{ secret "<secret-name>" }}`{% endraw %}. See [Authenticate backends](../authenticate-backends.md).

## Define the Model

Deploy a Model that the `openai` endpoint serves, with one target on the provider you created:

```bash
curl -X POST http://localhost:9090/api/management/v1/models \
  -H "Content-Type: application/yaml" \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  --data-binary @- <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: Model
metadata:
  name: assistant
spec:
  displayName: Assistant
  version: v1.0
  modelName: assistant
  endpoints: [openai]
  targets:
    - name: gpt-4o-mini
      provider: openai-models
EOF
```

Three values shape the Model:

- **`modelName`**: the name clients send in the request's `model` member.
- **`endpoints`**: the model endpoints that serve the Model. The Model is unknown on any other endpoint.
- **`targets`**: the provider that serves the Model, and the model name that provider is asked for.

## Issue a Model key

The `openai` endpoint authenticates clients with API keys. Create a key for this Model and keep its value in a shell variable, rather than printing it to your terminal:

```bash
MODEL_KEY=$(curl -s -X POST \
  http://localhost:9090/api/management/v1/models/assistant/api-keys \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"name":"assistant-client"}' \
  | jq -r '.apiKey.apiKey')
```

Check that a key came back:

```bash
test -n "$MODEL_KEY" && test "$MODEL_KEY" != "null" && echo "key issued"
```

The gateway returns a key's value only when it creates or regenerates the key. Store it securely.

## Call the Model

Send a chat completion request to the endpoint, naming the Model:

```bash
curl -s -k https://localhost:8443/openai/v1/chat/completions \
  -H "Authorization: Bearer $MODEL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "assistant", "messages": [{"role": "user", "content": "Hello"}]}' \
  | jq '{model, reply: .choices[0].message.content}'
```

The response's `model` is `assistant`, the name the client sent, although OpenAI served `gpt-4o-mini`. The model that served the request appears in analytics rather than in the response.

The `-k` flag tells `curl` to skip Transport Layer Security (TLS) certificate verification. The router presents the self-signed listener certificate that the setup script generates, and no certificate authority trusts it. Outside local testing, give the router a certificate from a trusted certificate authority and remove `-k`.

## List the Models the key can use

The endpoint's catalog follows the OpenAI format. With a Model key, it lists only that key's Model:

```bash
curl -s -k https://localhost:8443/openai/v1/models \
  -H "Authorization: Bearer $MODEL_KEY" | jq '[.data[].id]'
```

A Model key reaches its own Model and no other. A request that names another Model, or a model that doesn't exist, gets the same `401` as an invalid key. So a key can't discover which other Models the gateway serves:

```bash
curl -s -k -o /dev/null -w "%{http_code}\n" https://localhost:8443/openai/v1/chat/completions \
  -H "Authorization: Bearer $MODEL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "some-other-model", "messages": [{"role": "user", "content": "Hello"}]}'
```

The command prints `401`.

## Clean up

Delete the Model first, which also revokes its keys. The gateway refuses to delete a provider while any Model targets it:

```bash
curl -X DELETE http://localhost:9090/api/management/v1/models/assistant \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD"
curl -X DELETE http://localhost:9090/api/management/v1/llm-providers/openai-models \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD"
```

## Next steps

- Add a second target and route between them: [Define a Model](define-a-model.md#route-between-targets)
- Serve Models at a context or in a format of your own: [Configure model endpoints](model-endpoints.md)
- Give an application a key for every Model on an endpoint: [Authenticate clients](authenticate-clients.md)
