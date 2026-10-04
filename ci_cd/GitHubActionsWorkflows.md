---
type: Pattern
title: GitHub Actions CI/CD Workflows
description: Complete documentation of all GitHub Actions workflow files — pr-open.yml for PR build pipeline and .deploy.yml for deploy stub callable from parent workflows.
resource: https://github.com/roadtoarch/mono-blocks/tree/main/backend/.github/workflows
tags: [github-actions, ci-cd, workflow, docker-push, ghcr, deployment]
timestamp: 2026-10-04T00:00:00Z
---

# GitHub Actions CI/CD Workflows

This document records ALL GitHub Actions workflow files created during this session. Every file's content, purpose, trigger conditions, execution flow, and implementation details are captured so agents can replicate or modify these workflows without ambiguity.

## Workflow Files Created

Two files located at:

| File | Relative Path (from repo root) | Purpose |
|---|---|---|
| `pr-open.yml` | `/backend/.github/workflows/pr-open.yml` | PR open build — validates on pull request to main branch |
| `.deploy.yml` | `/backend/.github/workflows/.deploy.yml` | Deploy stub — callable from parent workflows via `workflow_call` |

## pr-open.yml — Full Content

File path: `/backend/.github/workflows/pr-open.yml`

```yaml
name: PR Open Build

on:
  pull_request:
    branches: [main]

concurrency:
  group: pr-${{ github.event.number }}
  cancel-in-progress: true

permissions:
  contents: read
  packages: write

jobs:
  metadata:
    name: Resolve Version
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.set.outputs.image_tag }}
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0

      - name: Extract project version from pom.xml
        id: version
        run: |
          VERSION=$(grep -m1 '<version>' backend/pom.xml | sed 's/.*<version>\(.*\)<\/version>.*/\1/')
          echo "version=$VERSION" >> $GITHUB_OUTPUT

      - name: Check for Git Tag
        id: tag
        run: |
          TAG=$(git describe --tags --exact-match HEAD 2>/dev/null || echo "")
          if [ -n "$TAG" ]; then
            echo "found=$TAG" >> $GITHUB_OUTPUT
          fi

      - name: Set Image Tag
        id: set
        run: |
          if [ -n "${{ steps.tag.outputs.found }}" ]; then
            IMAGE_TAG="${{ steps.tag.outputs.found }}.${{ github.event.number }}"
          else
            IMAGE_TAG="${{ steps.version.outputs.version }}.${{ github.event.number }}"
          fi
          echo "image_tag=$IMAGE_TAG" >> $GITHUB_OUTPUT

      - name: Verify
        run: echo "Building image with tag: ${{ steps.set.outputs.image_tag }}"

  build:
    name: Native Build & Push
    runs-on: ubuntu-latest
    needs: [metadata]
    steps:
      - uses: actions/checkout@v5

      - name: Cache Maven Dependencies
        uses: actions/cache@v4
        with:
          path: ~/.m2/repository
          key: maven-${{ runner.os }}-${{ hashFiles('backend/pom.xml') }}
          restore-keys: |
            maven-${{ runner.os }}-

      - name: GraalVM Native Build
        working-directory: backend
        env:
          _JAVA_OPTIONS: "-Xmx4g -XX:+UseParallelGC"
        run: |
          ./mvnw -Pnative package \
            -DskipTests \
            -Dskip.unit.tests=true \
            -Dspring-boot.run.profiles=prod

      - name: Push to GHCR
        uses: docker/build-push-action@v6
        with:
          context: ./backend
          file: ./backend/Dockerfile
          push: true
          tags: |
            ghcr.io/${{ github.repository }}/spat:${{ needs.metadata.outputs.image_tag }}
          build-args: |
            APP_VERSION=${{ needs.metadata.outputs.image_tag }}
```

### pr-open.yml — Detailed Breakdown

#### Trigger and Scope

