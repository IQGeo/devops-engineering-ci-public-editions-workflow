# devops-engineering-ci-public-editions-workflow

Reusable GitHub Actions workflow for building edition-specific image sets through the shared multi-architecture workflow.

## Overview

This repository acts as a thin orchestration layer for edition builds. Instead of implementing image build logic directly, it calls `devops-engineering-ci-public-build-multi-arch-workflow` for each edition image that needs to be produced.

For inbound and outbound dependency relationships, see [docs/WHO-CALLS-WHAT.md](docs/WHO-CALLS-WHAT.md).

The current implementation builds image sets for:

- WFM Professional
- WFM Telecom

For each edition, it builds:

- a `build` image
- an `appserver` image
- a `tools` image

## Workflow

### `.github/workflows/build-editions.yml`

Key responsibilities:

- Accepts the target version plus registry and tagging inputs.
- Calls the shared multi-arch workflow for each edition image.
- Preserves a single point of control for edition-specific Dockerfile paths and naming.

Flow:

```text
build-editions.yml
	-> build-multi-arch.yml for editions-wfm-professional-build
	-> build-multi-arch.yml for editions-wfm-professional-appserver
	-> build-multi-arch.yml for editions-wfm-professional-tools
	-> build-multi-arch.yml for editions-wfm-telecom-build
	-> build-multi-arch.yml for editions-wfm-telecom-appserver
	-> build-multi-arch.yml for editions-wfm-telecom-tools
```

## How this repo fits the wider build stack

- Upstream: a product workflow decides whether edition images are required.
- Downstream: this workflow relies entirely on `devops-engineering-ci-public-build-multi-arch-workflow` to build and publish the images.
- Scope: it centralizes edition image definitions, but does not perform low-level Docker build or manifest work itself.
