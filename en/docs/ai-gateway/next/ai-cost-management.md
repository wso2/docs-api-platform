---
title: "AI cost management"
description: "Cap LLM spend with budgets at the AI Gateway: block or count spend per day, week, or month, split it per caller, and read what was spent."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/ai-cost-management/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/ai-cost-management.md
tags:
  - ai-gateway
  - cost
  - budget
  - spend
  - llm-provider
  - redis
  - kubernetes
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-14
content_type: "how-to"
---

# AI cost management

A *budget* is a spend limit on LLM traffic, in US dollars, for a day, a week, or a month. The gateway adds up what each LLM response costs and refuses further requests once a budget is used up. This page shows you how to turn budgets on, create and change them, and see what was spent.

Every budget operation, including reading budgets, needs the `admin` role. Budgets are separate from the cost policies in [Cost control and budgets](cost-control-and-budgets.md). You attach no policy. The gateway checks budgets on every LLM provider and on every LLM proxy that uses a single provider.

## Before you start

- Deploy the gateway and an [LLM provider](../../glossary.md) named `openai-provider`, as in the [Quick start guide](quick-start-guide.md). A budget can name only a provider that is deployed.
- Set `ADMIN_USERNAME` and `ADMIN_PASSWORD` to the management API credentials. The examples send requests to `http://localhost:9090/api/management/v1`.
- The gateway prices each response from the pricing file that `[policy_configurations.llm_cost_v1]` points to.
- On PostgreSQL or SQL Server, apply the storage migration for your release before you turn budgets on. See [Database setup](setup-and-deployment/database-setup.md). SQLite upgrades itself.

## Turn on budgets

Budgets are off by default. Add the following to `configs/config.toml`, then restart the gateway:

```toml
[ai_cost.budgets]
enabled = true
```

With the Helm chart, set `gateway.config.ai_cost.budgets.enabled` to `true`.

While budgets are off, the budget endpoints answer `404` with the message "Budgets are not enabled".

A second switch, `[ai_cost.tracking]`, reports what all LLM traffic costs to a control plane. Budgets don't need it.

## Create a budget that blocks

The following budget lets all traffic to `openai-provider` spend $100 a day. It refuses requests once $90 is spent.

```bash
curl -s -X POST http://localhost:9090/api/management/v1/budgets \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  -H "Content-Type: application/yaml" \
  --data-binary @- <<'EOF'
apiVersion: gateway.choreolabs.com/v1
kind: Budget
metadata:
  name: openai-daily
spec:
  limit:
    amount: "100.00"
    period: day
    action: block
    blockAt: 90
  filters:
    - type: llmProvider
      id: openai-provider
EOF
```

A successful request returns `201` with the budget and a `status` that holds the spend of the current period. The budget applies within a few seconds, with no redeployment.

- `amount` is a positive number with up to two decimal places, written as text.
- `period` is `day`, `week` (starting on Monday), or `month`, in Coordinated Universal Time (UTC).
- `blockAt` is the percentage of the amount at which the gateway refuses requests. The default is 100.
- Without `filters`, the budget counts all LLM traffic through the gateway.

## Give each caller its own limit

Use `splitBy` to give every value its own allowance. The following budget lets each API key spend $5 a day.

```bash
curl -s -X POST http://localhost:9090/api/management/v1/budgets \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  -H "Content-Type: application/yaml" \
  --data-binary @- <<'EOF'
apiVersion: gateway.choreolabs.com/v1
kind: Budget
metadata:
  name: per-key-daily
spec:
  limit:
    amount: "5.00"
    period: day
    action: block
    splitBy:
      type: apiKey
  filters:
    - type: llmProvider
      id: openai-provider
EOF
```

You can split by one of these types:

- `llmProvider`
- `apiKey`
- `project`
- `agent`
- `environment`
- `attribute`, a Common Expression Language (CEL) expression over the request, such as a token claim or a header

A request that has no value to split by isn't counted by that budget. In the previous example, a request without an API key isn't counted.