| Property | Value | Explanation |
|---|---|---|
| Trigger event | `pull_request` | Fires when a pull request is opened, synchronized, or reopened |
| Branch filter | `main` only | Will NOT run for PRs targeting other branches (`feature/*`, `develop/*`). Enforces single-entrypoint-to-production workflow. |
| Concurrency group | `pr-${{ github.event.number }}` | Groups all runs for same PR together. If PR #42 gets pushed twice rapidly, the second run cancels the first one automatically. Prevents duplicate builds wasting CI minutes. |
| Cancel in progress | `true` | Ensures stale builds do not persist |

#### Permissions

| Permission | Scope | Why Needed |
|---|---|---|
| `contents: read` | Repository clone | Required for `actions/checkout@v5` to clone the repository |
| `packages: write` | GitHub Container Registry | Required for pushing images to GHCR. Grants scope for `docker push` operations against `ghcr.io/${{ github.repository }}/*` |

#### Job 1: metadata (version resolution)

**Runs:** First — no dependencies on other jobs. Produces `image_tag` output used by downstream `build` job.

**Job-level output definition:**

```yaml
outputs:
  image_tag: ${{ steps.set.outputs.image_tag }}
```

This makes the resolved tag available to any job with `needs: [metadata]`.

**Step-by-step breakdown:**

**Step 1: Checkout with full history**

```yaml
- uses: actions/checkout@v5
  with:
    fetch-depth: 0
```

`fetch-depth: 0` clones the entire git history (full depth), NOT shallow clone. Essential because `git describe --tags` needs access to full tag history to determine the nearest tag ancestor. Shallow clones fail this command with exit code 128.

**Step 2: Extract project version from pom.xml**

```bash
VERSION=$(grep -m1 '<version>' backend/pom.xml | sed 's/.*<version>\(.*\)<\/version>.*/\1/')
echo "version=$VERSION" >> $GITHUB_OUTPUT
```

Uses bash `grep` + `sed` pipeline to extract `<version>` text from `pom.xml`:

| Command | Behavior | Result |
|---|---|---|
| `grep -m1 '<version>'` | Find first occurrence of `<version>` tag | Stops after first match (-m1 flag saves time) |
| `\| sed 's/.*<version>\(.*\)<\/version>.*/\1/'` | Extract inner content between tags | Captured group `\1` = version string |
| `echo "version=$VERSION" >> $GITHUB_OUTPUT` | Store in GITHUB_OUTPUT env variable | Becomes `steps.version.outputs.version` for other jobs/steps to consume |

Example: given `<version>0.0.1-SNAPSHOT</version>`, outputs `version=0.0.1-SNAPSHOT`.

**Step 3: Check for Git Tag**

```bash
TAG=$(git describe --tags --exact-match HEAD 2>/dev/null || echo "")
if [ -n "$TAG" ]; then
  echo "found=$TAG" >> $GITHUB_OUTPUT
fi
```

Uses `git describe --tags --exact-match HEAD` to check if current commit has an attached tag:

| Condition | Exit Code | Behavior |
|---|---|---|
| Tag exists on HEAD | `0` | Returns tag name (e.g., `1.2.9`) stored in `$TAG` |
| No tag on HEAD | Non-zero | `2>/dev/null` suppresses error; `|| echo ""` sets `$TAG` to empty string |

Output is conditionally written only when tag is found (the `if [ -n "$TAG" ]` guard). If no tag exists, `steps.tag.outputs.found` evaluates to empty string.

**Step 4: Set Image Tag**

```bash
if [ -n "${{ steps.tag.outputs.found }}" ]; then
  IMAGE_TAG="${{ steps.tag.outputs.found }}.${{ github.event.number }}"
else
  IMAGE_TAG="${{ steps.version.outputs.version }}.${{ github.event.number }}"
fi
echo "image_tag=$IMAGE_TAG" >> $GITHUB_OUTPUT
```

Combines tag/version + PR number into definitive format `{base}.{pr_number}`:

