---
title: "Global Backends"
description: "Define a backend once for the whole API Platform Gateway and route API requests to it by name or by request context with the Dynamic Endpoint policy."
canonical_url: https://wso2.com/api-platform/docs/api-gateway/next/backends/global-backends/
md_url: https://wso2.com/api-platform/docs/api-gateway/next/backends/global-backends.md
tags:
  - api-gateway
  - backends
  - routing
  - dynamic-endpoint
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-08
content_type: "how-to"
---

# Global Backends

A *Backend* is a backend service that you define once for the whole gateway, instead of inside one API. Each Backend has a name, optional labels, and one or more endpoint URLs. An API on the gateway can route requests to Backends with the [Dynamic Endpoint](https://wso2.com/api-platform/policy-hub/policies/dynamic-endpoint) policy, and a REST API can also name a Backend as its upstream.

APIs refer to Backends by name. You can add or change a Backend without editing or redeploying the APIs that route to it. To remove a Backend that a deployed API names as its upstream or in `targetUpstream`, first change and redeploy that API. Backends suit services that many APIs share, or that grow over time:

- One backend per tenant, chosen from a header or from a claim in the caller's token.
- Regional deployments of the same service.
- A pool of model or inference backends that several APIs use.
- A family of hosts that differ by one part of their name, such as one host per environment.

This guide is for platform teams and API developers who run API Platform Gateway.

## How Backends work

- **Each Backend is its own upstream.** The gateway keeps a separate connection pool for each Backend. It spreads requests across the Backend's endpoints by weight, and applies the Backend's timeout and Transport Layer Security (TLS) settings.
- **APIs name a Backend as their upstream, or choose one with the Dynamic Endpoint policy.** An API's `upstream.main.ref` field can name a Backend. In the policy, the `targetUpstream` parameter names a fixed target, and the `backendExpression` parameter names the Backend for each request. The `availableBackends` parameter lists the Backends that the expression can choose, by name or by a name pattern such as `tenant-*`.
- **The API's own upstream definitions come first.** If an API has an upstream definition with the same name as a Backend, the `upstream.main.ref` field and the `targetUpstream` parameter refer to the upstream definition. Creating a Backend never changes where that API sends its requests.
- **The Backend's base path replaces the API's.** The gateway removes the API context from the request path and puts the Backend's `basePath` in front of the rest. For example, with the context `/orders/v1.0` and the base path `/v1`, a request to `/orders/v1.0/items` reaches the Backend at `/v1/items`.
- **A request that can't reach its named Backend fails.** If `targetUpstream`, `upstream.main.ref`, or `upstream.sandbox.ref` names a Backend that doesn't exist, the request fails with an error. It doesn't fall back to the API's own upstream. When the `backendExpression` parameter names no Backend that the API allows, the `onNoMatch` parameter decides whether the request fails or falls back.
- **Each gateway has its own Backends.** Create a Backend on every gateway whose APIs route to it. The gateway doesn't send Backends to the [API Control Plane](../../../glossary.md#api-control-plane).

## Before you begin

- Start the gateway and export the admin credentials, as described in the [Quick Start Guide](../quick-start-guide.md). The examples in this guide use `$ADMIN_USERNAME` and `$ADMIN_PASSWORD`.
- To use the CLI, install `ap` and point it at the gateway with `ap gateway add` and `ap gateway use`. For more information, see the [CLI reference](../../../tools/cli/reference.md).
- Routing to Backends with the Dynamic Endpoint policy needs version 1.1 or later of the policy. APIs keep `version: v1` in their policy configuration.

## Step 1: Define a Backend

Create a file named `tenant-b.yaml` with the following content:

```yaml
apiVersion: gateway.choreolabs.com/v1
kind: Backend
metadata:
  name: tenant-b
  labels:
    team: orders
spec:
  displayName: Orders backend for tenant B
  basePath: /v1
  endpoints:
    - url: http://orders-tenant-b:9080
      weight: 70
    - url: http://orders-tenant-b-2:9080
      weight: 30
  timeout:
    connect: 2s
```

The endpoint URLs are placeholders. Replace them with the URLs of backend services that the gateway can reach.

!!! note
    A Backend uses `apiVersion: gateway.choreolabs.com/v1`. APIs and the other gateway resources use `apiVersion: gateway.api-platform.wso2.com/v1`. The gateway rejects a Backend with any other `apiVersion`.

A Backend supports the following fields:

| Field | Required | Description |
| :--- | :--- | :--- |
| `metadata.name` | Yes | The name that APIs use to refer to the Backend. Use 3 to 40 lowercase letters and digits, with single hyphens between them. You can't rename a Backend. |
| `metadata.labels` | No | Labels for organizing Backends, for example `team: orders`. Routing doesn't read them. On Kubernetes, the labels of a `Backend` resource also choose the gateways that the operator deploys it to. |
| `spec.displayName` | No | A human-readable name of up to 253 characters. |
| `spec.description` | No | A description of up to 1023 characters. |
| `spec.basePath` | No | The path that the gateway puts in front of each request it routes to the Backend. It must start with `/` and can't end with `/`. It's optional: omit it to forward the API-relative path, the part of the request path below the API context, as it is. |
| `spec.endpoints` | Yes | One or more endpoints. Each `url` has a scheme, a host, and an optional port, with no path, query string, or fragment. Put a path prefix in `basePath`. All endpoints of a Backend must use the same scheme, either `http` or `https`. |
| `spec.endpoints[].weight` | No | A relative weight from 0 to 100. An endpoint without a weight, or with a weight of `0`, counts as `1`. The gateway gives this weight to each address that its DNS lookup returns for the endpoint's host name: the name's IPv4 addresses, or its IPv6 addresses when it has none. It spreads requests across all of the Backend's addresses in proportion to their weights, so of two endpoints with the same weight, one whose name has two IPv4 addresses gets about twice the requests of one whose name has one. |
| `spec.timeout.connect` | No | The connection timeout, for example `2s` or `500ms`. |
| `spec.tls` | No | Mutual TLS settings for the connection to the Backend. For more information, see [Secure the connection with TLS](#secure-the-connection-with-tls). |

## Step 2: Create the Backend

=== "CLI"

    ```bash
    ap gateway apply -f tenant-b.yaml
    ```

    If a Backend with the same `metadata.name` exists, the `ap gateway apply` command updates it. Otherwise, the command creates the Backend.

=== "Management API"

    ```bash
    curl -X POST http://localhost:9090/api/management/v1/backends \
      -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
      -H 'Content-Type: application/yaml' \
      --data-binary @tenant-b.yaml
    ```

    A successful request returns `201 Created` with the Backend.

=== "Kubernetes"

    With the [Gateway Operator](../deployment/deployment-modes/kubernetes/gateway-operator.md), apply the same file as a custom resource:

    ```bash
    kubectl apply -f tenant-b.yaml
    ```

    The operator selects the gateway for a Backend in the same way as for a `RestApi`, through the `apiSelector` of the `APIGateway`. A label change that makes a different gateway select the Backend doesn't move it, and the previous gateway keeps its copy.

    To move a Backend to another gateway, follow these steps:

    1. Delete the Backend while it still has its previous labels.
    2. Create the Backend with the labels that the other gateway selects.

    While the Backend is missing, the `onNoMatch` parameter decides what happens to requests that name it through `backendExpression`. By default, they get `503 Service Unavailable`. Plan the move for a time when these errors are acceptable. If a deployed API names the Backend as its upstream or in `targetUpstream`, the gateway refuses the delete until that API stops naming it.

If the definition is invalid, the gateway returns `400 Bad Request` with an `errors` array. Each error names the field at fault, for example `spec.endpoints[0].url` or `spec.basePath`. If a Backend with the same `metadata.name` exists, the gateway returns `409 Conflict`.

If the gateway restricts the destinations that artifacts can reach, it checks each endpoint URL in the same way as an API's upstream URLs. An endpoint that the gateway doesn't permit gets `400 Bad Request` naming the field. The gateway doesn't serve a stored Backend that it doesn't permit.

To create, update, or delete Backends, you need the `admin` role. With the `developer` role, you can read them.

## Step 3: Route an API to Backends

An API routes to Backends in two ways. The API's own upstream can name a Backend, so that every request goes there. Or the [Dynamic Endpoint](https://wso2.com/api-platform/policy-hub/policies/dynamic-endpoint) policy, attached to the API or to individual operations, chooses the Backend.

### Use a Backend as the API's upstream

To send every request of an API to one Backend without a policy, name the Backend in `upstream.main.ref`, or in `upstream.sandbox.ref` for the sandbox upstream:

```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: RestApi
metadata:
  name: catalog-api-v1.0
spec:
  displayName: Catalog API
  version: v1.0
  context: /catalog/$version
  upstream:
    main:
      ref: catalog
  operations:
    - method: GET
      path: /items
```

A request to `/catalog/v1.0/items` goes to an endpoint of the `catalog` Backend, with the Backend's base path in front of `/items`. When you update the Backend, the API uses the updated Backend without a redeploy.

- **The API's own upstream definitions come first.** The `ref` field names a Backend only when the API has no upstream definition of that name.
- **You can deploy the API before the Backend.** The API deploys, and the response carries a `BACKEND_NOT_FOUND` warning for the field `spec.upstream.main.ref` in `status.warnings`. Requests get `503 Service Unavailable` until you create the Backend.
- **A templated Backend can't be the upstream.** Its host needs a key that only the Dynamic Endpoint policy supplies. The API deploys with a `BACKEND_TEMPLATED` warning, and the requests that it routes to that Backend as its upstream get `503 Service Unavailable`. To route to a templated Backend, use the policy, as described in [Route to a host chosen per request](#route-to-a-host-chosen-per-request).
- **The API blocks deletion of the Backend.** While the API is deployed, the gateway refuses to delete the Backend with `409 Conflict`, and the response names the API and `spec.upstream.main.ref`.
- **A policy can still route elsewhere.** If the API also has the Dynamic Endpoint policy, the target that the policy chooses takes precedence. The Backend receives the requests that the policy leaves on the API's own upstream.

Only a `RestApi` can name a Backend in its upstream. In other kinds of API, the `ref` field names one of the API's own upstream definitions.

### Route each request by the request context

The `backendExpression` parameter is a Common Expression Language ([CEL](https://cel.dev)) expression. The gateway evaluates it for each request, and the string that it returns names the Backend. The expression can read the following values:

- The request headers, path, query string, and method.
- Metadata that earlier policies set.
- The API and the route.
- The authenticated subject and its claims.

The following API routes each request to the Backend that its `x-tenant` header names. The API routes only to Backends whose names start with `tenant-`. With `onNoMatch: fallback`, some requests go to the `tenant-default` Backend: requests without an `x-tenant` header, and requests whose header names no Backend that matches `tenant-*`. Create `tenant-default` in the same way as `tenant-b`. The `remove-headers` policy keeps the `x-tenant` header from reaching the backend.

```yaml
apiVersion: gateway.api-platform.wso2.com/v1
kind: RestApi
metadata:
  name: orders-api-v1.0
spec:
  displayName: Orders API
  version: v1.0
  context: /orders/$version
  upstream:
    main:
      url: http://orders-default:9080
  policies:
    - name: dynamic-endpoint
      version: v1
      params:
        backendExpression: request.Headers["x-tenant"][0]
        availableBackends:
          - tenant-*
        targetUpstream: tenant-default
        onNoMatch: fallback
    - name: remove-headers
      version: v1
      params:
        request:
          headers:
            - name: x-tenant
  operations:
    - method: GET
      path: /items
```

Save the definition as `orders-api.yaml`, and deploy it with `ap gateway apply -f orders-api.yaml` or `POST /rest-apis`. Then send a request:

```bash
curl http://localhost:8080/orders/v1.0/items -H "x-tenant: tenant-b"
```

The gateway sends the request to an endpoint of `tenant-b`, at `/v1/items`.

The expression can choose only the Backends that the `availableBackends` parameter allows. The `availableBackends` parameter is required when you set `backendExpression`. Each entry is one of the following:

- An exact Backend name, for example `orders-eu`. The Backend doesn't need to exist yet.
- A name pattern, in which `*` stands for any sequence of lowercase letters, digits, and hyphens, including none, as in `tenant-*`, `*-eu`, or `tenant-*-prod`. If you later create a Backend whose name matches the pattern, the API can reach it immediately, without a change to the API.

A list can mix both, for example `[orders-eu, tenant-*]`. A pattern follows these rules:

- It uses lowercase letters, digits, single hyphens, and `*`.
- It has at most 40 characters.
- It contains at least one letter or digit. The gateway rejects `*` and `*-*`, which would allow every Backend on the gateway.
- It doesn't contain `**`.

List exact names when the API owner controls a small, fixed set of Backends. Then only a change to the API can add a Backend that the API reaches. Use a pattern when you add Backends without editing the API, such as one Backend per tenant. Anyone who creates a Backend whose name matches the pattern adds that Backend to the ones the API reaches.

!!! warning
    The caller sets the `x-tenant` header, so any caller can reach any Backend whose name matches `tenant-*` through this API. The `availableBackends` parameter limits the Backends that the API can route to, but it doesn't decide which caller can reach which of those Backends.

    To limit each tenant to its own Backend, read the tenant from a value that the gateway has authenticated, such as a claim in the caller's token. Follow these steps:

    1. Add the `jwt-auth` policy before `dynamic-endpoint`.
    2. Set `backendExpression: auth.Properties["tenant_id"]`.
    3. Change `onNoMatch` to `reject`, or remove it to use the default, `reject`. A token without the claim then gets `503 Service Unavailable` instead of the `targetUpstream` Backend.

    The token issuer must set the claim to the tenant that the caller may reach.

The `onNoMatch` parameter decides what happens when the expression has no value, or returns a value that names no Backend that the API allows. The expression has no value when the request lacks what it reads, for example the `x-tenant` header, or when it returns an empty string. A value names no allowed Backend when it isn't a valid Backend name, matches no Backend, or names a Backend that the `availableBackends` parameter doesn't allow.

- `reject`: the default. The gateway returns `503 Service Unavailable`.
- `fallback`: if `targetUpstream` is set, the request goes there. Otherwise, the request goes to the API's own upstream.

The gateway returns `503 Service Unavailable` in the following cases, whatever the `onNoMatch` value:

- The expression returns something other than a string.
- The expression fails on a value that the request carries, for example when it converts a header that isn't a number.

A broken expression never sends requests to the fallback.

Every request that the policy refuses, through `onNoMatch: reject` or in these cases, gets the same error and message. The response never says why, so a caller can't tell a Backend that doesn't exist from one that the API may not reach:

```json
{"error":"Service Unavailable","message":"The request could not be processed."}
```

A route whose `backendExpression` doesn't compile returns `500 Internal Server Error` instead. For more information, see [Limitations](#limitations).

When the response has an `x-error-id` header, the body also carries `error_id` with the same value. For more information, see [Errors](#errors).

For the full list of parameters and expression variables, see the [Dynamic Endpoint](https://wso2.com/api-platform/policy-hub/policies/dynamic-endpoint) policy. The policy reference also has more examples, such as routing by a JSON Web Token (JWT) claim or by a query parameter.

### Route to a fixed Backend

To send every request of an API or an operation to one Backend, name the Backend in `targetUpstream`:

```yaml
policies:
  - name: dynamic-endpoint
    version: v1
    params:
      targetUpstream: tenant-b
```

If the API has an upstream definition named `tenant-b`, the request goes to that upstream definition instead. Otherwise, the request goes to the Backend. Until you create the Backend, the gateway returns `503 Service Unavailable`, so you can deploy the API first.

### Route to a host chosen per request

When the target hosts follow one naming pattern, define a single *templated Backend* instead of one Backend per host. Its endpoint host contains a placeholder, such as `{env}`, and the Dynamic Endpoint policy computes the key that fills it for each request with the `backendKeyExpression` parameter.

The following Backend serves every environment. The request's key fills `{env}` in the host. The host template and the `client-cert` and `backend-ca` certificate names are examples. Replace them with your own hosts and certificates. Add the certificates to the gateway before you create the Backend, as described in [Secure the connection with TLS](#secure-the-connection-with-tls).

```yaml
apiVersion: gateway.choreolabs.com/v1
kind: Backend
metadata:
  name: env-router
spec:
  endpoints:
    - url: https://url-{env}.url.fr
  tls:
    identity: client-cert
    trustedCAs:
      - backend-ca
```

The following policy reads the key from the `env` header:

```yaml
policies:
  - name: dynamic-endpoint
    version: v1
    params:
      targetUpstream: env-router
      backendKeyExpression: request.Headers["env"][0].lowerAscii()
```

A request with `env: dev` goes to `https://url-dev.url.fr`, and `env: prod` goes to `https://url-prod.url.fr`. To route by the caller's subscription plan, put the `subscription-validation` policy first and read `request.Metadata["x-wso2-subscription-plan-name"]` instead.

!!! warning
    The caller sets the `env` header, so any caller can reach any host that the template allows, including production. Destination checks and a key allowlist limit the hosts, but they don't decide which caller can reach which host. When you must keep each environment apart, read the key from a value that the gateway has authenticated. For example, use a claim in the caller's token or the caller's subscription plan. Authentication alone isn't enough: the token issuer or the plan must set that value to an environment that the caller may use.

A templated Backend follows these rules:

- You name the placeholder: a lowercase letter, then up to 31 lowercase letters, digits, or underscores, in braces, such as `{env}`, `{tenant}`, or `{region}`. The `backendKeyExpression` parameter fills it whatever its name.
- A templated Backend has exactly one endpoint, with exactly one placeholder in the first label of the host and at least one fixed label after it. The gateway rejects any other template with `400 Bad Request`.
- The key must be one lowercase DNS label: letters, digits, and inner hyphens. The fixed text around the placeholder and the key together must fit in 63 characters, the limit of a DNS label. With `url-{env}`, a key can have at most 59 characters. Every host the Backend reaches therefore ends in the fixed domain of the template.
- A request without a valid key gets `503 Service Unavailable`, with the same `error` and `message` as a request that the policy refuses. The `onNoMatch` parameter doesn't apply, because the gateway found the Backend and the API allows it. To limit the keys that a caller can use, test the value in the expression, for example with `matches("^(dev|qa|prod)$")`. Return an empty string for any other value.
- The gateway resolves the expanded host for each request. A host that doesn't resolve gets `503 Service Unavailable`.
- The Backend's `tls` settings apply to every host. The gateway checks each server certificate against the expanded hostname.
- The request reaches the backend with the expanded host in its `Host` header, which can include the port.

If the gateway restricts the destinations that artifacts can reach, it checks the template's scheme when you save the Backend. With a deny list of hostnames, it also checks the template's host with a sample key, so a template inside a denied domain is refused. An allow list may admit only some keys, so it applies at request time only. At request time, it checks the host that each key expands to against the same hostname rules, and it refuses every resolved address that the access control denies. For a Backend that `backendExpression` chooses, the Dynamic Endpoint policy checks the host itself, so the response is the same as for any other request that the policy refuses. A refused request gets `503 Service Unavailable` and never reaches the host.

The gateway keeps the resolved hosts of all templated Backends in one DNS cache. The `max_hosts` and `host_ttl_ms` settings under `[router.upstream.backend_dns_cache]` in the gateway configuration size it. A request for a host beyond `max_hosts` gets `503 Service Unavailable` until an entry expires.

### Add a Backend without changing the API

To onboard another tenant, create its Backend with a name that matches the API's pattern:

```bash
ap gateway apply -f tenant-c.yaml
```

Within a few seconds, requests with `x-tenant: tenant-c` reach `tenant-c`. You don't edit or redeploy the API, because `tenant-c` matches `tenant-*`. If the `availableBackends` parameter lists exact names only, also add the Backend's name to the list and redeploy the API.

## Secure the connection with TLS

To connect to a Backend over mutual TLS, add a `tls` block to its `spec`. Every endpoint of the Backend must then use `https`.

```yaml
spec:
  basePath: /v2
  endpoints:
    - url: https://billing-eu-1.internal.example.com:8443
    - url: https://billing-eu-2.internal.example.com:8443
  tls:
    identity: gateway-billing
    trustedCAs: [billing-ca]
    verifyHostName: true
```

The `tls` block supports the following fields:

| Field | Description |
| :--- | :--- |
| `identity` | The name of a certificate that the gateway presents to the Backend. Upload it with `POST /certificates` and `usage: identity`. |
| `trustedCAs` | The names of the certificates that the gateway trusts for this Backend, instead of the gateway-wide trust bundle. Upload them with `POST /certificates` and `usage: upstream`. Omit the field to use the gateway-wide trust bundle. |
| `verifyHostName` | Whether the gateway checks the hostname of each endpoint against its certificate. The default is `true`. |

For more information about certificates, see [Certificate Management](../gateway-controller-management-api/certificate-management.md).

The gateway always uses the Backend's own `tls` settings. The upstream definitions of the API that routed the request don't apply. The gateway sends each endpoint's own hostname as the server name, except for an endpoint addressed by IP. While `verifyHostName` is `true`, the gateway also checks each endpoint's certificate against that endpoint's own hostname or IP address.

The create and update responses list non-fatal findings in `status.warnings`:

- `TLS_VERIFY_HOSTNAME_DISABLED`: `verifyHostName` is `false`.
- `TLS_IDENTITY_EXPIRED`: the certificate of `identity` has expired.
- `TLS_NO_TRUST_SOURCE`: the endpoints use `https`, the Backend has no `trustedCAs`, and the gateway-wide trust bundle is empty. Requests to the Backend fail with `503` until you set `trustedCAs` or add a trusted certificate to the gateway.

You can't delete a certificate while a Backend's `tls` block names it.

## Manage a Backend

### Update a Backend

Edit the definition file and apply it again with `ap gateway apply -f`, or send it with `PUT /backends/{id}`. The `metadata.name` in the file must match the Backend ID. The gateway applies the change within a few seconds. You don't redeploy the APIs that route to the Backend.

An update doesn't affect a request that the gateway has already sent to an endpoint. A request that the gateway is still matching or routing when the update takes effect can get `503 Service Unavailable`. For the causes, see [Errors](#errors). The gateway keeps the previous endpoints in service only until the policy engine routes by the updated Backend, and then removes them. A request never combines one version's base path with another version's endpoints.

### Delete a Backend

Send a `DELETE` request with the Backend ID:

```bash
curl -X DELETE http://localhost:9090/api/management/v1/backends/tenant-b \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD"
```

While a deployed API names the Backend in `targetUpstream`, `upstream.main.ref`, or `upstream.sandbox.ref`, the gateway refuses the delete with `409 Conflict`. The response lists each API and the field that names the Backend.

To delete a Backend that a deployed API names, follow these steps:

1. Remove the reference from the API and redeploy the API, or delete the API.
2. Delete the Backend.

An API with its own upstream definition of the same name doesn't block the delete, because that API never uses the Backend. On Kubernetes, a deleted `Backend` resource stays in the `Terminating` state until no API names it, and then the operator removes it.

If APIs choose the Backend through `backendExpression`, the `onNoMatch` parameter decides what happens to requests that name the Backend after you delete it. By default, these requests get `503 Service Unavailable`, as for any name that matches no Backend. If the gateway can't pass the delete to its policy engine, the delete still succeeds and the gateway logs an error. Requests keep reaching the Backend until the next change to any Backend.

### Find a Backend

Use the following management API operations to find Backends:

| Task | Management API |
| :--- | :--- |
| List the Backends | `GET /backends` |
| Get one Backend | `GET /backends/{id}` |

For the request and response formats, see [Backend Management](../gateway-controller-management-api/backend-management.md).

## Use Backends with an immutable gateway

An [immutable gateway](../deployment/deployment-modes/immutable-gateway.md) reads `kind: Backend` artifacts from its artifacts directory, along with its APIs. The gateway creates the Backends before the APIs, so an API that names a Backend serves requests from the start.

## Errors

The following responses come from routing to Backends or from managing them:

| Response | Cause |
| :--- | :--- |
| `503 Service Unavailable` with the error code `960006` and the message `The request could not be processed.` | The `backendExpression` parameter has no value or names no Backend that the API allows, and `onNoMatch` is `reject`. |
| `503 Service Unavailable` with the error code `960006` and the message `The request could not be processed.` | The expression fails on a value that the request carries, or returns something other than a string. |
| `503 Service Unavailable` with the error code `960006` and the message `The request could not be processed.` | The `backendExpression` parameter chooses a templated Backend, and the request has no valid key for it. |
| `503 Service Unavailable` with the error code `960006` and the message `The request could not be processed.` | The `backendExpression` parameter chooses a templated Backend, and the key expands its host to a hostname that the gateway's access control denies. |
| `503 Service Unavailable` with the error code `905008`, the same message, and an `x-error-id` header | The `targetUpstream` parameter names a templated Backend, and the request has no valid key for it. |
| `503 Service Unavailable` with the error code `905008`, the same message, and an `x-error-id` header | The `targetUpstream` parameter names a templated Backend, and the key expands its host to a hostname that the gateway's access control denies. |
| `503 Service Unavailable` with the error code `905008`, the same message, and an `x-error-id` header | The `targetUpstream` parameter or the API's upstream names neither an upstream definition of the API nor a Backend on the gateway. |
| `503 Service Unavailable` with the error code `905008`, the same message, and an `x-error-id` header | Someone deletes the Backend during the request. |
| `503 Service Unavailable` with the error code `905008`, the same message, and an `x-error-id` header | Someone changes the Backend's endpoints, weights, base path, TLS settings, or timeout between the policy's check against `availableBackends` and the routing of the request. |
| `503 Service Unavailable` without an error code | During a Backend update, the gateway's router and policy engine apply the change at different moments. A request can route to endpoints that the router doesn't hold. Send the request again. |
| `503 Service Unavailable` for a templated Backend | The host that the key expands to doesn't resolve, resolves only to addresses that the gateway's access control refuses, or doesn't fit in the full DNS cache. |
| `500 Internal Server Error` with the error code `905005` | The `backendExpression` parameter of the route doesn't compile. For more information, see [Limitations](#limitations). |
| `409 Conflict` on `DELETE /backends/{id}` | A deployed API names the Backend in `targetUpstream`, `upstream.main.ref`, or `upstream.sandbox.ref`. |

When the response has an `x-error-id` header, the body carries the same value in `error_id`, and the gateway logs the Backend name under that ID.

## Limitations

- When you deploy an API, the gateway checks `backendExpression` against the policy's parameter schema only. It compiles the expression when it loads the policy. An API with an expression that doesn't compile deploys successfully, and its routes return `500` until you fix the expression. Test expressions on a non-production gateway first.
- The API Control Plane doesn't create, show, or deploy Backends.
- Only a `RestApi` can name a Backend in its upstream.
- The `ap` CLI creates and updates Backends with `ap gateway apply`. To list, get, or delete Backends, use the management API.

## Related topics

- [Backend Management](../gateway-controller-management-api/backend-management.md): the management API reference for Backends.
- [Dynamic Endpoint](https://wso2.com/api-platform/policy-hub/policies/dynamic-endpoint): the policy that routes requests to Backends.
- [Remove Headers](https://wso2.com/api-platform/policy-hub/policies/remove-headers): the policy that keeps a routing header from reaching the backend.
- [Certificate Management](../gateway-controller-management-api/certificate-management.md): the management API reference for the certificates that a `tls` block names.
