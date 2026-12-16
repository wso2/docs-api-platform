---
title: "Platform API"
description: "Overview of the Choreo API Management Platform API for managing AI & Agent Control Plane gateways, LLM providers, proxies, applications, and secrets."
canonical_url: https://wso2.com/api-platform/docs/ai-workspace/next/platform-api/overview/
md_url: https://wso2.com/api-platform/docs/ai-workspace/next/platform-api/overview.md
tags:
  - ai-workspace
  - platform-api
author: Choreo AI & Agent Management Documentation Team
last_updated: 2026-08-07
content_type: "overview"
---

# Platform API v0.9.0

This document specifies a **RESTful API** for Choreo **API Management** - **Platform API**.

## Authentication

Most API endpoints require a Bearer JWT token in the `Authorization` header. Tokens are
validated against a configured Identity Provider (IDP) using JWKS-based signature
verification.

**Required claim**: `organization` — UUID of the caller's organization. All operations are
automatically scoped to this organization.

**Supported signing algorithms**: RS256, RS384, RS512 (RSA) and ES256, ES384, ES512 (ECDSA).
Works with any standards-compliant IDP (Keycloak, Azure AD, Okta, Auth0, Choreo IS, etc.).

## Scope-Based Access Control

Authorization is enforced via OAuth2 scopes carried in the JWT. Both read (GET) and write
operations require specific scopes declared in the `security` field of each operation.

Base URLs:
* <a href="https://localhost:9243/api/v0.9">https://localhost:9243/api/v0.9</a>
* <a href="https://api.platform.com/api/v0.9">https://api.platform.com/api/v0.9</a>

License: <a href="https://www.apache.org/licenses/LICENSE-2.0.html">Apache 2.0</a>

## Table of Contents

### [Authentication](authentication.md)