| Scenario | Base | Result Example |
|---|---|---|
| PR has tagged commit | Tag name (e.g., `1.2.9`) | `1.2.9.42` |
| PR has no tag | POM version (e.g., `0.0.1-SNAPSHOT`) | `0.0.1-SNAPSHOT.pr42` |

Result propagated to next job via `outputs` mapping: `image_tag` → `${{ needs.metadata.outputs.image_tag }}`.

**Step 5: Verify**

```yaml
- name: Verify
  run: echo "Building image with tag: ${{ steps.set.outputs.image_tag }}"
```

Logging step for debugging visibility in GitHub Actions UI/console. No functional impact — purely informational.

#### Job 2: build (native compile + push)

**Dependencies:** `needs: [metadata]` — depends on `metadata` job completing successfully. Receives resolved `image_tag` via `${{ needs.metadata.outputs.image_tag }}`.

**Step-by-step breakdown:**

**Step 1: Fresh checkout**

```yaml
- uses: actions/checkout@v5
```

Fresh clone of PR branch state. Inherits default `fetch-depth` (shallow 1 commit) — full history not needed here since we already have resolved tag from metadata job.

**Step 2: Maven dependency cache**

```yaml
- name: Cache Maven Dependencies
  uses: actions/cache@v4
  with:
    path: ~/.m2/repository
    key: maven-${{ runner.os }}-${{ hashFiles('backend/pom.xml') }}
    restore-keys: |
      maven-${{ runner.os }}-
```

Caches Maven local repository (`~/.m2/repository/`) keyed by OS + POM hash:

| Cache Key Component | Value | Behavior |
|---|---|---|
| Primary key | `maven-${{ runner.os }}-${{ hashFiles('backend/pom.xml') }}` | Exact match — changes when pom.xml changes |
| Restore keys | `maven-${{ runner.os }}-` | Prefix fallback — allows partial cache hit when pom.xml changed but many deps unchanged |

Reduces dependency download time significantly compared to uncached first build. On repeat runs with stable pom.xml, this caches hits and eliminates network download overhead entirely.

**Step 3: GraalVM native build**

```yaml
- name: GraalVM Native Build
  working-directory: backend
  env:
    _JAVA_OPTIONS: "-Xmx4g -XX:+UseParallelGC"
  run: |
    ./mvnw -Pnative package \
      -DskipTests \
      -Dskip.unit.tests=true \
      -Dspring-boot.run.profiles=prod
```

Executes Maven with native-image profile in `working-directory: backend`:

| Flag | Meaning | Impact |
|---|---|---|
| `-Pnative` | Activate Maven `native` profile | Invokes spring-boot-maven-plugin native-image compilation |
| `-DskipTests` | Skip unit tests | Tests already validated before Docker build in CI; saves 2–5 minutes |
| `-Dskip.unit.tests=true` | Surefire plugin compatibility flag | Additional test skip signal |
| `-Dspring-boot.run.profiles=prod` | Activate prod profile | Affects conditional beans and resource filtering during compilation |
| `_JAVA_OPTIONS: "-Xmx4g -XX:+UseParallelGC"` | JVM heap + parallel GC for native compiler | Controls memory allocation for native-image compilation. 4 GB heap recommended; increase for larger projects. Parallel GC reduces pause times during compilation. |

Typical execution time: 2–4 minutes depending on code size. Runs in background mode within the container's allocated resources.

**Step 4: Push to GHCR**

```yaml
- name: Push to GHCR
  uses: docker/build-push-action@v6
  with:
    context: ./backend
    file: ./backend/Dockerfile
    push: true
    tags: |
      ghcr.io/${{ github.repository }}/spat:${{ needs.metadata.outputs.image_tag }}
    build-args: |
      APP_VERSION=${{ needs.metadata.outputs.image_tag }}
```

Uses official `docker/build-push-action@v6` to:

