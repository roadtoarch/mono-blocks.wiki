---
type: ADR
title: 'ADR-002: Versioning Strategy for CI/CD Image Tags'
description: Decision to append PR numbers to version strings ({version}.{pr_number}) to ensure unique image tags across concurrent PRs targeting main branch.
resource: https://github.com/roadtoarch/mono-blocks/tree/main/backend/.github/workflows/pr-open.yml
tags: [versioning, semver, ci-cd, github-actions, container-registry, image-tags]
timestamp: 2026-10-04T00:00:00Z
last_updated: '2026-10-21'
---

# ADR-002: Versioning Strategy for CI/CD Image Tags

## Status

Active

## Context

The project uses GitHub Actions (`.github/workflows/pr-open.yml`) to build GraalVM native-image containers on every pull request opened or updated targeting the `main` branch. These images are pushed to GitHub Container Registry (GHCR) under the namespace `ghcr.io/${{ github.repository }}/spat:{tag}`.

Multiple concurrent PRs can exist simultaneously, all building images that target the same registry. Without a collision-avoidance scheme, two PRs pushing images with the same tag would overwrite each other's artifacts, causing:

- **Build confusion:** The wrong image gets pulled during deployment validation or manual inspection.
- **Traceability loss:** Cannot determine which PR produced which image from tag alone.
- **Deployment ambiguity:** Automated workflows pulling by tag may get a different PR's code than expected.

A prior attempt at this problem (in nr-waste-plus) removed semantic-release CI automation that attempted automatic version bumping in CI. That approach broke parallel PRs sharing the same codebase because concurrent releases would clobber each other's version increments.

The system needed a lightweight, deterministic tagging scheme that guarantees uniqueness without requiring coordination between PRs.

## Decision

Append the PR number to the base version string, producing the format `{version}.{pr_number}`. Examples:

| Scenario | Base Version | PR Number | Final Tag |
|---|---|---|---|
| Untagged commit | `0.0.1-SNAPSHOT` | `42` | `0.0.1-SNAPSHOT.42` |
| Tagged commit | `1.2.9` | `157` | `1.2.9.157` |

Implementation details in `pr-open.yml`:

```yaml
# If the current commit has a git tag attached:
if [ -n "${steps.tag.outputs.found}" ]; then
  IMAGE_TAG="${steps.tag.outputs.found}.${github.event.number}"
else
  IMAGE_TAG="${steps.version.outputs.version}.${github.event.number}"
fi
```

Logic flow:

1. Extract POM version via `grep` + `sed` parsing of `<version>` element
2. Check if HEAD commit has an attached tag using `git describe --tags --exact-match HEAD`
3. If tagged → use tag name as base; if untagged → use POM version as base
4. Always append `.PR_NUMBER` suffix
5. Result stored as job output `${{ steps.set.outputs.image_tag }}` and consumed by downstream `build` job

The `build` job receives this computed tag via `needs.metadata.outputs.image_tag` and uses it as the Docker image tag when pushing to GHCR.

### Why This Works

**Deterministic:** Given the same PR number, the tag is identical regardless of which runner executes it. No randomness, no external state dependency beyond git history and PR metadata.

**Collision-free:** Two PRs have different PR numbers (GitHub guarantees monotonically increasing integers within a repository). Even if both PRs point to the same commit with the same tag, their appended PR numbers differ.

**Traceable:** Anyone seeing `1.2.9.157` can immediately identify it was built from tag `1.2.9` on PR #157. The PR link (`https://github.com/repo/pull/157`) is directly recoverable.

**Minimal changes:** Reuses existing POM version and git tag infrastructure. Only adds one arithmetic operation (append PR number) on top of what already exists.

## Consequences

### Positive

- **Every build gets a unique tag.** No possibility of collision between any two PR builds, ever.
- **No race conditions.** PR numbers are assigned once and never reused within a repository. No coordination required between concurrent workflows.
- **Fully traceable back to PR.** From tag alone, you can reconstruct the exact PR and its associated code review discussion.
- **Works with or without tags.** Whether the commit is tagged or not, the system produces valid unique tags in both cases.
- **Zero configuration overhead.** No new CI parameters, no environment variables, no manual intervention. Deterministic from repo state alone.

### Negative