The gateway knows `project`, `agent`, and `environment` only for an agent's LLM proxy, from annotations that a control plane sets on it.

A split by an expression keeps counters for at most 100,000 different values in a period in each gateway runtime. The gateway counts the spend of any further values together. If the expression returns a list, one request counts against at most 64 of its values.

## Count spend without blocking

With `action: allow`, a budget counts spend and never refuses a request. Use `exemptions` to leave matching traffic out of a budget. The following budget counts everything a team spends in a month, except requests that platform engineers send.

```bash
curl -s -X POST http://localhost:9090/api/management/v1/budgets \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  -H "Content-Type: application/yaml" \
  --data-binary @- <<'EOF'
apiVersion: gateway.choreolabs.com/v1
kind: Budget
metadata:
  name: research-monthly
spec:
  limit:
    amount: "500.00"
    period: month
    action: allow
  filters:
    - type: attribute
      expression: "'x-team' in request.Headers && request.Headers['x-team'][0] == 'research'"
  exemptions:
    - type: attribute
      expression: "'x-role' in request.Headers && request.Headers['x-role'][0] == 'platform'"
EOF
```

Filters of different types must all match. Several filters of one type are alternatives, except `attribute` filters, which must all hold.

A header is only as trustworthy as the caller that sets it. In a split by a header, a caller can send a different value with each request, and each value gets its own allowance. To enforce a limit, use a token claim or an API key.

## What a caller gets at the limit

When a budget with `action: block` is used up, the gateway answers `429` without calling the provider.

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 49192
x-should-retry: false

{
  "error": {
    "message": "Budget used up. Retry after budget(s) resets.",
    "type": "insufficient_quota",
    "param": null,
    "code": "900806",
    "budgets": [
      {"budget": "openai-daily", "limit": "100.00", "period": "day", "resetsAt": "2026-12-09T00:00:00Z"}
    ]
  }
}
```

The body has the error shape that OpenAI uses. The `type` value `insufficient_quota` marks a used-up spending limit, not a rate limit. The `budgets` list names every budget that is used up.

`Retry-After` is the number of seconds until the budget resets. That can be hours or days. The `x-should-retry: false` header tells LLM client libraries, such as the OpenAI and Anthropic ones, to return the error at once instead of waiting and retrying. A client that you write should do the same.

The gateway adds cost when a response ends, so requests already in progress can take spend past the limit. It neither charges nor counts a response with status 400 or above. If the gateway can't calculate a request's cost, it charges $0 and counts the request as unpriced. A request that ends before its response does, for example when the caller disconnects, also counts as unpriced.

## See what was spent

To read the spend of one budget in its current period, send the following request:

```bash
curl -s http://localhost:9090/api/management/v1/budgets/per-key-daily/usage \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD"
```

The response lists `spent` and `unpricedRequests` for each value of `splitBy`. Use the `limit` and `offset` query parameters to page through them.

To list every budget with its total spend, send the following request:

```bash
curl -s http://localhost:9090/api/management/v1/budgets \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD"
```

## Change or turn off a budget

To change a budget, send the whole budget again with `PUT`. You can change the amount, `action`, `blockAt`, exemptions, labels, and `status`. The name, `period`, `splitBy`, and filters can't change. To change those, delete the budget and create another.

The following request raises the limit to $150 and turns the budget off.

```bash
curl -s -X PUT http://localhost:9090/api/management/v1/budgets/openai-daily \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD" \
  -H "Content-Type: application/yaml" \
  --data-binary @- <<'EOF'
apiVersion: gateway.choreolabs.com/v1
kind: Budget
metadata:
  name: openai-daily
spec:
  status: inactive
  limit:
    amount: "150.00"
    period: day
    action: block
    blockAt: 90
  filters:
    - type: llmProvider
      id: openai-provider