- [Overview](authentication.md#overview)
- [Authentication Modes](authentication.md#authentication-modes)
- [Required Claims](authentication.md#required-claims)
- [Authorization](authentication.md#authorization)
- [Error Responses](authentication.md#error-responses)
- [Troubleshooting](authentication.md#troubleshooting)
- [Scope Reference](authentication.md#scope-reference)

### [Projects](projects.md)

- [Create a new project](projects.md#create-a-new-project)
- [Get all projects for current user's organization](projects.md#get-all-projects-for-current-users-organization)
- [Get project by ID](projects.md#get-project-by-id)
- [Update project](projects.md#update-project)
- [Delete project](projects.md#delete-project)

### [Applications](applications.md)

- [Create a new application](applications.md#create-a-new-application)
- [Get applications for current user's organization](applications.md#get-applications-for-current-users-organization)
- [Get application by handle](applications.md#get-application-by-handle)
- [Update application](applications.md#update-application)
- [Delete application](applications.md#delete-application)
- [List application API key mappings](applications.md#list-application-api-key-mappings)
- [Add application API key mappings](applications.md#add-application-api-key-mappings)
- [Remove application API key mapping](applications.md#remove-application-api-key-mapping)
- [List application associations](applications.md#list-application-associations)
- [Add application associations](applications.md#add-application-associations)
- [Remove application association](applications.md#remove-application-association)
- [List application API key mappings for an association](applications.md#list-application-api-key-mappings-for-an-association)

### [Gateways](gateways.md)

- [Register a new gateway](gateways.md#register-a-new-gateway)
- [List all gateways](gateways.md#list-all-gateways)
- [Get gateway by ID](gateways.md#get-gateway-by-id)
- [Update gateway](gateways.md#update-gateway)
- [Delete gateway](gateways.md#delete-gateway)
- [Get gateway policy manifest](gateways.md#get-gateway-policy-manifest)

### [Gateway Tokens](gateway-tokens.md)

- [List active gateway tokens](gateway-tokens.md#list-active-gateway-tokens)
- [Rotate gateway token](gateway-tokens.md#rotate-gateway-token)
- [Revoke gateway token](gateway-tokens.md#revoke-gateway-token)

### [Gateway Policies](gateway-policies.md)

- [Get synced custom policies for the current organization](gateway-policies.md#get-synced-custom-policies-for-the-current-organization)
- [Sync a custom policy from the gateway manifest](gateway-policies.md#sync-a-custom-policy-from-the-gateway-manifest)
- [Get a specific custom policy version](gateway-policies.md#get-a-specific-custom-policy-version)
- [Delete a specific custom policy version](gateway-policies.md#delete-a-specific-custom-policy-version)

### [LLM Providers](llm-providers.md)

- [Create a new LLM provider](llm-providers.md#create-a-new-llm-provider)
- [List all LLM providers](llm-providers.md#list-all-llm-providers)
- [Get LLM provider by identifier](llm-providers.md#get-llm-provider-by-identifier)
- [Update an existing LLM provider](llm-providers.md#update-an-existing-llm-provider)
- [Delete an LLM provider](llm-providers.md#delete-an-llm-provider)
- [List LLM proxies by provider](llm-providers.md#list-llm-proxies-by-provider)
- [Create a new API key for an LLM provider](llm-providers.md#create-a-new-api-key-for-an-llm-provider)
- [List API keys for an LLM provider](llm-providers.md#list-api-keys-for-an-llm-provider)
- [Delete an API key for an LLM provider](llm-providers.md#delete-an-api-key-for-an-llm-provider)

### [LLM Proxies](llm-proxies.md)

- [Create a new LLM proxy](llm-proxies.md#create-a-new-llm-proxy)
- [List all LLM proxies](llm-proxies.md#list-all-llm-proxies)
- [Get LLM proxy by unique identifier](llm-proxies.md#get-llm-proxy-by-unique-identifier)
- [Update an existing LLM proxy](llm-proxies.md#update-an-existing-llm-proxy)
- [Delete an LLM proxy](llm-proxies.md#delete-an-llm-proxy)
- [Create a new API key for an LLM proxy](llm-proxies.md#create-a-new-api-key-for-an-llm-proxy)
- [List API keys for an LLM proxy](llm-proxies.md#list-api-keys-for-an-llm-proxy)
- [Delete an API key for an LLM proxy](llm-proxies.md#delete-an-api-key-for-an-llm-proxy)

### [LLM Provider Templates](llm-provider-templates.md)

- [Create a new LLM provider template family](llm-provider-templates.md#create-a-new-llm-provider-template-family)
- [List templates, list a family's versions, or get a single version](llm-provider-templates.md#list-templates-list-a-familys-versions-or-get-a-single-version)
- [Create a new version by copying an existing one](llm-provider-templates.md#create-a-new-version-by-copying-an-existing-one)
- [Get LLM provider template by id](llm-provider-templates.md#get-llm-provider-template-by-id)
- [Update an existing LLM provider template](llm-provider-templates.md#update-an-existing-llm-provider-template)
- [Enable or disable a template version](llm-provider-templates.md#enable-or-disable-a-template-version)
- [Delete a template version](llm-provider-templates.md#delete-a-template-version)

### [LLM Provider Deployments](llm-provider-deployments.md)

- [Create and deploy a new LLM provider deployment](llm-provider-deployments.md#create-and-deploy-a-new-llm-provider-deployment)
- [Get deployments for an LLM provider](llm-provider-deployments.md#get-deployments-for-an-llm-provider)
- [Get LLM provider deployment by ID](llm-provider-deployments.md#get-llm-provider-deployment-by-id)
- [Delete LLM provider deployment](llm-provider-deployments.md#delete-llm-provider-deployment)
- [Undeploy LLM provider deployment from gateway](llm-provider-deployments.md#undeploy-llm-provider-deployment-from-gateway)
- [Restore a previous LLM provider deployment](llm-provider-deployments.md#restore-a-previous-llm-provider-deployment)

### [LLM Proxy Deployments](llm-proxy-deployments.md)

- [Create and deploy a new LLM proxy deployment](llm-proxy-deployments.md#create-and-deploy-a-new-llm-proxy-deployment)
- [Get deployments for an LLM proxy](llm-proxy-deployments.md#get-deployments-for-an-llm-proxy)
- [Get LLM proxy deployment by ID](llm-proxy-deployments.md#get-llm-proxy-deployment-by-id)
- [Delete LLM proxy deployment](llm-proxy-deployments.md#delete-llm-proxy-deployment)
- [Undeploy LLM proxy deployment from gateway](llm-proxy-deployments.md#undeploy-llm-proxy-deployment-from-gateway)
- [Restore a previous LLM proxy deployment](llm-proxy-deployments.md#restore-a-previous-llm-proxy-deployment)

### [API Keys](api-keys.md)

- [List API keys for the current user, or for all users with `ap:api_key:all:manage`](api-keys.md#list-api-keys-for-the-current-user-or-for-all-users-with-apapikeyallmanage)

### [MCP Proxies](mcp-proxies.md)

- [Create a new MCP proxy](mcp-proxies.md#create-a-new-mcp-proxy)
- [List all MCP proxies](mcp-proxies.md#list-all-mcp-proxies)
- [Get MCP proxy by unique identifier](mcp-proxies.md#get-mcp-proxy-by-unique-identifier)
- [Update an existing MCP proxy](mcp-proxies.md#update-an-existing-mcp-proxy)
- [Delete an MCP proxy](mcp-proxies.md#delete-an-mcp-proxy)
- [Fetch server info from MCP proxy backend services](mcp-proxies.md#fetch-server-info-from-mcp-proxy-backend-services)

### [MCP Proxy Deployments](mcp-proxy-deployments.md)

- [Create and deploy a new deployment for MCP proxy](mcp-proxy-deployments.md#create-and-deploy-a-new-deployment-for-mcp-proxy)
- [Get deployments for an MCP proxy](mcp-proxy-deployments.md#get-deployments-for-an-mcp-proxy)
- [Get deployment by ID](mcp-proxy-deployments.md#get-deployment-by-id)
- [Delete deployment](mcp-proxy-deployments.md#delete-deployment)
- [Undeploy deployment from gateway](mcp-proxy-deployments.md#undeploy-deployment-from-gateway)
- [Restore a previous deployment](mcp-proxy-deployments.md#restore-a-previous-deployment)

### [Agent Proxies](agent-proxies.md)

- [Create a new Agent proxy](agent-proxies.md#create-a-new-agent-proxy)
- [List Agent proxies](agent-proxies.md#list-agent-proxies)
- [Get an Agent proxy by unique identifier](agent-proxies.md#get-an-agent-proxy-by-unique-identifier)
- [Replace an existing Agent proxy](agent-proxies.md#replace-an-existing-agent-proxy)
- [Delete an Agent proxy](agent-proxies.md#delete-an-agent-proxy)
- [Fetch an Agent Card for preview](agent-proxies.md#fetch-an-agent-card-for-preview)
- [Create an API key for an Agent proxy](agent-proxies.md#create-an-api-key-for-an-agent-proxy)
- [List API keys for an Agent proxy](agent-proxies.md#list-api-keys-for-an-agent-proxy)
- [Update an API key for an Agent proxy](agent-proxies.md#update-an-api-key-for-an-agent-proxy)
- [Delete an API key for an Agent proxy](agent-proxies.md#delete-an-api-key-for-an-agent-proxy)

### [Agent Proxy Deployments](agent-proxy-deployments.md)

- [Create and deploy a new deployment for an Agent proxy](agent-proxy-deployments.md#create-and-deploy-a-new-deployment-for-an-agent-proxy)
- [Get deployments for an Agent proxy](agent-proxy-deployments.md#get-deployments-for-an-agent-proxy)
- [Get Agent proxy deployment by ID](agent-proxy-deployments.md#get-agent-proxy-deployment-by-id)
- [Delete an Agent proxy deployment](agent-proxy-deployments.md#delete-an-agent-proxy-deployment)
- [Begin undeployment of an Agent proxy deployment](agent-proxy-deployments.md#begin-undeployment-of-an-agent-proxy-deployment)
- [Begin restoration of a previous Agent proxy deployment](agent-proxy-deployments.md#begin-restoration-of-a-previous-agent-proxy-deployment)

### [Secrets](secrets.md)

- [Create a secret](secrets.md#create-a-secret)
- [List secrets](secrets.md#list-secrets)
- [Get a secret by handle](secrets.md#get-a-secret-by-handle)
- [Rotate a secret value](secrets.md#rotate-a-secret-value)
- [Delete a secret](secrets.md#delete-a-secret)

### [Schemas](schemas.md)
