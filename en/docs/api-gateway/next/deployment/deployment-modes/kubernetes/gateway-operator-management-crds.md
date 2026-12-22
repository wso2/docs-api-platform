---
title: "Gateway Operator Management CRDs"
description: "Management-API-backed Kubernetes CRDs in API Gateway: LlmProvider, LlmProxy, Mcp, ApiKey, SubscriptionPlan, Subscription, Certificate for mTLS, and Backend."
canonical_url: https://wso2.com/api-platform/docs/api-gateway/next/deployment/deployment-modes/kubernetes/gateway-operator-management-crds/
md_url: https://wso2.com/api-platform/docs/api-gateway/next/deployment/deployment-modes/kubernetes/gateway-operator-management-crds.md
tags:
  - api-gateway
  - kubernetes
  - deployment
  - operator
  - mtls
author: Choreo API Management Documentation Team
last_updated: 2026-12-04
content_type: "reference"
---

# Gateway Operator — Management CRDs

This document covers the optional management-API-backed custom resources supported by the Gateway Operator: `LlmProviderTemplate`, `LlmProvider`, `LlmProxy`, `Mcp`, `ApiKey`, `SubscriptionPlan`, `Subscription`, `Certificate`, and `Backend`.

For the main operator modes (Platform CRDs and Kubernetes Gateway API), see [Kubernetes Operator deployment mode](./gateway-operator.md).

## Overview

In addition to `RestApi`, the operator supports management-API-backed CRDs such as `LlmProviderTemplate`, `LlmProvider`, `LlmProxy`, `Mcp`, `ApiKey`, `SubscriptionPlan`, `Subscription`, `Certificate`, and `Backend`. `Backend` uses the `gateway.choreolabs.com/v1` API group; the others use `gateway.api-platform.wso2.com/v1`. See [Global Backends](../../../backends/global-backends.md) for the `Backend` resource.

These resources use the same gateway selection model as `RestApi` (labels + `APIGateway.spec.apiSelector`).

## Shared Prerequisites

Create a Kubernetes Secret containing credentials and tokens used by policy parameters and resource configurations:

```sh
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: httproute-demo-policy-credentials
type: Opaque
stringData:
  subscriptionKey: My-Key
  subscriptionKeyResource: My-Key-Resource
  apikey-restapi-value: demo-apikey-value-1234567890-abcdef
  apikey-header-name: X-API-Key
  apikey-llmprovider-value: demo-llmprovider-apikey-value
  apikey-llmproxy-value: demo-llmproxy-apikey-value
  llm-upstream-authorization: Bearer sk-test-key
  subscription-token: demo-subscription-token-1234567890-abcdef
EOF

kubectl get secret httproute-demo-policy-credentials
```

**Note:** The operator uses Kubernetes-native `valueFrom.secretKeyRef` references in policy parameters and resource configurations, allowing dynamic secret resolution at reconciliation time. This approach provides better security and follows Kubernetes best practices for secret management.

### Deploy LLM Backend Mock (Prerequisites for LLM Flow)

The LLM resources require a mock OpenAI-compatible backend (Prism + nginx HTTPS). The manifest deploys to `apigateway-demo` by default; override to `default` namespace with:

```sh
curl -sL https://raw.githubusercontent.com/wso2/api-platform/refs/heads/main/kubernetes/helm/resources/apigateway-restapi-operator-demo/05b0-mock-openapi-https.yaml \
  | sed 's/namespace: apigateway-demo/namespace: default/g' \
  | kubectl apply -f -

kubectl get deploy,svc -n default -l 'app.kubernetes.io/name in (mock-openai,mock-openai-https)'
```

Wait for both Deployments to be `Ready` before proceeding.

### Deploy ApiKey Resources (Prerequisites)

