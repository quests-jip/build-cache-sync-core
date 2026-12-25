# build-cache-sync-core

Automated container build and remote execution helper.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`cache-sync-core`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/publish-runtime.yml` (Publish Runtime): Builds and publishes `ghcr.io/quests-jip/build-cache-sync-core:light` and `:browser`
- `.github/workflows/run-task.yml` (Run Task): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
