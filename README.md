# docs-api-platform

The API Management, API Gateway, API Portal & AI Hub, API Control Plane and API Platform Cloud documentation for Choreo Labs Docs, published at https://choreolabs.com/documentation.

## Write on `docs-v2`

Write on `docs-v2`, and open your pull requests to it. That is the content Choreo Labs Docs is built from.

The legacy branches keep the old site until it goes offline. Nothing converts them any more: a change made on a legacy branch after its cutover tag does not reach Choreo Labs Docs. Make that change on `docs-v2` too.

| Legacy branch | Converted up to the tag |
|---|---|
| `main` | `docs-v2-cutover/main` |
| `unified-main-common` | `docs-v2-cutover/unified-main-common` |
| `api-platform-cloud` | `docs-v2-cutover/api-platform-cloud` |

To list the changes made on a legacy branch after its cutover tag:

```bash
git fetch origin --tags
git log --oneline docs-v2-cutover/main..origin/main
git log --oneline docs-v2-cutover/unified-main-common..origin/unified-main-common
git log --oneline docs-v2-cutover/api-platform-cloud..origin/api-platform-cloud
```

AI Gateway and AI & Agent Control Plane (`en/docs/ai-gateway/`, `en/docs/ai-workspace/` on the legacy branches) are no longer here: they are in `wso2/docs-agent-platform` on its `docs-v2` branch (`ai-gateway/`, `ai-agent-control-plane/`).

## Layout

| Branch | Doc space folder | Edition folders |
|---|---|---|
| `docs-v2` | `api-control-plane/` | `main/` (API Control Plane) |
| `docs-v2` | `api-gateway/` | `1.0.0/` (API Gateway 1.0.0), `1.1.0/` (API Gateway 1.1.0), `1.2.0/` (API Gateway 1.2.0), `2026.10.0/` (API Gateway 2026.10.0), `next/` (API Gateway next) |
| `docs-v2` | `api-management/` | `cloud/` (API Management Cloud), `self-hosted/` (API Management Self-hosted) |
| `docs-v2` | `api-portal-ai-hub/` | `1.0.0/` (API Portal & AI Hub 1.0.0), `next/` (API Portal & AI Hub next) |
| `docs-v2` | `bijira/` (unlisted) | `cloud/` (API Platform Cloud) |

Each Doc space folder holds:

- `docspace.yaml`, the Doc space manifest: its Editions, their order and its menus.
- One Edition folder per Edition, each with:
  - `edition.yaml`: which Edition the folder is (Doc space, id, name, variables). The tools read this file, not the folder's name or the branch's name.
  - `docs/`: the pages. The folders are the menu.
  - `assets/`: images and downloads.
  - `redirects.yaml`: pages that moved.

A `next/` folder is the next version, not published yet.

## Preview your change

You need Node.js 22 or later. No login is needed: the tools are the public npm package `@choreolabs/docs`.

```bash
npx @choreolabs/docs preview <doc space>/<edition folder>
```

For example, `npx @choreolabs/docs preview api-control-plane/main`. It serves the Edition at http://localhost:3000, in the menus of the published site, and reloads when you save.

## Check your change

```bash
npx @choreolabs/docs check <doc space>/<edition folder> --base origin/docs-v2
```

It runs the checks a pull request runs. The last line says `Result: pass` or `Result: fail`. Pull requests have no automatic checks yet; they come with the next Platform release.

## Help

`npx @choreolabs/docs help` lists the tasks and the commands; `npx @choreolabs/docs help write-a-page` is the place to start. Agents: see `AGENTS.md`.

Licensed under the Apache License 2.0 (`LICENSE`).
