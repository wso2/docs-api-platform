---
title: "Customize gateway policies with the API Platform CLI"
description: "Use the ap CLI to build a custom gateway image with selected Policy Hub and local policies via a build.yaml file."
canonical_url: https://wso2.com/api-platform/docs/tools/cli/customizing-gateway-policies/
md_url: https://wso2.com/api-platform/docs/tools/cli/customizing-gateway-policies.md
tags:
  - tools
  - cli
  - gateway
  - policies
author: WSO2 API Platform Documentation Team
last_updated: 2026-12-30
content_type: "how-to"
---

# Customizing the Gateway by Adding and Removing Policies

## CLI Command

```shell
ap gateway image build \
  [--name <gateway-name>] \
  [--path <gateway-project-dir>] \
  [--repository <image-repository>] \
  [--push] \
  [--no-cache] \
  [--platform <platform>] \
  [--output-dir <output_dir>] \
  [--netrc <file> | --git-credential <host>=<username>:<ENV_VAR> ...] \
  [--go-env <KEY>[=<VALUE>] ...] \
  [--fetch-timeout <duration>] \
  [--container-engine <docker|podman|buildah>]
```

## Sample Command

```shell
ap gateway image build
```

## Additional Notes for Users

Use `ap gateway image build --help` to view detailed usage information for this command.

A container engine is a prerequisite for executing this command: Docker by default, or Podman or Buildah (1.30 or later). The command checks that the selected engine is available at the beginning and fails immediately if it is not. Older Buildah releases are refused because they do not pass the Go settings, such as `GOPRIVATE`, into the builder container.

To build with Podman or Buildah instead of Docker, pass `--container-engine`, or set the `AP_CONTAINER_ENGINE` environment variable, for example in a CI job. The flag takes precedence over the environment variable.

```shell
ap gateway image build --container-engine podman
```

```shell
export AP_CONTAINER_ENGINE=buildah
ap gateway image build
```

A `build.yaml` file is mandatory. By default, the CLI expects this file to be present in the current working directory unless a specific --path is provided.

### Sample `build.yaml`

```yaml
version: v1
gateway:
  version: 1.0.4
  # Optional: override base images
  images:
    builder: "internal-registry.company.com/wso2/gateway-builder:1.0.5" # Optional: override base image
    controller: "internal-registry.company.com/wso2/gateway-controller:1.0.5" # Optional: override base image
    runtime: "internal-registry.company.com/wso2/gateway-runtime:1.0.5" # Optional: override base image
policies:
  - name: api-key-auth
    filePath: api-key-auth-v0.1.0 # Local
  - name: respond
    gomodule: github.com/wso2/gateway-controllers/policies/respond@v0.1.0 # Hub
```

Policies defined with a `filePath` are treated as **local policies**:

- These policies are not managed through Go Modules.

All other policies are treated as **PolicyHub policies**:


Even an output directory is not explicitly specified, the built images are cached by default. On subsequent executions, the cache is cleared and replaced with newly built images. The cache location is displayed in the command output.

### Non-Self-Explanatory Flags

- `--name`: Sets the gateway name. By default, the command uses the name of the directory that contains `build.yaml`.
- `--path` (`-p`): Specifies the directory containing `build.yaml`. By default, this is the current working directory.
- `--push`: Pushes the built images to the repository set by `--repository`.
- `--no-cache`: Disables the container engine's build cache.
- `--platform`: Builds the images for the given platform, such as `linux/amd64`, and always pushes them: Docker uses `docker buildx`, and Podman and Buildah build a manifest list, push it, and then remove the local list and its images. By default, the images match the build machine's architecture. `--platform` doesn't change the architecture of the compiled Policy Engine binary; to build for another architecture, see [Target architecture](reference.md#target-architecture).
- `--container-engine`: Selects the container engine: `docker` (default), `podman`, or `buildah`. Can also be set with the `AP_CONTAINER_ENGINE` environment variable.
- `--netrc`: A netrc file with credentials for private Go module hosts and proxies. The command refuses a file that other users can access (restrict it with `chmod 600`), and mounts a private, read-only copy of it into the gateway builder container. Cannot be combined with `--git-credential`.
- `--git-credential`: A username and token for one private Go module host, as `<host>=<username>:<ENV_VAR>`, where `ENV_VAR` is the environment variable that holds the token. Repeat it for more hosts. Cannot be combined with `--netrc`.
- `--go-env`: A Go module setting for the gateway builder container, as `KEY=VALUE`, or `KEY` to copy the value from your environment. Repeatable. The supported settings are `GOPRIVATE`, `GONOPROXY`, `GONOSUMDB`, `GOPROXY`, `GOSUMDB`, `GOVCS`, `GOINSECURE`, and `GOAUTH`. `GOPRIVATE`, `GONOPROXY`, and `GONOSUMDB` are copied from your environment automatically.
- `--fetch-timeout`: How long to wait for each `gomodule` policy to download, for example `10m`. The default is 5 minutes. Needs a gateway builder image that supports it; older builder images stop with `flag provided but not defined`.

For a policy in a private Go module repository, set `GOPRIVATE` to a pattern that matches its module path, such as `github.com/acme/*`, and pass credentials with `--git-credential` or `--netrc`. Without `GOPRIVATE`, Go checks the module against the public checksum database, and the build fails even when the credentials are correct.