- **Slightly longer tag strings.** Instead of `1.2.9`, tags become `1.2.9.42`. Marginally less readable but functionally negligible.
- **Requires manual tagging post-merge for clean semver bumps.** Merged PRs do not automatically produce clean release tags. Teams must still maintain release tags separately (e.g., `v1.0.0`, `v1.1.0`). The system does not automate semantic version releases.
- **Snapshot versions look verbose.** `0.0.1-SNAPSHOT.42` is longer and less elegant than simple numeric tags. Acceptable tradeoff during active development phase.
- **Does not replace release management.** This tagging scheme applies only to PR-build images. It does not govern production deployment tags, which require separate release processes.

## Alternatives Considered

### Alternative 1: Git Tag Alone

**Approach:** Use only the nearest git tag as image tag. No PR number appended.

```
Tag = "1.2.9" → Image tag = "1.2.9"
```

**Outcome:** REJECTED

Two PRs pointing to the same tagged commit would push identical tags. First push wins; second overwrites. Collision guaranteed in concurrent development scenarios. Also, commits between tags (snapshot builds) would all receive identical empty-or-fallback tags.

**Why rejected:** Directly causes the problem we are trying to solve. Concurrent PRs colliding on the same tag is exactly what this decision addresses.

### Alternative 2: Commit SHA Alone

**Approach:** Use shortened commit SHA as image tag.

```
Commit = abc1234 → Image tag = "abc1234"
```

**Outcome:** ACCEPTED AS FALLBACK ONLY

SHA-based tags are universally unique and impossible to collide. However, they are long, opaque, and not human-readable. A tag like `a3f8b2c1d4e5f6789` tells nothing about semantic meaning or context. Useful only for rollback verification or forensics, not for daily development workflow.

**Partial acceptance:** The system effectively uses commit SHA implicitly via `actions/checkout@v5` for deterministic builds, but SHA is not exposed as the visible image tag because readability matters more than absolute uniqueness in the normal case.

### Alternative 3: Run Number Alone

**Approach:** Use GitHub Actions run number as tag.

```
Run #9847 → Image tag = "9847"
```

**Outcome:** REJECTED

Not globally unique across repositories or even across workflow re-runs. CI systems often recycle run numbers after rollover. Cannot distinguish which repository produced which artifact. Insufficient for multi-repository registries or shared infrastructures.

**Why rejected:** Lacks global uniqueness guarantee. Not suitable as the sole identifier in container registry addressing.

### Alternative 4: Semantic Release Bumping in CI

**Approach:** Automatically increment patch/minor/major version in CI using tools like `semantic-release` or custom bump scripts.

```
Current: 1.0.0 → After merge: 1.0.1 → Next build: 1.0.1
```

**Outcome:** REJECTED

This is exactly what was previously removed from nr-waste-plus. Concurrent PRs share the same codebase; automated version bumping breaks parallel development because:

- PR A bumps to 1.0.1, PR B also bumps to 1.0.1 → collision on bump itself
- Sequential merges cause version drift; later merged PRs may skip version numbers
- Rollback scenarios cannot restore previous versions cleanly
- Human oversight required for major/minor/major decisions, making full automation impractical

**Why rejected:** Prior experience demonstrated this approach fails under concurrent PR workload. Coordination overhead exceeds benefits.

### Alternative 5: Timestamp-Based Tagging

**Approach:** Use build timestamp as unique suffix.

```
2026-10-04T14:30:00Z → Image tag = "20261004.143000"
```

**Outcome:** ACCEPTED AS ALTERNATIVE CONSIDERED

Timestamps are practically unique and sortable (newer builds have higher values). However:

- Clock skew between runners could theoretically produce duplicate timestamps
- Less intuitive relationship to PR/tracing context
- Requires timezone awareness (UTC vs local)
- Not tied to git revision metadata

Chosen instead: PR number provides explicit linkage to code review context, which timestamps cannot offer.

## Implementation Reference

The version resolution logic lives in `/backend/.github/workflows/pr-open.yml` under the `metadata` job:

```yaml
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
```

This ADR documents the decision; the implementation is self-documenting through the shell scripts above. Any future modification to the tagging strategy should update both this document AND the referenced workflow file.

## References

- Workflow file: [GitHub Actions Workflows](GitHubActionsWorkflows)
- Dockerfile reference: [Dockerfile Native GraalVM](DockerfileNativeGraalVM)
- Related ADR: [ADR-001 OKLCH Color Space](ADR-001-OKLCH-Color-Space)
- Related ADR: [ADR-003 Carbon Token Overrides](ADR-003-Carbon-Token-Overrides)
