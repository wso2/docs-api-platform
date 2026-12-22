---
title: "Global Backends"
description: "Define a backend once for the whole API Gateway and route API requests to it by name, as an API's upstream or with the Dynamic Endpoint policy."
canonical_url: https://wso2.com/api-platform/docs/api-gateway/next/backends/global-backends/
md_url: https://wso2.com/api-platform/docs/api-gateway/next/backends/global-backends.md
tags:
  - api-gateway
  - backends
  - routing
  - dynamic-endpoint
author: Choreo API Management Documentation Team
last_updated: 2026-12-22
content_type: "how-to"
---

# Global Backends

A *Backend* is a backend service that you define once for the whole gateway, instead of inside one API. Each Backend has a name, optional labels, and one or more endpoint URLs. A REST API can name a Backend as its upstream. APIs of most kinds can also route requests to a Backend with the [Dynamic Endpoint](https://wso2.com/api-platform/policy-hub/policies/dynamic-endpoint) policy. For the exceptions, see [Route to a fixed Backend](#route-to-a-fixed-backend).

APIs refer to Backends by name. You can add or change a Backend without editing or redeploying the APIs that route to it. To remove a Backend that a deployed API names as its upstream or in `targetUpstream`, first change and redeploy that API. Backends suit services that many APIs share, or that grow over time:

- A shared service that many APIs call.
- Regional deployments of the same service, each a Backend that APIs name.
- A pool of model or inference backends that several APIs use.

This guide is for platform teams and API developers who run API Gateway.

## How Backends work

- **Each Backend is its own upstream.** The gateway keeps a separate connection pool for each Backend. It spreads requests across the Backend's endpoints by weight, and applies the Backend's timeout and Transport Layer Security (TLS) settings.
- **APIs name a Backend as their upstream, or with the Dynamic Endpoint policy.** An API's `upstream.main.ref` or `upstream.sandbox.ref` field can name a Backend, and so can the policy's `targetUpstream` parameter.
- **The API's own upstream definitions come first.** If an API has an upstream definition with the same name as a Backend, the `upstream.main.ref` field and the `targetUpstream` parameter refer to the upstream definition. Creating a Backend never changes where that API sends its requests.
- **The Backend's base path replaces the API's.** The gateway removes the API context from the request path and puts the Backend's `basePath` in front of the rest. For example, with the context `/orders/v1.0` and the base path `/v1`, a request to `/orders/v1.0/items` reaches the Backend at `/v1/items`.
- **An API's upstream must name a Backend that exists.** The gateway refuses an API whose `upstream.main.ref` or `upstream.sandbox.ref` names neither one of its upstream definitions nor a Backend, as it refuses an unknown upstream definition.
- **A request that can't reach its named Backend fails.** If `targetUpstream` names a Backend that doesn't exist, or the Backend is deleted while a request is in flight, the request fails with an error. It doesn't fall back to the API's own upstream.
- **An API with one fixed upstream can't route to a Backend by policy.** A GraphQL API, and an Agent with no upstream definitions, always sends its requests to its own upstream. The gateway ignores `targetUpstream` on such an API.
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
| `metadata.labels` | No | Labels for organizing Backends, for example `team: orders`. Routing by name, through an upstream `ref` or `targetUpstream`, doesn't read them, but a custom policy can read them to choose a Backend. On Kubernetes, the labels of a `Backend` resource also select the gateway that the operator deploys it to. If several gateways match, the operator deploys the Backend to one of them. |
| `spec.displayName` | No | A human-readable name of up to 253 characters. |
| `spec.description` | No | A description of up to 1023 characters. |
| `spec.basePath` | No | The path that the gateway puts in front of each request it routes to the Backend. It must start with `/`, can't end with `/`, and can't contain `?`, `#`, or spaces. It's optional: omit it to forward the API-relative path, the part of the request path below the API context, as it is. |
| `spec.endpoints` | Yes | One or more endpoints. Each `url` has a scheme, a host, and an optional port, with no path, query string, or fragment. Put a path prefix in `basePath`. All endpoints of a Backend must use the same scheme, either `http` or `https`. |
| `spec.endpoints[].weight` | No | A relative weight from 0 to 100. An endpoint without a weight, or with a weight of `0`, counts as `1`. The gateway gives this weight to each address that its Domain Name System (DNS) lookup returns for the endpoint's host name: the name's IPv4 addresses, or its IPv6 addresses when it has none. It spreads requests across all of the Backend's addresses in proportion to their weights, so of two endpoints with the same weight, one whose name has two IPv4 addresses gets about twice the requests of one whose name has one. |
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

    The operator selects the gateway for a Backend in the same way as for a `RestApi`, through the `apiSelector` of the `APIGateway`. If a label change makes a different gateway select the Backend, the operator deploys the Backend to that gateway. The previous gateway keeps its copy.

    To move a Backend to another gateway, follow these steps:

    1. Delete the Backend while it still has its previous labels.
    2. Create the Backend with the labels that the other gateway selects.

    If a deployed API names the Backend as its upstream or in `targetUpstream`, the gateway refuses the delete until that API stops naming it.

    If you change the labels without these steps, remove the copy on the previous gateway with `DELETE /backends/{id}` on that gateway's management API. If the last deployment of a `Backend` resource failed, the operator doesn't act on a label change until the `spec` of the resource changes.

    A Backend's name applies to the whole gateway. `Backend` resources with the same name in different namespaces that reach the same gateway are one Backend on that gateway. Each apply overwrites that Backend, and deleting either resource deletes it. Keep one `Backend` resource for each name on a gateway.

If the definition is invalid, the gateway returns `400 Bad Request` with an `errors` array. Each error names the field at fault, for example `spec.endpoints[0].url` or `spec.basePath`. If a Backend with the same `metadata.name` exists, the gateway returns `409 Conflict`.

If the gateway restricts the destinations that artifacts can reach, it checks each endpoint URL in the same way as an API's upstream URLs. An endpoint that the gateway doesn't permit gets `400 Bad Request` naming the field. The gateway doesn't serve a stored Backend that it doesn't permit.

The Backends of one gateway must stay under 8 MiB of configuration together. If a create or update takes the total over that limit, the gateway returns `400 Bad Request` naming `spec`.

To create, update, or delete Backends, you need the `admin` role. With the `developer` role, you can read them.

## Step 3: Route an API to Backends

An API routes to Backends in two ways. The API's own upstream can name a Backend, so that the requests that use that upstream go there. Or the [Dynamic Endpoint](https://wso2.com/api-platform/policy-hub/policies/dynamic-endpoint) policy, attached to the API or to individual operations, names the Backend.

### Use a Backend as the API's upstream

To send an API's requests to one Backend without a policy, name the Backend in `upstream.main.ref`, or in `upstream.sandbox.ref` for the sandbox upstream. The Backend receives the requests that use that upstream, unless a policy routes them elsewhere. This example uses the `tenant-b` Backend from [Step 1](#step-1-define-a-backend):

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
      ref: tenant-b
  operations:
    - method: GET
      path: /orders
```

Save the definition as `orders-api.yaml` and deploy it in the same way as the Backend:

=== "CLI"

    ```bash
    ap gateway apply -f orders-api.yaml
    ```

=== "Management API"

    ```bash
    curl -X POST http://localhost:9090/api/management/v1/rest-apis \
      -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
      -H 'Content-Type: application/yaml' \
      --data-binary @orders-api.yaml
    ```

=== "Kubernetes"

    ```bash
    kubectl apply -f orders-api.yaml
    ```

A request to `/orders/v1.0/orders` goes to an endpoint of the `tenant-b` Backend, with the Backend's base path in front of `/orders`, for example `http://orders-tenant-b:9080/v1/orders`. When you update the Backend, the API uses the updated Backend without a redeploy.

- **The API's own upstream definitions come first.** The `ref` field names a Backend only when the API has no upstream definition of that name.
- **Create the Backend first.** If `ref` names neither an upstream definition of the API nor a Backend on the gateway, the gateway refuses the API with `400 Bad Request`, naming `spec.upstream.main.ref` or `spec.upstream.sandbox.ref`. Create the Backend, then deploy the API again. On Kubernetes, the operator sets the `RestApi`'s `Programmed` condition to `False` with the reason `BackendNotFound`. It deploys the `RestApi` again once a `Backend` resource of that name is programmed, so you can apply the two resources in either order. If you create the Backend with the management API or the CLI instead, the operator doesn't deploy the `RestApi` again until you change the `RestApi`.
- **A templated Backend can't serve as the upstream.** Its host needs a key that only a custom policy can supply. The API deploys with a `BACKEND_TEMPLATED` warning for the field in `status.warnings`. The requests that use that upstream get `503 Service Unavailable`, unless a custom policy routes them to the Backend with a valid key. Requests that use the API's other upstream aren't affected. For more information, see [Templated Backends (custom policies)](#templated-backends-custom-policies).
- **The API blocks deletion of the Backend.** While the API is deployed, the gateway refuses to delete the Backend with `409 Conflict`, and the response names the API and `spec.upstream.main.ref`.
- **A policy can still route elsewhere.** If the API also has the Dynamic Endpoint policy, the target that the policy chooses takes precedence. The Backend receives the requests that the policy leaves on the API's own upstream.

Only a `RestApi` can name a Backend in its upstream. In other kinds of API, the `ref` field names one of the API's own upstream definitions.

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

The policy routes to a Backend on a REST API, a Model Context Protocol (MCP) proxy, and a large language model (LLM) provider or proxy. It also routes to a Backend on an Agent that has upstream definitions. A GraphQL API, and an Agent with no upstream definitions, has one fixed upstream. On such an API, the gateway ignores `targetUpstream`, and the requests go to the API's own upstream.

When the response has an `x-error-id` header, the body also carries `error_id` with the same value. For more information, see [Errors](#errors).

### Templated Backends (custom policies)

A *templated Backend* reaches a family of hosts that differ by one part of their name, such as one host per environment. Its single endpoint has a placeholder in its host, such as `https://api-{env}.example.com`, and each request needs a key that fills the placeholder.

The built-in policies don't supply a key, so a request that the API's upstream or the Dynamic Endpoint policy routes to a templated Backend gets `503 Service Unavailable`. A custom policy, built with the gateway policy SDK, can compute the key for each request and route to the Backend with it.

A templated Backend follows these rules:

- You name the placeholder: a lowercase letter, then up to 31 lowercase letters, digits, or underscores, in braces, such as `{env}`, `{tenant}`, or `{region}`.
- A templated Backend has exactly one endpoint, with exactly one placeholder in the first label of the host and at least one fixed label after it. The gateway rejects any other template with `400 Bad Request`.
- The key must be one lowercase DNS label: letters, digits, and inner hyphens. The fixed text around the placeholder and the key together must fit in 63 characters, the limit of a DNS label, and the whole host in 253 characters. A request whose key makes the host longer gets `503 Service Unavailable`. Every host the Backend reaches therefore ends in the fixed domain of the template.
- If the gateway restricts the destinations that artifacts can reach, it checks the template when you save the Backend, and the host that each key expands to at request time. A refused request gets `503 Service Unavailable` and never reaches the host. The gateway never connects to an address that these rules refuse. When a later DNS refresh of a host returns only refused addresses, the gateway may keep using the host's earlier permitted address.
- The gateway keeps the resolved hosts of all templated Backends in one DNS cache. The `max_hosts` and `host_ttl_ms` settings under `[router.upstream.backend_dns_cache]` in the gateway configuration size it. An entry that no request has used for `host_ttl_ms` is removed at its next DNS refresh, not at exactly that time.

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

The create and update responses list non-fatal TLS findings in `status.warnings`:

- `TLS_VERIFY_HOSTNAME_DISABLED`: `verifyHostName` is `false`.
- `TLS_IDENTITY_EXPIRED`: the certificate of `identity` has expired.
- `TLS_NO_TRUST_SOURCE`: the endpoints use `https`, the Backend has no `trustedCAs`, and the gateway-wide trust bundle is empty. Requests to the Backend fail with `503` until you set `trustedCAs` or add a trusted certificate to the gateway.

You can't delete a certificate while a Backend's `tls` block names it.

## Manage a Backend

### Update a Backend

Edit the definition file and apply it again, for example with `ap gateway apply -f tenant-b.yaml`, or send it with `PUT /backends/{id}`. The `metadata.name` in the file must match the Backend ID. You don't redeploy the APIs that route to the Backend. The router and the policy engine each apply the change when they receive it. The gateway doesn't guarantee a completion time.

An update doesn't affect a request that the gateway has already sent to an endpoint. The gateway adds the updated endpoints, switches the policy engine to the updated Backend, and then removes the previous endpoints. It doesn't wait for the router or the policy engine to apply one step before it sends the next, so a request that the gateway is still matching or routing when the update takes effect can get `503 Service Unavailable`. For the causes, see [Errors](#errors). A request never combines one version's base path with another version's endpoints.

If an update gives the endpoint host a placeholder, the Backend becomes a templated Backend. The gateway doesn't refuse the update while deployed REST APIs use the Backend as their own upstream. The response carries a `BACKEND_TEMPLATED` warning in `status.warnings` for each such API. The requests that use that upstream get `503 Service Unavailable`, unless a custom policy routes them to the Backend with a valid key.

### Delete a Backend

Send a `DELETE` request with the Backend ID:

```bash
curl -X DELETE http://localhost:9090/api/management/v1/backends/tenant-b \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD"
```

While a deployed API names the Backend in `targetUpstream`, `upstream.main.ref`, or `upstream.sandbox.ref`, the gateway refuses the delete with `409 Conflict`. The response lists each API that names the Backend. For a `RestApi` or an Agent, the response also gives the field.

To delete a Backend that a deployed API names, follow these steps:

1. Remove the reference from the API and redeploy the API, or delete the API.
2. Delete the Backend.

An API with its own upstream definition of the same name doesn't block the delete, because that API never uses the Backend.

While the gateway can't read a deployed API, it also refuses the delete with `409 Conflict`. For example, a secret that the API's templates name no longer exists. The gateway then can't tell whether that API names the Backend. The response names the API. Fix or undeploy that API, and then delete the Backend.

On Kubernetes, a deleted `Backend` resource stays in the `Terminating` state while the gateway refuses the delete. The operator records the gateway's reason in the message of the resource's `Programmed` condition, and tries the delete again every 30 seconds. When the gateway accepts the delete, the operator removes the resource.

If the gateway can't pass the delete to its policy engine, the delete still succeeds and the gateway logs an error. Requests keep reaching the Backend until the gateway next sends the policy engine its Backend records: after another change to any Backend, or after a configuration update that changes the Backends the gateway serves.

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
| `400 Bad Request` when you deploy an API | The API's `upstream.main.ref` or `upstream.sandbox.ref` names neither an upstream definition of the API nor a Backend on the gateway. |
| `503 Service Unavailable` with the message `The request could not be processed.` and an `x-error-id` header | The API's upstream or the `targetUpstream` parameter names a templated Backend, and no policy supplies a valid key for it, or the key expands its host to a hostname that the gateway's access control denies. |
| `503 Service Unavailable` with the same message and an `x-error-id` header | The `targetUpstream` parameter names neither an upstream definition of the API nor a Backend on the gateway. |
| `503 Service Unavailable` with the same message and an `x-error-id` header | Someone deletes the Backend during the request. |
| `503 Service Unavailable` with the same message and an `x-error-id` header | An update changes the Backend's endpoints, weights, base path, TLS settings, or timeout while the gateway routes the request. Send the request again. |
| `503 Service Unavailable` with the same message and an `x-error-id` header | A custom policy names a Backend on an API with one fixed upstream: a GraphQL API, or an Agent with no upstream definitions. |
| `503 Service Unavailable` without an `x-error-id` header | During a Backend update, the gateway's router and policy engine apply the change at different moments. A request can route to endpoints that the router doesn't hold. Send the request again. |
| `503 Service Unavailable` for a templated Backend | The host that the key expands to doesn't resolve, resolves only to addresses that the gateway's access control refuses, or doesn't fit in the full DNS cache. |
| `400 Bad Request` naming `spec` when you create or update a Backend | The Backends of the gateway together would take more than 8 MiB of configuration. |
| `409 Conflict` on `DELETE /backends/{id}` | A deployed API names the Backend in `targetUpstream`, `upstream.main.ref`, or `upstream.sandbox.ref`. |
| `409 Conflict` on `DELETE /backends/{id}` | The gateway can't read a deployed API, so it can't tell whether that API names the Backend. |

When the response has an `x-error-id` header, the body carries the same value in `error_id`, and the gateway logs the Backend name under that ID. These responses carry no error code. A [fault policy](../policies/fault-policies.md) sees these failures with the fault code `905008`.

## Limitations

- The API Control Plane doesn't create, show, or deploy Backends.
- Only a `RestApi` can name a Backend in its upstream.
- The Dynamic Endpoint policy can't route the requests of a GraphQL API, or of an Agent with no upstream definitions, to a Backend.
- The `ap` CLI creates and updates Backends with `ap gateway apply`. To list, get, or delete Backends, use the management API.

## Related topics

- [Backend Management](../gateway-controller-management-api/backend-management.md): the management API reference for Backends.
- [Dynamic Endpoint](https://wso2.com/api-platform/policy-hub/policies/dynamic-endpoint): the policy that routes requests to Backends.
- [Certificate Management](../gateway-controller-management-api/certificate-management.md): the management API reference for the certificates that a `tls` block names.
