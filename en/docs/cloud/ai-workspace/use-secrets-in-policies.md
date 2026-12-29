---
title: "Use secrets in policies"
description: "Add a secret to your self-hosted gateway and reference it in a policy, so passwords and keys never appear in the policy configuration."
canonical_url: https://wso2.com/api-platform/docs/cloud/ai-workspace/use-secrets-in-policies/
md_url: https://wso2.com/api-platform/docs/cloud/ai-workspace/use-secrets-in-policies.md
tags:
  - cloud
  - ai-workspace
  - self-hosted
  - policies
  - secrets
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-29
content_type: "how-to"
---

# Use secrets in policies

Some policies need a password, key, or token. Don't enter these values directly in the policy. Add the value to your gateway as a secret, then reference the secret in the policy:

{% raw %}
```text
{{ secret "key" }}
```
{% endraw %}

Replace `key` with the name of your secret.

You can use a secret in any policy or guardrail that you attach to a large language model (LLM) provider, App LLM proxy, Model Context Protocol (MCP) proxy, or agent proxy. The same steps apply to policies on API proxies that you deploy to a [self-hosted gateway](../api-platform-gateway/manage-policies.md).

This guide uses the Basic Auth policy as an example.

## Prerequisites

- A running [AI Gateway](ai-gateways/setting-up.md), version 1.1.0 or later.
- Network access to the gateway's management API, which listens on port `9090` by default.
- The username and password of a gateway user with the `admin` role.

## Step 1: Add the secret to your gateway

Send a `POST` request to the gateway's management API. The following example adds a secret named `basic-auth-password`. Select the tab for your gateway version:

=== "1.2.0"
    ```bash
    curl -X POST http://localhost:9090/api/management/v1/secrets \
      -u <username>:<password> \
      -H 'Content-Type: application/json' \
      -d '{
        "apiVersion": "gateway.api-platform.wso2.com/v1",
        "kind": "Secret",
        "metadata": {
          "name": "basic-auth-password"
        },
        "spec": {
          "displayName": "Basic Auth password",
          "value": "<your-secret-value>"
        }
      }'
    ```

=== "1.1.0"
    ```bash
    curl -X POST http://localhost:9090/api/management/v0.9/secrets \
      -u <username>:<password> \
      -H 'Content-Type: application/json' \
      -d '{
        "apiVersion": "gateway.api-platform.wso2.com/v1alpha1",
        "kind": "Secret",
        "metadata": {
          "name": "basic-auth-password"
        },
        "spec": {
          "displayName": "Basic Auth password",
          "value": "<your-secret-value>"
        }
      }'
    ```

Replace the following placeholders:

- `<username>` and `<password>`: the credentials of the gateway user.
- `<your-secret-value>`: the password, key, or token to store.

If the gateway doesn't run on your machine, replace `localhost:9090` with the address of its management API.

!!! important "Add the secret to every gateway"
    Each gateway keeps its own secrets. If you deploy to more than one gateway, add a secret with the same name to each one. The values can differ, for example between development and production.

## Step 2: Reference the secret in a policy

1. In AI Workspace, open the provider or proxy, and go to its **Guardrails & Policies** tab. For an MCP proxy, go to the **Policies** tab.
2. Add a policy, and select **Basic Auth**. If the policy isn't listed, clear the **Categories** selection.
3. In the **username** field, enter the username that clients send.
4. In the **password** field, enter the reference to your secret:

    {% raw %}
    ```text
    {{ secret "basic-auth-password" }}
    ```
    {% endraw %}

    The policy form looks like this:

    ![Basic Auth policy form with a username and, in the password field, a reference to the basic-auth-password secret](../../assets/img/ai-gateway/ai-workspace/policies/basic-auth-policy-with-secret-reference.png)

5. Add the policy, and save your changes.

Use the secret name exactly as you entered it in Step 1.

## Step 3: Deploy the change

Deploy the provider or proxy to your gateway. Requests that go through the policy then use the value of your secret.

If the deployment fails, check that the secret exists on that gateway and that its name matches the reference.

## Change a secret

To change the value of a secret, follow these steps:

1. Send a `PUT` request to `/secrets/<name>` on the gateway's management API. Use the same request body as in Step 1, with the changed value.
2. Deploy each provider or proxy that uses the secret again, so the gateway applies the value.

You don't need to edit the policy, because the reference stays the same.

## Related topics

- Management API reference for secrets: [version 1.2.0](../../ai-gateway/1.2.0/reference/management-api/secrets-management.md) and [version 1.1.0](../../api-gateway/1.1.0/gateway-controller-management-api/secrets-management.md)
- [Policies overview](policies/overview.md)
- [Add and manage policies on the self-hosted gateway](../api-platform-gateway/manage-policies.md)