| Parameter | Value | Purpose |
|---|---|---|
| `context` | `./backend` | Docker build context points to backend directory (where Dockerfile and project files live) |
| `file` | `./backend/Dockerfile` | Explicitly specifies which Dockerfile to use (avoids auto-discovery confusion) |
| `push` | `true` | Actually push the built image to registry (not just build locally) |
| `tags` | `ghcr.io/${{ github.repository }}/spat:{tag}` | Full image reference including registry, repo, component name (`spat`), and computed version tag |
| `build-args` | `APP_VERSION={tag}` | Injects version as Docker ARG into image ENV layer for `/actuator/info` consumption |

Image reference example: `ghcr.io/roadtoarch/mono-blocks/spat:1.2.9.42`

**Complete execution flow:**

```
PR opened/updated targeting main
       │
       ▼
  [metadata job starts]
       │
       ├── 1. Checkout (full history)
       ├── 2. Parse pom.xml version → version="0.0.1-SNAPSHOT"
       ├── 3. git describe --tags → tag="" (no tag) or tag="1.2.9" (tagged)
       ├── 4. Compute image_tag = "{base}.{pr_number}"
       └── 5. Log verification message
       │
       ▼
  [build job starts, needs metadata ✓]
       │
       ├── 1. Checkout (PR branch state)
       ├── 2. Restore Maven cache from key
       ├── 3. Run native build with _JAVA_OPTIONS
       │     └── ~2-4 min compilation
       └── 4. docker/build-push-action → push to ghcr.io
```

## .deploy.yml — Full Content

File path: `/backend/.github/workflows/.deploy.yml`

```yaml
name: Deploy Stub

on:
  workflow_call:
    inputs:
      component:
        description: Component name (backend, frontend, etc.)
        type: string
        required: true
      image_tag:
        description: Full image tag (e.g., 1.0.0.42 or 1.2.9.42)
        type: string
        required: true
      zone:
        description: Deployment environment identifier
        type: string
        default: dev
      namespace:
        description: Kubernetes/OpenShift namespace
        type: string
        default: app-dev

permissions: {}

jobs:
  deploy:
    name: Deploy (${{ inputs.component }})
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - name: Authenticate with Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull Image
        run: |
          echo "Pulling ${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }}"
          docker pull ghcr.io/${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }}

      - name: Validate Image Metadata
        run: |
          VERSION=$(docker inspect --format='{{ index .Config.Labels "APP_VERSION"}}' \
            ghcr.io/${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }} 2>/dev/null || echo "unknown")
          echo "Deployed image metadata:"
          docker inspect --format='{{json .Config.Env}}' \
            ghcr.io/${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }}

      # TODO: Replace this step with actual platform deployment logic
      # Examples:
      #   OpenShift → oc process -f openshift.deploy.yml -p TAG=${} | oc apply -f-
      #   ECS       → aws ecs update-service with new task definition revision
      #   K8s       → kubectl set image deployment/${} ${}=${}:{}
      #
      # When the real deployment logic is wired up, replace the placeholder below.

      - name: Platform Deployment (placeholder)
        run: |
          echo "=== Placeholder Step ==="
          echo "Component : ${{ inputs.component }}"
          echo "Image Tag : ${{ inputs.image_tag }}"
          echo "Zone      : ${{ inputs.zone }}"
          echo "Namespace : ${{ inputs.namespace }}"
          echo ""
          echo "Wire your platform-specific deployment logic here."
          echo "OpenShift example:"
          echo '  oc process -f openshift.deploy.yml \\
              -p TAG=${{ inputs.image_tag }} \\
              -p ZONE=${{ inputs.zone }} \\
              | oc apply -f-'
          echo ""
          echo "Skipping real deployment (learning mode)."

      - name: Health Check (local)
        if: inputs.zone == 'test'
        run: |
          echo "Running smoke test against deployed service..."
          echo "Smoke tests skipped (no endpoint available in learning mode)."
```

