---
title: "Audit Logging"
description: "Record who changed what through a self-hosted gateway's management API, and send the records to your log pipeline."
---

Audit logging records the changes made through a self-hosted gateway's management API, such as deploying a [gateway discovered API](../self-hosted-gateways/gateway-discovered-apis.md). Each record shows who made the change, what changed, when, and whether the change was applied. The gateway sends every record to your log pipeline.

Changes that the API Control Plane sends to the gateway, such as deploying an API from the console, aren't recorded by the gateway.

:::info
Audit logging is available from gateway **update level 1.2.0.13** onwards. Update levels are available with a WSO2 subscription. The public `1.2.0` images that the [setting up guide](../self-hosted-gateways/setting-up.md) installs don't include it.
:::

## Enable audit logging

### Docker Compose

Add the following to `configs/config.toml` in the gateway folder:

```toml
[controller.audit]
enabled = true
outputs = ["stdout"]
```

Then recreate the gateway controller:

```bash
docker compose up -d --force-recreate gateway-controller
```

### Kubernetes (Helm)

The gateway chart has no values for audit logging, so add the settings as TOML in `gateway.config_toml`. The chart copies this value into the gateway's `config.toml` as it is.

```yaml
gateway:
  config_toml: |
    [controller.audit]
    enabled = true
    outputs = ["stdout"]
```

