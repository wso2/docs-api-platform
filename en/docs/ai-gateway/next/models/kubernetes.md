---
title: "Manage Models on Kubernetes"
description: "Manage Models, model endpoints, and their API keys as Kubernetes custom resources with the gateway operator, including Secret-backed credentials."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/kubernetes/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/models/kubernetes.md
tags:
  - ai-gateway
  - models
  - model-endpoint
  - kubernetes
  - gateway-operator
author: Choreo AI & Agent Management Documentation Team
last_updated: 2027-01-01
content_type: "how-to"
---

# Manage Models on Kubernetes

With the gateway operator, Models and model endpoints are Kubernetes custom resources. You apply them with `kubectl`, and the operator deploys them to your gateways through the management API. This page covers the resources, how they read credentials from Secrets, and what to expect when you apply and delete them.

This page is for the **platform engineer** who runs the AI Gateway on Kubernetes.

## Prerequisites

- The gateway operator installed, and an `APIGateway` whose `apiSelector` selects the namespace or labels you use. See [Kubernetes operator mode](../setup-and-deployment/kubernetes/gateway-operator.md).
- Familiarity with Models and model endpoints. See [Models](index.md).

## The custom resources

The operator serves two custom resources for Models, in the API group `gateway.api-platform.wso2.com/v1`:

- `ModelEndpoint`, for a model endpoint.
- `Model`, for a Model.

A resource's `spec` is the same as the management API's `spec`, with one exception: a credential value is an object that can read from a Secret. The operator deploys each resource to every gateway whose `apiSelector` selects it, as it does for `RestApi` and `LlmProvider` resources.

Three resources that the operator already serves take part in Models too:

- An `LlmProvider` takes `exposure` and `upstream.apiVersion`, as it does in the management API. It requires `accessControl` except when `exposure` is `none`.
- An `ApiKey` issues a Model key or an endpoint key when its `parentRef.kind` is `Model` or `ModelEndpoint`.
- A `ModelEndpoint` named `openai` edits the endpoint the gateway provisions. See [Delete resources](#delete-resources).

## Deploy a Model

The following manifest deploys a provider for Models, a model endpoint, a Model, and a Model key. It reads both credentials from a Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: model-credentials
type: Opaque
stringData:
  openai-authorization: Bearer <openai-api-key>
  assistant-key: <a-key-of-at-least-36-characters>
---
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
      value:
        valueFrom:
          name: model-credentials
          key: openai-authorization
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: ModelEndpoint
metadata:
  name: partners
spec:
  displayName: Partner Model Endpoint
  version: v1.0
  context: /partners/v1
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: Model
metadata:
  name: assistant
spec:
  displayName: Assistant
  version: v1.0
  modelName: assistant
  endpoints: [partners]
  targets:
    - name: gpt-4o-mini
      provider: openai-models
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: ApiKey
metadata:
  name: assistant-client
spec:
  parentRef:
    kind: Model
    name: assistant
  displayName: Assistant client
  apiKey:
    valueFrom:
      name: model-credentials
      key: assistant-key
```

Replace *`<openai-api-key>`* with your OpenAI API key. Replace *`<a-key-of-at-least-36-characters>`* with the key value you give the client. The gateway stores only a hash of that value.

Save the manifest as `models.yaml`. Then apply it and wait for the operator to deploy each resource:

```bash
kubectl apply -f models.yaml
kubectl wait --for=condition=Programmed modelendpoints.gateway.api-platform.wso2.com/partners --timeout=300s
kubectl wait --for=condition=Programmed models.gateway.api-platform.wso2.com/assistant --timeout=300s
kubectl wait --for=condition=Programmed apikey/assistant-client --timeout=300s
```

The endpoint omits `policies`, so it authenticates clients with `api-key-auth` on `Authorization: Bearer <key>`. Clients call the Model at `/partners/v1/chat/completions` on the gateway, with `"model": "assistant"`.

## Apply resources in any order

You can apply a Model together with the endpoints and providers it names, in one file or in any order. The operator retries a Model that reaches the gateway before its endpoints or providers do. It also retries an `ApiKey` that arrives before its Model or endpoint.

The retries follow the operator's `reconciliation` settings in its Helm chart. With the defaults, `maxRetryAttempts: 10`, `initialBackoff: 1s`, and `maxBackoffDuration: 60s`, the operator retries for about four minutes. A resource that still fails after that stays failed until you change its `spec` or re-create it.

## Read values from Secrets and ConfigMaps

A Model target's credential is an object, as on an `LlmProvider`:

- Set `auth.value.value` for an inline credential.
- Set `auth.value.valueFrom` with a `name` and a `key` to read the credential from a Secret in the resource's namespace.

```yaml
  targets:
    - name: gpt-4o
      provider: shared-openai
      auth:
        type: api-key
        header: X-API-Key
        value:
          valueFrom:
            name: shared-openai-route-key
            key: value
```

A value in a policy's, routing policy's, or transformer's `params` can also come from a Secret or a ConfigMap. Replace the value with `valueFrom.secretKeyRef` or `valueFrom.configMapKeyRef`, each with a `name` and a `key`:

```yaml
  policies:
    - name: api-key-auth
      version: v1
      params:
        key:
          valueFrom:
            configMapKeyRef:
              name: model-endpoint-settings
              key: api-key-header
        in: header
```

The operator resolves these values and sends the gateway only the result. The resource stored in Kubernetes keeps the reference, not the value.

When a Secret or ConfigMap that a deployed resource reads changes, the operator redeploys the resource with the new value.

A deployment fails when a Secret, ConfigMap, or key it reads is missing. What happens next depends on what reads it:

- **A value in `params`:** the operator retries, following its `reconciliation` settings. If you add what's missing before the retries run out, a later retry deploys the resource.
- **A credential:** a target's `auth` value, an `LlmProvider` upstream credential, or an `ApiKey` value. The operator doesn't retry, and the resource fails at once.

After a resource has failed, adding what was missing doesn't redeploy it. Change the resource's `spec` or re-create it.

## Delete resources

The operator deletes a resource from the gateway before it removes the resource from Kubernetes. Two cases behave differently from other resources:

- **A model endpoint that a deployed Model names.** The gateway refuses to delete the endpoint while the Model names it, so the operator keeps retrying. The `ModelEndpoint` resource stays in `Terminating` until you delete the Model or remove the endpoint from it.
- **The `openai` endpoint.** A `ModelEndpoint` resource named `openai` edits the endpoint that the gateway provisions. While `controller.models.endpoint.provision` is on, which is the default, deleting the resource leaves the endpoint on the gateway with the configuration it last had. With provisioning off, deleting the resource deletes the endpoint and its keys, as for any other endpoint.

Delete a Model before the providers it targets. The gateway refuses to delete a provider that any Model targets.

## Related topics

- [Kubernetes operator mode](../setup-and-deployment/kubernetes/gateway-operator.md): install the operator and deploy a gateway.
- [Define a Model](define-a-model.md): the fields of a Model's `spec`.
- [Configure model endpoints](model-endpoints.md): the fields of a model endpoint's `spec`, and the Helm values for the default endpoint.
- [Authenticate clients](authenticate-clients.md): what endpoint keys and Model keys reach.
