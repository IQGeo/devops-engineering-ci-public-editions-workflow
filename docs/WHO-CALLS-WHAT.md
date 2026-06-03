# Who Calls What

## Scope

This document shows the inbound and outbound workflow dependencies for `devops-engineering-ci-public-editions-workflow`.

## Matrix

| Direction | Component | Relationship | Notes |
| --- | --- | --- | --- |
| Called by | Product workflow requiring edition images | Inbound | A caller decides whether edition-specific images are needed |
| Calls | `devops-engineering-ci-public-build-multi-arch-workflow/.github/workflows/build-multi-arch.yml` | Direct | Reused for each WFM Professional and WFM Telecom image |
| Produces | Edition build images | Direct | Current image families are WFM Professional and WFM Telecom build/appserver/tools |
| Referenced by | `devops-engineering-ci-public-build-module-workflow` | Inactive reference | The module workflow defines an editions reference but does not currently invoke it |

## Notes

- This repo is a thin wrapper around the shared multi-arch workflow.
- It centralizes edition-specific image names and Dockerfile paths.