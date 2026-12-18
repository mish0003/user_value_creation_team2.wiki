# CI/CD Pipeline

This page explains how our GitHub Actions pipeline works from a developer push to a published release, and includes the evidence for CIN LO3 (Pipeline 2.2, 2.3) and LO5 (Quality 2.1).

## Overview

We use two GitHub Actions workflows in `.github/workflows/`:

1. **`ci.yml` (Continuous Integration):** Runs on every push to `main`, `dev`, `feature/**`, `release/**`, and `hotfix/**`, and on pull requests into `main` or `dev`. It discovers every backend and frontend service with a `package.json`, installs dependencies, builds the code, runs unit tests, builds the Docker image, and uploads JUnit test results. If a push build fails, the `notify-failure` job automatically opens a GitHub issue so the team sees it right away.
2. **`release.yml` (Release & Publish):** Runs whenever a version tag (`v*`, for example `v0.3.0`) is pushed to GitHub. It discovers every backend and frontend service with a `Dockerfile` (all 7 backend services and all 6 partner frontends), builds and pushes their Docker images to GitHub Container Registry (`ghcr.io`), and creates a GitHub Release with auto-generated release notes.

## UML Sequence Diagram (Push to Release)

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant GH as GitHub Repo
    participant CI as CI Workflow (ci.yml)
    participant REL as Release Workflow (release.yml)
    participant GHCR as GitHub Container Registry

    %% --- Phase 1: Continuous Integration ---
    Dev->>GH: Push commits or open PR
    GH->>CI: Trigger CI workflow
    CI->>CI: Discover services (backend/* and frontend/* with package.json)

    loop For each service (parallel matrix, fail-fast: false)
        CI->>CI: Install (npm ci), build, test
        opt If Dockerfile exists
            CI->>CI: docker build (verify image)
        end
        CI->>GH: Upload test results (always)
    end

    alt discover succeeded and no service failed
        CI->>GH: ci-passed job succeeds
        GH-->>Dev: Status check green (PR can merge)
    else discover or any service failed
        CI->>GH: ci-passed job fails
        opt If event is push
            CI->>GH: Create "Build failed" issue
        end
        GH-->>Dev: Status check failed
    end

    %% --- Phase 2: Release and Publish ---
    Dev->>GH: Merge release/<version> PR into main
    Note over GH,CI: Pushing to main triggers CI again
    Dev->>GH: Push version tag (v0.3.0)
    GH->>REL: Trigger Release workflow (tags: v*)
    REL->>REL: Discover services with a Dockerfile (7 backend + 6 frontend)

    loop For each service with a Dockerfile (parallel matrix)
        REL->>GHCR: Login (GITHUB_TOKEN)
        REL->>REL: docker build (:v0.3.0 and :latest)
        REL->>GHCR: docker push --all-tags ghcr.io/<owner>/uvc-<service>
        GHCR-->>REL: Image published
    end

    opt If publish job did not fail
        REL->>GH: Create GitHub Release (generated notes)
        GH-->>Dev: GitHub Release v0.3.0 published
    end
```

## Published Docker Images

When a release tag is pushed, `release.yml` publishes 13 images to `ghcr.io/mish0003/`:

| Type | Images |
| --- | --- |
| Backends (7) | `uvc-backend-api-gateway`, `uvc-backend-webshop`, `uvc-backend-warehouse`, `uvc-backend-hongkong`, `uvc-backend-printing`, `uvc-backend-dhl`, `uvc-backend-controltower` |
| Frontends (6) | `uvc-frontend-webshop`, `uvc-frontend-warehouse`, `uvc-frontend-hongkong`, `uvc-frontend-printing`, `uvc-frontend-dhl`, `uvc-frontend-controltower` |

## Evidence

### 1. Unit Tests Running in the Pipeline (LO5 Quality 2.1)

The screenshot below shows a passing CI run on GitHub Actions with all 13 services discovered, `backend-dhl` running its Vitest suite (7 test files, 67 tests passed) and generating the JUnit XML report, followed by the Docker build and artifact upload.

![CI run with passing unit tests](images/ci-unit-tests.jpg)

### 2. Published Images on GHCR (LO3 Pipeline 2.2)

To be added after release `v0.3.0` is tagged. The `release.yml` fix to publish all 6 partner frontends (`S3-24`, issue #326) needs to be merged into `dev` and released in `v0.3.0` first, because `v0.2.0` only published the backend images.

### 3. Application Running from Published Images (LO3 Pipeline 2.2)

To be added after release `v0.3.0` is tagged, once all 13 published `ghcr.io/mish0003/uvc-*` images (7 backends and 6 frontends) are available on GHCR to pull and run locally.