EOF
```

An `inactive` budget stays stored and matches no traffic. A control plane can create budgets too. Those budgets are read-only on the gateway, and changing one returns `409`.

## Delete a budget

```bash
curl -s -X DELETE http://localhost:9090/api/management/v1/budgets/openai-daily \
  -u "$ADMIN_USERNAME:$ADMIN_PASSWORD"
```

The gateway counts spend under the budget's name. If you create a budget with the same name in the same period, it continues from what was spent. To start from zero, use another name or set a different `spec.budgetKey`.

## Share spend through Redis

Without Redis, the gateway controller holds spend in memory. Gateways don't share it, and a restart loses it. Outside a first try-out, use Redis (or a compatible store such as Valkey). Use the same one for every gateway of an organization, with persistence on and eviction off.

```toml
[redis]
enabled = true
address = "redis.example.internal:6379"
password = '{{ env "APIP_GW_REDIS_PASSWORD" "" }}'
```

With the Helm chart, set `gateway.config.redis.enabled` and `gateway.config.redis.address`. Provide the password as a Secret in `gateway.controller.redis.passwordSecretRef`. If several organizations share one Redis, give each its own `key_prefix`.

To connect to Redis over TLS, add a `[redis.tls]` table:

```toml
[redis.tls]
enabled = true
ca_file = "/etc/gateway/redis/ca.pem"
```

Set `ca_file` if a private certificate authority signs the Redis certificate. If `ca_file` is empty, the gateway uses the system trust store. To check a name other than the host in `address`, set `server_name`. For mutual Transport Layer Security (mTLS), set both `cert_file` and `key_file`.

The gateway controller and the gateway runtime both read these files. With the Helm chart, set `gateway.config.redis.tls`, and mount the files at the same path in both pods.

## Manage budgets with the `ap` CLI

You can also manage budgets with the [`ap` command-line interface](../../tools/cli/quick-start-guide.md). After you add your gateway to the CLI, save a budget in a YAML file. The following command creates that budget, or updates it if the name exists:

```bash
ap gateway apply --file openai-daily.yaml
```

The following commands list the budgets, show one budget, read the spend of a budget, and delete a budget:

```bash
ap gateway budget list
ap gateway budget get --id openai-daily
ap gateway budget usage --id per-key-daily
ap gateway budget delete --id openai-daily
```

The output of `ap gateway budget get` has no `status` block, so you can edit the output and apply it again.

## Manage budgets on Kubernetes

On Kubernetes, create a budget as a `Budget` resource instead of calling the management API. The gateway operator sends each resource to a gateway whose `APIGateway` resource accepts the budget's namespace in `apiSelector`.

```yaml
apiVersion: gateway.choreolabs.com/v1
kind: Budget
metadata:
  name: openai-daily
spec:
  limit:
    amount: "100.00"
    period: day
    action: block
    blockAt: 90
  filters:
    - type: llmProvider
      id: openai-provider
```

Apply it with `kubectl apply -f`. To check the result, read the `Programmed` condition in the resource's `status`.

- The default `apiSelector.scope`, `Cluster`, accepts every namespace. If several teams share a gateway, set the scope to `Namespaced` and list the allowed namespaces in `apiSelector.namespaces`.
- Deploy the LLM provider before you apply the `Budget`. If the provider isn't deployed, the gateway refuses the budget and the status shows why. The operator doesn't retry until you change the resource.
- Deleting the resource removes the budget from the gateway.
- Helm installs custom resource definitions only on first install. To add the `Budget` definition to an operator that is already installed, apply the file from the chart's `crds` folder with `kubectl apply -f`.

## Related topics

- [Cost control and budgets](cost-control-and-budgets.md) — price calls and cap spend by attaching cost policies.
- [Token based rate limiting](token-based-rate-limiting.md) — cap consumption by tokens or requests rather than by spend.
- [Database setup](setup-and-deployment/database-setup.md) — prepare PostgreSQL or SQL Server for the gateway.
- [Audit logs](logging-and-tracing/audit-logs.md) — record who created, changed, or deleted a budget.
