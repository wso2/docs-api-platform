---
title: "AI Gateway Controller Management API"
description: "Overview of the AI Gateway Controller REST API for managing LLM providers, LLM proxies, MCP proxies, certificates, and secrets."
canonical_url: https://wso2.com/api-platform/docs/ai-gateway/next/reference/management-api/
md_url: https://wso2.com/api-platform/docs/ai-gateway/next/reference/management-api.md
tags:
  - ai-gateway
  - management-api
author: Choreo AI & Agent Management Documentation Team
last_updated: 2026-08-11
content_type: "overview"
---

# Gateway Controller Management API v1.0.0

REST API for managing API configurations in the Choreo API Gateway.

Base URLs:
* <a href="http://localhost:9090/api/management/v1">http://localhost:9090/api/management/v1</a>
* <a href="http://gateway-controller:9090/api/management/v1">http://gateway-controller:9090/api/management/v1</a>

## Table of Contents

### [Authentication](../../setup-and-deployment/secure-the-management-api.md)

- [Overview](../../setup-and-deployment/secure-the-management-api.md#overview)
- [How It Works](../../setup-and-deployment/secure-the-management-api.md#how-it-works)
- [Configuration](../../setup-and-deployment/secure-the-management-api.md#configuration)
- [Role Mapping Semantics](../../setup-and-deployment/secure-the-management-api.md#role-mapping-semantics)
- [Troubleshooting (What you’ll observe)](../../setup-and-deployment/secure-the-management-api.md#troubleshooting-what-youll-observe)
- [Testing](../../setup-and-deployment/secure-the-management-api.md#testing)

### [MCP Proxy Management](mcp-proxy-management.md)

- [Create a new MCPProxy](mcp-proxy-management.md#create-a-new-mcpproxy)
- [List all MCPProxies](mcp-proxy-management.md#list-all-mcpproxies)
- [Get MCPProxy by id](mcp-proxy-management.md#get-mcpproxy-by-id)
- [Update an existing MCPProxy](mcp-proxy-management.md#update-an-existing-mcpproxy)
- [Delete a MCPProxy](mcp-proxy-management.md#delete-a-mcpproxy)

### [Certificate Management](certificate-management.md)

- [List all custom certificates](certificate-management.md#list-all-custom-certificates)
- [Upload a new certificate](certificate-management.md#upload-a-new-certificate)
- [Delete a certificate](certificate-management.md#delete-a-certificate)
- [Manually reload certificates](certificate-management.md#manually-reload-certificates)

### [LLM Provider Template Management](llm-provider-template-management.md)

- [Create a new LLM provider template](llm-provider-template-management.md#create-a-new-llm-provider-template)
- [List all LLM provider templates](llm-provider-template-management.md#list-all-llm-provider-templates)
- [Get LLM provider template by id](llm-provider-template-management.md#get-llm-provider-template-by-id)
- [Update an existing LLM provider template](llm-provider-template-management.md#update-an-existing-llm-provider-template)
- [Delete an LLM provider template](llm-provider-template-management.md#delete-an-llm-provider-template)

### [LLM Provider Management](llm-provider-management.md)

- [Create a new LLM provider](llm-provider-management.md#create-a-new-llm-provider)
- [List all LLM providers](llm-provider-management.md#list-all-llm-providers)
- [Get LLM provider by identifier](llm-provider-management.md#get-llm-provider-by-identifier)
- [Update an existing LLM provider](llm-provider-management.md#update-an-existing-llm-provider)
- [Delete an LLM provider](llm-provider-management.md#delete-an-llm-provider)
- [Create a new API key for an LLM provider](llm-provider-management.md#create-a-new-api-key-for-an-llm-provider)
- [Get the list of API keys for an LLM provider](llm-provider-management.md#get-the-list-of-api-keys-for-an-llm-provider)
- [Regenerate API key for an LLM provider](llm-provider-management.md#regenerate-api-key-for-an-llm-provider)
- [Update an API key for an LLM provider](llm-provider-management.md#update-an-api-key-for-an-llm-provider)
- [Revoke an API key for an LLM provider](llm-provider-management.md#revoke-an-api-key-for-an-llm-provider)

### [LLM Proxy Management](llm-proxy-management.md)

- [Create a new LLM proxy](llm-proxy-management.md#create-a-new-llm-proxy)
- [List all LLM proxies](llm-proxy-management.md#list-all-llm-proxies)
- [Get LLM proxy by unique identifier](llm-proxy-management.md#get-llm-proxy-by-unique-identifier)
- [Update an existing LLM proxy](llm-proxy-management.md#update-an-existing-llm-proxy)
- [Delete an LLM proxy](llm-proxy-management.md#delete-an-llm-proxy)
- [Create a new API key for an LLM proxy](llm-proxy-management.md#create-a-new-api-key-for-an-llm-proxy)
- [Get the list of API keys for an LLM proxy](llm-proxy-management.md#get-the-list-of-api-keys-for-an-llm-proxy)
- [Regenerate API key for an LLM proxy](llm-proxy-management.md#regenerate-api-key-for-an-llm-proxy)
- [Update an API key for an LLM proxy](llm-proxy-management.md#update-an-api-key-for-an-llm-proxy)
- [Revoke an API key for an LLM proxy](llm-proxy-management.md#revoke-an-api-key-for-an-llm-proxy)

### [Agent Management](agent-management.md)

- [Create a new Agent](agent-management.md#create-a-new-agent)
- [List all Agents](agent-management.md#list-all-agents)
- [Get Agent by id](agent-management.md#get-agent-by-id)
- [Update an existing Agent](agent-management.md#update-an-existing-agent)
- [Delete an Agent](agent-management.md#delete-an-agent)
- [Create a new API key for an Agent](agent-management.md#create-a-new-api-key-for-an-agent)
- [Get the list of API keys for an Agent](agent-management.md#get-the-list-of-api-keys-for-an-agent)
- [Regenerate API key for an Agent](agent-management.md#regenerate-api-key-for-an-agent)
- [Update an API key for an Agent](agent-management.md#update-an-api-key-for-an-agent)
- [Revoke an API key for an Agent](agent-management.md#revoke-an-api-key-for-an-agent)

### [Model Management](model-management.md)

- [Create a new Model](model-management.md#create-a-new-model)
- [List all Models](model-management.md#list-all-models)
- [Get Model by unique identifier](model-management.md#get-model-by-unique-identifier)
- [Update an existing Model](model-management.md#update-an-existing-model)
- [Delete a Model](model-management.md#delete-a-model)
- [Create a new API key for a Model](model-management.md#create-a-new-api-key-for-a-model)
- [List the API keys of a Model](model-management.md#list-the-api-keys-of-a-model)
- [Regenerate an API key of a Model](model-management.md#regenerate-an-api-key-of-a-model)
- [Update an API key of a Model](model-management.md#update-an-api-key-of-a-model)
- [Revoke an API key of a Model](model-management.md#revoke-an-api-key-of-a-model)

### [Model Endpoint Management](model-endpoint-management.md)

- [Create a new model endpoint](model-endpoint-management.md#create-a-new-model-endpoint)
- [List all model endpoints](model-endpoint-management.md#list-all-model-endpoints)
- [Get a model endpoint by handle](model-endpoint-management.md#get-a-model-endpoint-by-handle)
- [Update an existing model endpoint](model-endpoint-management.md#update-an-existing-model-endpoint)
- [Delete a model endpoint](model-endpoint-management.md#delete-a-model-endpoint)
- [Create a new API key for a model endpoint](model-endpoint-management.md#create-a-new-api-key-for-a-model-endpoint)
- [List the API keys of a model endpoint](model-endpoint-management.md#list-the-api-keys-of-a-model-endpoint)
- [Regenerate an API key of a model endpoint](model-endpoint-management.md#regenerate-an-api-key-of-a-model-endpoint)
- [Update an API key of a model endpoint](model-endpoint-management.md#update-an-api-key-of-a-model-endpoint)
- [Revoke an API key of a model endpoint](model-endpoint-management.md#revoke-an-api-key-of-a-model-endpoint)

### [Secrets Management](secrets-management.md)

- [List all secrets](secrets-management.md#list-all-secrets)
- [Create a new secret](secrets-management.md#create-a-new-secret)
- [Retrieve a secret](secrets-management.md#retrieve-a-secret)
- [Update a secret](secrets-management.md#update-a-secret)
- [Delete a secret](secrets-management.md#delete-a-secret)

### [Schemas](schemas.md)