Apply `ApiKey` CRs up front. The LLM-parent ApiKeys (`demo-llmprovider-apikey`, `demo-llmproxy-apikey`) will retry reconciliation automatically once their parent `LlmProvider`/`LlmProxy` are created.

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: ApiKey
metadata:
  name: demo-llmprovider-apikey
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  parentRef:
    kind: LlmProvider
    name: demo-llm-provider-apikey
  displayName: demo key for llm provider parent
  apiKey:
    valueFrom:
      name: httproute-demo-policy-credentials
      key: apikey-llmprovider-value
  expiresIn:
    duration: 30
    unit: days
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: ApiKey
metadata:
  name: demo-llmproxy-apikey
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  parentRef:
    kind: LlmProxy
    name: demo-llm-proxy-apikey
  displayName: demo key for llm proxy parent
  apiKey:
    valueFrom:
      name: httproute-demo-policy-credentials
      key: apikey-llmproxy-value
  expiresIn:
    duration: 30
    unit: days
EOF

kubectl get apikey
```

## Deploy LLMProviderTemplate, LLMProvider, LLMProxy

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: LlmProviderTemplate
metadata:
  name: openai-test
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: OpenAI
  promptTokens:
    location: payload
    identifier: $.usage.prompt_tokens
  completionTokens:
    location: payload
    identifier: $.usage.completion_tokens
  totalTokens:
    location: payload
    identifier: $.usage.total_tokens
  remainingTokens:
    location: header
    identifier: x-ratelimit-remaining-tokens
  requestModel:
    location: payload
    identifier: $.model
  responseModel:
    location: payload
    identifier: $.model
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: LlmProvider
metadata:
  name: demo-llm-provider-apikey
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: OpenAI Provider with APIKey
  version: v1.0
  template: openai-test
  context: /llm-invoke-context-apikey
  accessControl:
    mode: allow_all
  policies:
    - name: api-key-auth
      version: v1
      paths:
        - path: /chat/completions
          methods: [POST]
          params:
            key:
              valueFrom:
                secretKeyRef:
                  name: httproute-demo-policy-credentials
                  key: apikey-header-name
            in: header
  upstream:
    url: http://mock-openai:4010/openai/v1
    auth:
      type: api-key
      header: Authorization
      value:
        valueFrom:
            name: httproute-demo-policy-credentials
            key: llm-upstream-authorization
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: LlmProxy
metadata:
  name: demo-llm-proxy-apikey
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: Lifecycle LLM Proxy with APIKey
  version: v1.0
  context: /proxy-invoke-test-apikey
  policies:
    - name: api-key-auth
      version: v1
      paths:
        - path: /chat/completions
          methods: [POST]
          params:
            key:
              valueFrom:
                secretKeyRef:
                  name: httproute-demo-policy-credentials
                  key: apikey-header-name
            in: header
  provider:
    id: demo-llm-provider-apikey
    auth:
      type: api-key
      header: X-API-Key
      value:
        valueFrom:
            name: httproute-demo-policy-credentials
            key: apikey-llmprovider-value
EOF

kubectl get llmprovidertemplate,llmprovider,llmproxy
```

**valueFrom pattern for LLM resources:**
- Policy parameters in `policies[].paths[].params` support `valueFrom.secretKeyRef` for dynamic secret resolution.
- Upstream authentication credentials can be sourced from Kubernetes Secrets via `valueFrom`.
- The operator resolves all `valueFrom` references before sending the configuration to the gateway.

### Sample LLM API-key Protected Invocations

```bash
# LlmProvider API-key protected (wrong key -> reject)
curl -sS -k -i \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: wrong-api-key-not-valid' \
  --request POST \
  --url 'https://localhost:8443/llm-invoke-context-apikey/chat/completions' \
  --data '{
    "model": "gpt-4",
    "messages": [{"role":"user","content":"Hello from provider apikey test"}]
  }'

# LlmProvider API-key protected (valid key -> 200)
curl -sS -k \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: demo-llmprovider-apikey-value' \
  --request POST \
  --url 'https://localhost:8443/llm-invoke-context-apikey/chat/completions' \
  --data '{
    "model": "gpt-4",
    "messages": [{"role":"user","content":"Hello from provider apikey test"}]
  }'

# LlmProxy API-key protected (valid key -> 200)
curl -sS -k \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: demo-llmproxy-apikey-value' \
  --request POST \
  --url 'https://localhost:8443/proxy-invoke-test-apikey/chat/completions' \
  --data '{
    "model": "gpt-4",
    "messages": [{"role":"user","content":"Hello from proxy apikey test"}]
  }'
```