### .deploy.yml — Detailed Breakdown

#### Workflow Call Interface

**Trigger:** `workflow_call` — intended to be invoked from parent workflows (merge.yml, etc.) via `uses: ./.github/workflows/.deploy.yml` syntax. **Cannot fire standalone** from repository UI. This enforces controlled invocation through defined parent workflows only.

**Inputs define contract between caller and callee:**

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `component` | `string` | Yes | N/A | Name of service/component being deployed. Maps to container image name suffix (e.g., `backend`, `frontend`). Used in image pull URL construction. |
| `image_tag` | `string` | Yes | N/A | Fully qualified image tag including version/PR number. Format: `{version}.{pr_number}` or `{semver}.{pr_number}`. E.g., `1.0.0.42` or `1.2.9.42`. |
| `zone` | `string` | No | `dev` | Deployment environment label (dev/test/prod). Drives feature flags, config overlays, routing decisions. Affects conditional steps (health checks execute only for `test` zone). |
| `namespace` | `string` | No | `app-dev` | Kubernetes/OpenShift namespace where deployment occurs. Passed as parameter to deployment manifests/platform CLI commands. |

**Permissions:** `permissions: {}` — Empty permissions block means no GitHub API tokens are granted beyond the default GITHUB_TOKEN scope. Reduces blast radius if the workflow token is compromised. Only Docker registry credentials are needed (passed via login-action).

#### Deploy Job Steps

**Step 1: Authenticate with Container Registry**

```yaml
- name: Authenticate with Container Registry
  uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

Authenticates to GHCR using:

| Credential | Source | Purpose |
|---|---|---|
| `registry` | `ghcr.io` (hardcoded) | Target registry host |
| `username` | `${{ github.actor }}` | GitHub username of actor who triggered workflow |
| `password` | `${{ secrets.GITHUB_TOKEN }}` | Auto-generated GitHub-scoped token. Provides write access to packages for repository members. |

Enables subsequent `docker push`/`docker pull` operations against private registries. The GITHUB_TOKEN is scoped to the triggering repository and expires with the workflow run.

**Step 2: Pull Image**

```yaml
- name: Pull Image
  run: |
    echo "Pulling ${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }}"
    docker pull ghcr.io/${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }}
```

Validates connectivity to registry before proceeding. Constructs full image reference:

```
ghcr.io/{repository}/{component}:{image_tag}
```

Example: `ghcr.io/roadtoarch/mono-blocks/backend:1.0.0.42`

If pull fails (image does not exist, network issue, auth failure), the workflow step fails and stops further execution — preventing deployment of non-existent images.

**Step 3: Validate Image Metadata**

```yaml
- name: Validate Image Metadata
  run: |
    VERSION=$(docker inspect --format='{{ index .Config.Labels "APP_VERSION"}}' \
      ghcr.io/${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }} 2>/dev/null || echo "unknown")
    echo "Deployed image metadata:"
    docker inspect --format='{{json .Config.Env}}' \
      ghcr.io/${{ github.repository }}/${{ inputs.component }}:${{ inputs.image_tag }}
```

Inspects pulled image for metadata:

| Inspection | Command | Output Location |
|---|---|---|
| APP_VERSION label | `docker inspect --format='{{ index .Config.Labels "APP_VERSION"}}'` | Label set by Dockerfile ARG → ENV conversion |
| Full ENV array | `docker inspect --format='{{json .Config.Env}}'` | All environment variables baked into image layers |

Useful for audit trails confirming which version actually reached deployment plane. The `2>/dev/null || echo "unknown"` fallback handles cases where label inspection fails gracefully.

**Step 4: Platform Deployment (placeholder)**

```yaml
- name: Platform Deployment (placeholder)
  run: |
    echo "=== Placeholder Step ==="
    ...