Then run `helm upgrade` with your values file, as shown in [Upgrade and Uninstall](../self-hosted-gateways/setting-up.md#upgrade-and-uninstall). If you installed with `--set` flags, put those settings in the values file too, because `helm upgrade -f` doesn't keep them.

From now on, each change made through the management API appears as a JSON line in the gateway controller's log.

## Configuration

Set these parameters under `[controller.audit]`.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `enabled` | `false` | Records changes made through the management API. |
| `outputs` | `[]` | Where to send each record. Set at least one when `enabled` is `true`. Use any of these:<br />`"stdout"`: the gateway controller's container log<br />`"file"`: a log file. See [Send records to a file](#send-records-to-a-file).<br />`"http"`: your log receiver. See [Send records to a log receiver](#send-records-to-a-log-receiver). |
| `mask_sensitive_fields` | `false` | Shows `****` in place of the user in the outputs. |

Audit logging never blocks a change. If a record can't be sent, the change still goes ahead and the gateway controller logs an error.

## What is recorded

A record is written for each change made through the management API:

| Resource | `resourceType` | Actions |
|----------|----------------|---------|
| REST APIs | `rest_api` | `CREATE`, `UPDATE`, `DELETE` |
| API keys | `api_key` | `CREATE`, `UPDATE`, `REVOKE` |
| Subscriptions | `subscription` | `CREATE`, `UPDATE`, `DELETE` |
| Subscription plans | `subscription_plan` | `CREATE`, `UPDATE`, `DELETE` |
| Certificates | `certificate` | `CREATE`, `UPDATE`, `DELETE` |
| MCP proxies | `mcp_proxy` | `CREATE`, `UPDATE`, `DELETE` |
| LLM providers | `llm_provider` | `CREATE`, `UPDATE`, `DELETE` |
| LLM proxies | `llm_proxy` | `CREATE`, `UPDATE`, `DELETE` |
| LLM provider templates | `llm_provider_template` | `CREATE`, `UPDATE`, `DELETE` |

Viewing a resource isn't recorded.

## The audit record

Each output receives one JSON line per change:

```json
{
  "time": "2026-11-05T06:46:57.126787Z",
  "logType": "audit",
  "id": "18d3226b-7f3b-4a19-836c-273382b8c253",
  "gatewayId": "platform-gateway-id",
  "correlationId": "7841bfa3-c792-49d5-b3a4-11c01eaa5940",
  "action": "CREATE",
  "resourceType": "rest_api",
  "resourceId": "01a1aa75-eb65-7c5d-9a1e-3f0c2b7d8e41",
  "resourceName": "weather-api-v1.0",
  "outcome": "succeeded",
  "performedBy": "admin"
}
```

| Field | Description |
|-------|-------------|
| `time` | When the change was made, in UTC. |
| `logType` | Always `"audit"`. Use it to route audit lines separately from other log lines. |
| `id` | Unique ID of the record. |
| `gatewayId` | The gateway where the change was made. |
| `correlationId` | The request's correlation ID. If the client sent an `X-Correlation-ID` header, this is its value. |
| `action` | What was done. See [What is recorded](#what-is-recorded). |
| `resourceType` | The kind of resource that changed. |
| `resourceId` | The ID of the resource. |
| `resourceName` | The name of the resource. Empty for subscriptions and for deleted subscription plans. |
| `outcome` | `succeeded`, or `failed` if the gateway accepted the change but couldn't save it. |
| `performedBy` | The user who made the change. |

## Send records to a file

```toml
[controller.audit]
enabled = true
outputs = ["file"]

[controller.audit.file]
path = "/app/data/logs/audit.log"
max_size_mb = 100
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `path` | — | **Required.** Absolute path of the log file. |
| `max_size_mb` | `100` | When the file reaches this size, the gateway renames it to `<path>.1` and starts a new file. |

`/app/data` is the gateway controller's data volume, which also holds the gateway database. On Kubernetes, the chart mounts no other writable volume for the file, so use the `stdout` or `http` output there unless you mount your own.

If you run more than one gateway controller replica, give each replica its own file.

## Send records to a log receiver

The gateway sends records in batches, as newline-delimited JSON, and retries batches that fail. This format works as it is with Splunk HTTP Event Collector (HEC) on its `/services/collector/raw` endpoint and with Vector. For the Fluent Bit HTTP input, set `content_type` to `"application/json"`.

Don't write a credential into `config.toml`. Reference an environment variable with a `{{ env "NAME" "" }}` token instead. Include the empty default (`""`): the gateway runtime reads the same `config.toml` and doesn't start if a token without a default can't be resolved. For the same reason, don't use `{{ file }}` tokens here.

With Docker Compose, add the variable to `api-platform.env`, then recreate the gateway controller. If you run `setup.sh --force` later, add the variable again, because the script rewrites this file.

```bash
echo 'APIP_GW_AUDIT_HTTP_TOKEN=<token>' >> api-platform.env
docker compose up -d --force-recreate gateway-controller
```

With a bearer token:

```toml
[controller.audit]
enabled = true
outputs = ["http"]

[controller.audit.http]
endpoint = "https://logs.example.com/ingest"

[controller.audit.http.auth]
type = "bearer"

[controller.audit.http.auth.bearer]
token = '{{ env "APIP_GW_AUDIT_HTTP_TOKEN" "" }}'
```

With Splunk HEC, put the whole header value in the variable, for example `APIP_GW_AUDIT_HEC_AUTH=Splunk <token>`:

```toml
[controller.audit]
enabled = true
outputs = ["http"]

[controller.audit.http]
endpoint = "https://splunk.example.com:8088/services/collector/raw?sourcetype=wso2:gateway:audit"

[controller.audit.http.auth]
type = "header"

[controller.audit.http.auth.header]
name = "Authorization"
value = '{{ env "APIP_GW_AUDIT_HEC_AUTH" "" }}'
```

| Parameter | Description |
|-----------|-------------|
| `endpoint` | **Required.** The receiver's URL. It must use `https://` unless you set `allow_insecure_transport`. |
| `auth.type` | One of these:<br />`"none"`: no authentication. This is the default.<br />`"bearer"`: set `auth.bearer.token`.<br />`"basic"`: set `auth.basic.username` and `auth.basic.password`.<br />`"header"`: set `auth.header.name` and `auth.header.value`. |
| `content_type` | The `Content-Type` header sent with each batch. The default is `"application/x-ndjson"`. |
| `tls.ca_file` | A CA certificate (PEM) to verify the receiver. Leave it out to use the system's trusted CAs. |
| `tls.cert_file`, `tls.key_file` | The client certificate and key (PEM), if the receiver requires mutual TLS. |
| `allow_insecure_transport` | Set it to `true` to allow a plain `http://` endpoint. Use it only for a collector on a trusted network. |

### On Kubernetes

Store the receiver's credential in a `Secret`:

```bash
kubectl create secret generic audit-http-token -n api-gateway --from-literal=token=<token>
```

Then pass the `Secret` to the gateway controller as an environment variable, and reference the variable with an `{{ env }}` token:

```yaml
gateway:
  controller:
    deployment:
      extraEnv:
        - name: APIP_GW_AUDIT_HTTP_TOKEN
          valueFrom:
            secretKeyRef:
              name: audit-http-token
              key: token
  config_toml: |
    [controller.audit]
    enabled = true
    outputs = ["stdout", "http"]

    [controller.audit.http]
    endpoint = "https://logs.example.com/ingest"

    [controller.audit.http.auth]
    type = "bearer"

    [controller.audit.http.auth.bearer]
    token = '{{ env "APIP_GW_AUDIT_HTTP_TOKEN" "" }}'
```

The chart stores `config_toml` in a ConfigMap, so never write a credential in it as a literal value.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| No records at all. | Check that `enabled` is `true`, and that the gateway runs update level 1.2.0.13 or later. Changes that the API Control Plane sends to the gateway aren't recorded. |
| The gateway controller doesn't start after you change the audit configuration. | The startup error names the setting to fix, such as a missing `file.path`, `endpoint`, or credential. |
| The gateway runtime doesn't start: `config interpolation failed`. | Add an empty default to the credential token: `{{ env "NAME" "" }}`. |
| Records don't reach the log receiver. | Look for `Failed to deliver audit records` in the gateway controller log. The message includes the reason, such as the HTTP status. |