## Deploy MCP

### Deploy MCP Backend (Prerequisites for MCP Flow)

The MCP resources require the `mcp-server-backend` service. The manifest deploys to `apigateway-demo` by default; override to `default` namespace with:

```sh
curl -sL https://raw.githubusercontent.com/wso2/api-platform/refs/heads/main/kubernetes/helm/resources/apigateway-restapi-operator-demo/05c0-mcp-server-backend.yaml \
  | sed 's/namespace: apigateway-demo/namespace: default/g' \
  | kubectl apply -f -

kubectl get deploy,svc -n default -l app.kubernetes.io/name=mcp-server-backend
```

Wait for the Deployment to be `Ready` before proceeding.

### Deploy MCP CR

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: Mcp
metadata:
  name: everything-mcp-v1.0
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: Everything
  version: v1.0
  context: /everything
  specVersion: "2025-06-18"
  upstream:
    url: http://mcp-server-backend:3001
  tools: []
  resources: []
  prompts: []
EOF

kubectl get mcp
```

### Sample MCP Client Invocations

```bash
# 1) MCP initialize (capture headers to extract mcp-session-id)
curl -sS -k -D /tmp/mcp-init-headers.txt \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --request POST \
  --url 'https://localhost:8443/everything/mcp' \
  --data '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"initialize",
    "params":{
      "protocolVersion":"2025-06-18",
      "capabilities":{"roots":{"listChanged":true}},
      "clientInfo":{"name":"gateway-it-client","version":"1.0.0"}
    }
  }'

# 2) Extract session id from initialize response headers
SESSION_ID="$(awk 'BEGIN{IGNORECASE=1} /^mcp-session-id:/ {print $2}' /tmp/mcp-init-headers.txt | tr -d '\r')"
echo "SESSION_ID=$SESSION_ID"

# 3) MCP tools/call ("add") using same session
curl -sS -k \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "mcp-session-id: ${SESSION_ID}" \
  --request POST \
  --url 'https://localhost:8443/everything/mcp' \
  --data '{
    "jsonrpc":"2.0",
    "id":2,
    "method":"tools/call",
    "params":{
      "name":"add",
      "arguments":{"a":40,"b":60}
    }
  }'
```

Expected result: initialize returns success JSON-RPC response; `tools/call` returns `result.content[0].text` containing `The sum of 40 and 60 is 100.`

## Deploy RestAPI with Policy Parameter from Secret

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: RestApi
metadata:
  name: hello-normal-api-policy
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: hello-normal-api-policy
  version: v1.0
  context: /hello-normal-policy
  upstream:
    main:
      url: http://hello-backend:9080
  policies:
    - name: subscription-validation
      version: v1
      params:
        subscriptionKeyHeader:
          valueFrom:
            secretKeyRef:
              name: httproute-demo-policy-credentials
              key: subscriptionKey
    - name: set-headers
      version: v1
      params:
        request:
          headers:
            - name: X-Client-Version
              value: "1.2.3"
  operations:
    - method: GET
      path: /test-policy
    - method: GET
      path: /test-policy-resource
      policies:
        - name: subscription-validation
          version: v1
          params:
            subscriptionKeyHeader:
              valueFrom:
                secretKeyRef:
                  name: httproute-demo-policy-credentials
                  key: subscriptionKeyResource
EOF

kubectl get restapi
```

Sample verification curls:

```bash
curl --request GET \
  --url https://localhost:8443/hello-normal-policy/test-policy \
  --header 'Accept: application/json' -k

curl --request GET \
  --url https://localhost:8443/hello-normal-policy/test-policy-resource \
  --header 'Accept: application/json' -k
```