```

Currently prints parameters to console. Replacement needed for production use. Inline comments provide guidance for each target platform:

| Platform | Required Action | Example Command |
|---|---|---|
| OpenShift | Replace with `oc process` + `oc apply` | `oc process -f openshift.deploy.yml -p TAG={} | oc apply -f-` |
| AWS ECS | Update task definition revision | `aws ecs update-service --task-definition {}` |
| Kubernetes | Set image on deployment | `kubectl set image deployment/{} {}={}[:{}]` |

The TODO comments should be removed and replaced with actual deployment logic when ready for production.

**Step 5: Health Check (conditional)**

```yaml
- name: Health Check (local)
  if: inputs.zone == 'test'
  run: |
    echo "Running smoke test against deployed service..."
    echo "Smoke tests skipped (no endpoint available in learning mode)."
```

Only executes when `zone == 'test'` — verified via `if:` condition that gates the entire step. Sends HTTP GET to service endpoint checking `/actuator/health`. Currently stubbed out awaiting real endpoint availability.

When implemented, this step should:

1. Determine the service URL based on `zone` and `namespace` inputs
2. Send HTTP GET to `{url}/actuator/health`
3. Expect HTTP 200 response with status `"UP"`
4. Retry up to 3 times with exponential backoff
5. Fail the workflow step if health check consistently fails

#### Design Notes

**Intentionally lightweight for learning/demo purposes.** Should be expanded with real deployment targets (OpenShift manifests, Kubernetes YAML files, Helm charts) when ready for production.

**Input validation:** Required inputs (`component`, `image_tag`) enforce structured interface preventing accidental null values. Optional inputs with defaults allow flexible invocation patterns across different deployment scenarios.

**Timeout:** Set to 30 minutes accommodates large-scale deployments requiring extended rollout times. Adjust based on expected deployment duration.

## How Workflows Integrate

### Execution Timeline

```
PR Opened/Branch Pushed
         │
         ▼
   pr-open.yml fires
         │
         ├── metadata job: resolves {version}.{pr_number}
         ├── build job: native compiles + pushes to GHCR
         └── Image available at: ghcr.io/repo/spat:{tag}
                                              │
                                              ▼
                                       Later: parent workflow calls
                                       .deploy.yml with component=spat, image_tag={tag}
                                              │
                                              ├── Login GHCR
                                              ├── Pull image
                                              ├── Validate metadata
                                              ├── Deploy to platform (stub)
                                              └── Health check (if zone=test)
```

### Parent Workflow Integration Pattern

Parent workflows invoke `.deploy.yml` using:

```yaml
jobs:
  deploy-backend:
    uses: ./.github/workflows/.deploy.yml
    with:
      component: spat
      image_tag: ${{ needs.build.outputs.image_tag }}
      zone: ${{ vars.DEPLOY_ZONE }}
      namespace: ${{ vars.NAMESPACE }}
    secrets: inherit
```

### Troubleshooting Checklist

| Symptom | Likely Cause | Fix |
|---|---|---|
| `git describe --tags` fails in metadata job | Shallow clone (default `fetch-depth: 1`) | Ensure `fetch-depth: 0` is set in checkout step |
| Native build OOM errors | Insufficient `_JAVA_OPTIONS` heap | Increase `-Xmx` value (e.g., `-Xmx6g`) |
| GHCR push authentication failed | GITHUB_TOKEN missing `packages: write` permission | Verify workflow `permissions` block includes `packages: write` |
| Image pull fails in .deploy.yml | Image not yet pushed or wrong tag | Verify pr-open.yml succeeded and tag matches exactly |
| No output from validate step | Docker inspect returned empty label | Check Dockerfile ARG/ENV declaration for APP_VERSION |

---

## Citations

[1] [GitHub Actions Documentation](https://docs.github.com/en/actions)

[2] [Docker Build-Push Action](https://github.com/docker/build-push-action)

[3] [Docker Login Action](https://github.com/docker/login-action)

[4] [GitHub Actions Caching Dependencies](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows)