**Pattern explanation:**
- Policy parameters support both inline values and `valueFrom` references.
- `valueFrom.secretKeyRef` resolves the value from a Kubernetes Secret at reconciliation time.
- Nested fields within policy parameters are automatically traversed and resolved.
- The resolved string value replaces the `valueFrom` object before the API configuration is sent to the gateway.

## Deploy Hello Backend (Prerequisites for RestAPI Flows)

The RestAPI resources route to the `hello-backend` service. The manifest deploys to `apigateway-demo` by default; override to `default` namespace with:

```sh
curl -sL https://raw.githubusercontent.com/wso2/api-platform/refs/heads/main/kubernetes/helm/resources/apigateway-restapi-operator-demo/03-backend.yaml \
  | sed 's/namespace: apigateway-demo/namespace: default/g' \
  | kubectl apply -f -

kubectl get deploy,svc -n default
```

Wait for the Deployment to be `Ready` before proceeding.

## Deploy RESTAPI with API Key

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: RestApi
metadata:
  name: hello-apikey-api
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: hello-apikey-api
  version: v1.0
  context: /hello-apikey
  upstream:
    main:
      url: http://hello-backend:9080
  policies:
    - name: api-key-auth
      version: v1
      params:
        key: X-API-Key
        in: header
  operations:
    - method: GET
      path: /test
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: ApiKey
metadata:
  name: demo-restapi-apikey
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  parentRef:
    kind: RestApi
    name: hello-apikey-api
  displayName: demo key for rest api parent
  apiKey:
    valueFrom:
      name: httproute-demo-policy-credentials
      key: apikey-restapi-value
  expiresIn:
    duration: 29
    unit: days
EOF

kubectl get restapi,apikey
```

Sample verification curls:

```sh
# Wrong key should be rejected (typically 401)
curl --request GET \
  --url https://localhost:8443/hello-apikey/test \
  --header 'Accept: application/json' \
  --header 'X-API-Key: wrong-api-key-not-valid' \
  -k -i

# Correct key should pass (200)
curl --request GET \
  --url https://localhost:8443/hello-apikey/test \
  --header 'Accept: application/json' \
  --header 'X-API-Key: demo-apikey-value-1234567890-abcdef' \
  -k
```

## Deploy REST API with Subscriptions

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: RestApi
metadata:
  name: hello-sub-api
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: hello-sub-api
  version: v1.0
  context: /hello-sub
  upstream:
    main:
      url: http://hello-backend:9080
  policies:
    - name: subscription-validation
      version: v1
      params:
        subscriptionKeyHeader:
          valueFrom:
            secretKeyRef:
              name: httproute-demo-policy-credentials
              key: subscriptionKey
  operations:
    - method: GET
      path: /new
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: SubscriptionPlan
metadata:
  name: demo-plan
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  planName: demo-plan
  status: ACTIVE
  stopOnQuotaReach: true
  throttleLimitCount: 1000
  throttleLimitUnit: Min
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: Subscription
metadata:
  name: demo-subscription
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  apiId: hello-sub-api
  subscriptionPlanId: demo-plan
  status: ACTIVE
  subscriptionToken:
    valueFrom:
      name: httproute-demo-policy-credentials
      key: subscription-token
EOF

kubectl get restapi,subscriptionplan,subscription
```

Sample verification curls:

```sh
# Missing key should be rejected (403)
curl --request GET \
  --url https://localhost:8443/hello-sub/new \
  --header 'Accept: application/json' \
  -k -i

# Wrong key should be rejected (403)
curl --request GET \
  --url https://localhost:8443/hello-sub/new \
  --header 'Accept: application/json' \
  --header 'My-Key: wrong-subscription-token-not-valid' \
  -k -i

# Correct subscription token should pass (200)
curl --request GET \
  --url https://localhost:8443/hello-sub/new \
  --header 'Accept: application/json' \
  --header 'My-Key: demo-subscription-token-1234567890-abcdef' \
  -k
```

### Define a plan with conditions

Instead of a single throttle limit, a `SubscriptionPlan` can list conditions. Each condition is one kind of usage the plan limits. A built-in condition (`request-count`, `tool-call-count`, `token-count`) has one or more time windows; a custom condition has the key-value pairs its policy reads:

| Type | Fixed `id` | Counts | Enforced by |
|---|---|---|---|
| `request-count` | `requests` | API requests | `subscription-request-ratelimit` (every window), or `subscription-validation` v1 (one window) |
| `tool-call-count` | `tool-calls` | MCP `tools/call` requests | `subscription-tool-ratelimit` |
| `token-count` | `tokens` | LLM tokens (`total`, `prompt`, or `completion`) | `subscription-token-ratelimit` |
| `custom` | your own | Anything a policy you write reads | Your policy |

The rate-limit policies, and a custom condition's policy, read what `subscription-validation` v2 records. So the API needs `subscription-validation` v2 before them in its policy chain. With v1, the API gets only v1's single request window. See [Subscription plan policies](../../../policies/subscription-plan-policies.md#attach-the-policies).

```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: SubscriptionPlan
metadata:
  name: gold-plan
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  planName: Gold
  status: ACTIVE
  conditions:
    - id: requests
      type: request-count
      params:
        limits:
          - count: 1000
            timeAmount: 1
            timeUnit: HOUR
          - count: 10000
            timeAmount: 1
            timeUnit: DAY
        onExceed: reject
    - id: tokens
      type: token-count
      params:
        limits:
          - count: 50000
            timeUnit: DAY
        tokenType: total
    - id: region
      type: custom
      params:
        zone: eu
```

The `region` condition is enforced by a custom policy that reads `zone`. Attach that policy to the API separately, with its `conditionName` set to `region`. See [Write a policy for a custom condition](../../../policies/subscription-plan-policies.md#write-a-policy-for-a-custom-condition).

- A window is `count` per `timeAmount` (default `1`) `timeUnit` (`MINUTE`, `HOUR`, `DAY`, or `MONTH`). A built-in condition has 1 to 10 windows, and no two can cover the same length of time. A custom condition has no windows.
- `onExceed: reject` (the default) answers `429 Too Many Requests` once a window is used up. `onExceed: allow` lets requests through and reports them to analytics as over the quota, so overage can be charged. Both depend on the rate limiter. When its Redis store is unavailable, the default `failure_mode` lets requests through uncounted. They're neither rejected nor reported as overage. See [Configure counting](../../../policies/subscription-plan-policies.md#configure-counting).
- A plan with no conditions and no `throttleLimitCount` is unlimited.
- At `kubectl apply`, the API server refuses an unknown `type`, more than 20 conditions, and a custom condition without an `id`. It also refuses `conditions` together with `throttleLimitCount`, `throttleLimitUnit`, or `stopOnQuotaReach`. With `conditions`, set `onExceed` on the `request-count` condition instead of `stopOnQuotaReach`. The gateway checks the rest, for example one condition of each built-in type and the window rules. The operator reports the gateway's error on the resource.
- Updating a plan to leave out `conditions` and the throttle fields removes its conditions from the gateway.
- `throttleLimitCount` and `throttleLimitUnit` are kept for plans created before conditions. Use `conditions` when you create a plan. A plan that has conditions can't change back to the throttle fields, and the API server refuses that update at `kubectl apply`. A plan that uses the throttle fields can move to `conditions` at any time.

!!! note "Gateways without plan conditions"
    A gateway release that predates plan conditions ignores `conditions`. The operator notices that the gateway didn't keep them, and doesn't mark the plan **Programmed**. It reports that the plan needs a gateway release that supports subscription plan conditions. Plans that use `throttleLimitCount` and `throttleLimitUnit` keep working on every gateway release.

!!! warning "Upgrading the operator with Helm"
    `helm upgrade` does not update the CRDs in the chart's `crds/` directory. Apply the `SubscriptionPlan` CRD of the chart version you install to the cluster before you use `conditions`. Download the chart version you install, and apply the CRD from it:

    ```sh
    helm pull oci://ghcr.io/wso2/api-platform/helm-charts/gateway-operator --version <chart-version> --untar
    kubectl apply -f gateway-operator/crds/gateway.api-platform.wso2.com_subscriptionplans.yaml
    ```

## Deploy REST API with Mutual TLS Certificates

`Certificate` CRs upload certificates to the gateway for TLS with backends and mutual TLS (mTLS) with API callers. For what each `usage` and `role` means and the rules the gateway applies, see [Certificate Management](../../../gateway-controller-management-api/certificate-management.md).

An API refers to a `Certificate` by its `metadata.name`: in `accept[].ca` of the `mtls-auth` policy, and in `tls.identity` and `tls.trustedCAs` of an upstream definition.

### Create Test Certificates (Prerequisites)

Create a CA and a certificate for the API caller, the backend, and the gateway identity, and store them in Secrets:

```sh
# issue <name> <ca> <extendedKeyUsage> <subjectAltName>
issue() {
  openssl req -newkey rsa:2048 -nodes -subj "/CN=$1" -keyout "$1.key" -out "$1.csr"
  printf 'extendedKeyUsage=%s\nsubjectAltName=%s\n' "$3" "$4" > "$1.ext"
  openssl x509 -req -in "$1.csr" -CA "$2.crt" -CAkey "$2.key" -CAcreateserial \
    -days 30 -extfile "$1.ext" -out "$1.crt"
}

for ca in client-ca backend-ca gateway-ca; do
  openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=$ca" \
    -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign" \
    -keyout "$ca.key" -out "$ca.crt"
done
issue client client-ca clientAuth DNS:client.example.com
issue mtls-backend backend-ca serverAuth DNS:mtls-backend
issue gateway-identity gateway-ca clientAuth DNS:gateway.example.com

kubectl create secret generic demo-client-ca --from-file=ca.crt=client-ca.crt
kubectl create secret generic demo-backend-ca --from-file=ca.crt=backend-ca.crt
kubectl create secret tls demo-gateway-identity --cert=gateway-identity.crt --key=gateway-identity.key
kubectl create secret generic mtls-backend-tls \
  --from-file=tls.crt=mtls-backend.crt --from-file=tls.key=mtls-backend.key \
  --from-file=ca.crt=gateway-ca.crt
```

### Deploy mTLS Backend (Prerequisites)

The backend requires a client certificate issued by `gateway-ca` and returns the subject of the certificate it verified:

```sh
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: mtls-backend
data:
  default.conf: |
    server {
      listen 8443 ssl;
      ssl_certificate /tls/tls.crt;
      ssl_certificate_key /tls/tls.key;
      ssl_client_certificate /tls/ca.crt;
      ssl_verify_client on;
      location / {
        default_type text/plain;
        return 200 "client=$ssl_client_s_dn\n";
      }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mtls-backend
spec:
  selector:
    matchLabels:
      app: mtls-backend
  template:
    metadata:
      labels:
        app: mtls-backend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 8443
          volumeMounts:
            - name: conf
              mountPath: /etc/nginx/conf.d
            - name: tls
              mountPath: /tls
              readOnly: true
      volumes:
        - name: conf
          configMap:
            name: mtls-backend
        - name: tls
          secret:
            secretName: mtls-backend-tls
---
apiVersion: v1
kind: Service
metadata:
  name: mtls-backend
spec:
  selector:
    app: mtls-backend
  ports:
    - port: 8443
EOF

kubectl get deploy,svc mtls-backend
```

Wait for the Deployment to be `Ready` before proceeding.

### Deploy Certificates and RestApi

The following manifest creates one `Certificate` per usage and a `RestApi` that uses all three. The API has its own hostname in `vhosts.main`, which a gateway with `mtls_requires_dedicated_hostname` enabled requires for every API that uses `mtls-auth`:

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.api-platform.wso2.com/v1
kind: Certificate
metadata:
  name: demo-client-ca
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: Client CA for API callers
  usage: downstream
  certificate:
    valueFrom:
      name: demo-client-ca
      key: ca.crt
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: Certificate
metadata:
  name: demo-backend-ca
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: Backend CA
  usage: upstream
  certificate:
    valueFrom:
      name: demo-backend-ca
      key: ca.crt
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: Certificate
metadata:
  name: demo-gateway-identity
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: Gateway identity for the mTLS backend
  usage: identity
  certificate:
    valueFrom:
      name: demo-gateway-identity
      key: tls.crt
  privateKey:
    valueFrom:
      name: demo-gateway-identity
      key: tls.key
---
apiVersion: gateway.api-platform.wso2.com/v1
kind: RestApi
metadata:
  name: hello-mtls-api
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: hello-mtls-api
  version: v1.0
  context: /hello-mtls
  vhosts:
    main: mtls.example.com
  upstreamDefinitions:
    - name: mtls-backend
      upstreams:
        - url: https://mtls-backend:8443
      tls:
        identity: demo-gateway-identity
        trustedCAs:
          - demo-backend-ca
  upstream:
    main:
      ref: mtls-backend
  policies:
    - name: mtls-auth
      version: v0
      params:
        accept:
          - ca: demo-client-ca
  operations:
    - method: GET
      path: /test
EOF

kubectl get certificates.gateway.api-platform.wso2.com,restapi
```

**Note:** cert-manager also defines a `Certificate` resource, so use the full name `certificates.gateway.api-platform.wso2.com` with `kubectl get` and `kubectl delete`.

Sample verification curls:

```sh
# Client certificate issued by client-ca should pass (200).
# The backend returns the gateway identity it verified: client=CN=gateway-identity
curl --request GET \
  --url https://mtls.example.com:8443/hello-mtls/test \
  --resolve mtls.example.com:8443:127.0.0.1 \
  --cert client.crt --key client.key \
  -k

# Missing client certificate should be rejected (401)
curl --request GET \
  --url https://mtls.example.com:8443/hello-mtls/test \
  --resolve mtls.example.com:8443:127.0.0.1 \
  -k -i
```

### Relay and Default Identity Certificates

A relay CA, for a load balancer that forwards the caller's certificate in a header, uses `role: relay` and an optional `match`:

```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: Certificate
metadata:
  name: demo-edge-lb
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: Edge load balancer CA
  usage: downstream
  role: relay
  match:
    dnsSANs:
      - lb.example.com
  certificate:
    valueFrom:
      name: demo-edge-lb-ca
      key: ca.crt
```

The gateway's default identity uses `role: default`:

```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: Certificate
metadata:
  name: demo-default-identity
  labels:
    gateway.api-platform.wso2.com/restapi-target: wso2-crd
spec:
  displayName: Default gateway identity
  usage: identity
  role: default
  certificate:
    valueFrom:
      name: demo-gateway-identity
      key: tls.crt
  privateKey:
    valueFrom:
      name: demo-gateway-identity
      key: tls.key
```

For how the gateway uses each role, see [Authenticate API callers with mutual TLS](../../../gateway-controller-management-api/certificate-management.md#authenticate-api-callers-with-mutual-tls) and [Present a client certificate to a backend](../../../gateway-controller-management-api/certificate-management.md#present-a-client-certificate-to-a-backend).

## Validation Notes

- `Subscription.spec.subscriptionPlanId` can be a literal ID or a `SubscriptionPlan` CR name.
- `SubscriptionPlan.spec.conditions` and `SubscriptionPlan.spec.throttleLimitCount`/`throttleLimitUnit`/`stopOnQuotaReach` are mutually exclusive (CEL validation rejects them together).
- `ApiKey.spec.parentRef.kind` supports `RestApi`, `LlmProvider`, and `LlmProxy`.
- `ApiKey.spec.expiresAt` and `ApiKey.spec.expiresIn` are mutually exclusive (CEL validation rejects both together).
- `Certificate.spec.usage`, `spec.role`, and `spec.match` can't change. To change them, delete and recreate the `Certificate`.
- `Certificate.spec.privateKey` is required for `usage: identity`, must come from a Secret through `valueFrom`, and is rejected for every other usage.
- After upload, only an `identity` certificate can change: update its Secret, and the operator [rotates it in place](../../../gateway-controller-management-api/certificate-management.md#rotate-a-gateway-identitys-certificate-and-key). To replace a CA, create a new `Certificate` and update the APIs that refer to it.
- While an API refers to a `Certificate`, deleting the `Certificate` waits: it stays `Terminating` with a `DeletionBlocked` condition and an Event that names the API, and is removed once no API refers to it.
- A new `Certificate`'s `metadata.name` can be at most 100 characters.

## valueFrom Pattern — Kubernetes-Native Secret Resolution

The operator supports Kubernetes-native secret management through the `valueFrom` pattern, allowing policy parameters, credentials, and sensitive values to be resolved from Kubernetes Secrets at reconciliation time.

### Supported Use Cases

The `valueFrom` pattern is supported in:

1. **Policy parameters** in RestApi, LlmProvider, and LlmProxy CRs
   - Any policy param field can reference a Kubernetes Secret
   - Nested policy parameter objects are recursively resolved

2. **Upstream authentication** in LlmProvider and LlmProxy
   - Bearer tokens and API keys sourced from Secrets

3. **API Key values** in ApiKey CRs
   - API key material resolved from Secrets

4. **Subscription tokens** in Subscription CRs
   - Authentication tokens resolved from Secrets

### Pattern Syntax

The `valueFrom` pattern supports two variants depending on the resource type:

**Variant 1: Policy Parameters** (RestApi, LlmProvider, LlmProxy)

Policy parameters use `valueFrom.secretKeyRef` for nested secret references:
```yaml
params:
  subscriptionKeyHeader:
    valueFrom:
      secretKeyRef:
        name: my-secret
        key: subscription-key
```

**Variant 2: Direct Fields** (ApiKey, Subscription, Upstream Auth)

Resource-level secrets use `valueFrom` directly with `name` and `key`:
```yaml
apiKey:
  valueFrom:
    name: my-secret
    key: api-key-value
```

**Fields:**
- `name`: Required. Name of the Kubernetes Secret.
- `key`: Required. The data key within the Secret.
- `namespace`: Optional. Defaults to the CR's namespace.

### How It Works

1. Operator watches all Kubernetes `Secret` resources in the namespace.
2. At reconciliation, operator fetches referenced Secret and extracts the value.
3. The `valueFrom` object is replaced with the resolved string value.
4. Configuration is sent to gateway-controller with resolved values only.
5. If Secret is missing, reconciliation retries automatically.

### Change Detection

The operator computes a fingerprint of all referenced Secret `resourceVersion` fields. When a Secret changes, affected CRs are automatically re-reconciled, ensuring credentials stay synchronized without manual intervention.

### Example: RestApi with Policy Parameter from Secret

Create the Secret:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-credentials
  namespace: default
type: Opaque
stringData:
  subscription-key: "My-Subscription-Key-123"
```

Reference in RestApi:
```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: RestApi
metadata:
  name: protected-api
spec:
  context: /protected
  upstream:
    main:
      url: https://backend.example.com
  policies:
    - name: subscription-validation
      version: v1
      params:
        subscriptionKeyHeader:
          valueFrom:
            secretKeyRef:
              name: api-credentials
              key: subscription-key
```

The gateway receives the resolved policy parameter:
```yaml
policies:
  - name: subscription-validation
    version: v1
    params:
      subscriptionKeyHeader: "My-Subscription-Key-123"
```

Update the Secret anytime; the operator automatically redeploys with the new value.

### Example 2: ApiKey with Direct valueFrom

Reference in ApiKey (using `name` and `key` directly):
```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: ApiKey
metadata:
  name: my-api-key
spec:
  parentRef:
    kind: RestApi
    name: protected-api
  apiKey:
    valueFrom:
      name: api-credentials
      key: api-key-material
  expiresIn:
    duration: 30
    unit: days
```

**Key Difference:**
- RestApi policy params use nested `secretKeyRef` structure
- ApiKey, Subscription, and upstream auth use flat `name`/`key` under `valueFrom`
