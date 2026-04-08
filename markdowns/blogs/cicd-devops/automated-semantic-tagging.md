---
title: "Automated Semantic Version Tagging"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 5
---

# Automated Semantic Version Tagging

## Learning Objectives
- Understand semantic versioning (`MAJOR.MINOR.PATCH`) and what each segment signals
- Compute the next version tag from existing git history in a pipeline, without a third-party bot
- Automate tag creation safely on merge to a main branch
- Know the tradeoffs between commit-convention-driven bumps and manual bumps

## Why This Matters
Manually deciding and typing the next version number ("was that 2.3.1 or 2.4.0?") is a small but constant source of human error and merge-time friction. Many teams reach for a third-party GitHub App or bot to automate this, but that introduces an external dependency, a permissions surface, and sometimes a cost — for something that is really just a small amount of git and shell logic. You can compute and apply the next semantic version tag directly inside your own CI pipeline using nothing but `git` and basic string handling, keeping the mechanism fully owned and inspectable.

## The Concept
Semantic Versioning (semver) encodes intent in three numbers: `MAJOR` for breaking changes, `MINOR` for backward-compatible features, `PATCH` for backward-compatible fixes. Automating the *bump* means: find the most recent tag, decide which segment to increment (often based on a convention like Conventional Commits — `feat:` implies minor, `fix:` implies patch, `BREAKING CHANGE:` implies major), increment it, and create the new tag — all as ordinary shell/git commands runnable in any CI system.

The core building blocks are `git describe --tags --abbrev=0` (find the latest tag reachable from the current commit) and `git log <last_tag>..HEAD --pretty=%s` (list commit subjects since that tag, to classify the bump).

## Diagram
```mermaid
flowchart TD
    A[Merge to main] --> B[Find latest tag\ngit describe --tags]
    B --> C{Inspect commits\nsince last tag}
    C -->|contains BREAKING CHANGE| D[Bump MAJOR]
    C -->|contains feat:| E[Bump MINOR]
    C -->|otherwise| F[Bump PATCH]
    D --> G[Create + push new tag]
    E --> G
    F --> G
```

## Code Example
A self-contained bash script for a fictional service called `ridehail-backend`, run as a CI step after merging to `main`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Find the latest tag, defaulting to v0.0.0 if none exists yet
last_tag=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")
echo "Last tag: ${last_tag}"

major=$(echo "${last_tag#v}" | cut -d. -f1)
minor=$(echo "${last_tag#v}" | cut -d. -f2)
patch=$(echo "${last_tag#v}" | cut -d. -f3)

# 2. Classify commits since the last tag
commits=$(git log "${last_tag}..HEAD" --pretty=%s)

bump="patch"
if echo "${commits}" | grep -qE "^feat(\(.+\))?:"; then
  bump="minor"
fi
if echo "${commits}" | grep -qE "BREAKING CHANGE"; then
  bump="major"
fi

# 3. Compute the next version
case "${bump}" in
  major) major=$((major + 1)); minor=0; patch=0 ;;
  minor) minor=$((minor + 1)); patch=0 ;;
  patch) patch=$((patch + 1)) ;;
esac

new_tag="v${major}.${minor}.${patch}"
echo "Computed next tag: ${new_tag} (bump: ${bump})"

# 4. Create and push the annotated tag
git tag -a "${new_tag}" -m "Release ${new_tag}"
git push origin "${new_tag}"
```

Wired into a GitHub Actions workflow:

```yaml
# .github/workflows/release.yml
name: release
on:
  push:
    branches: [main]

jobs:
  tag:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # full history + tags required for git describe/log

      - name: Compute and push next version tag
        run: ./scripts/next-tag.sh
```

The critical detail is `fetch-depth: 0` — a shallow checkout (the default) has no tag history to compute against, so `git describe` and `git log <tag>..HEAD` would silently misbehave.

## Common Pitfalls
- Using the default shallow checkout, so the pipeline can't see prior tags and either fails or always computes from `v0.0.0`.
- Classifying only the most recent commit's message instead of *every* commit since the last tag — a squash-merged PR with one message is fine, but a fast-forward merge of many commits is not.
- Racing two pipeline runs that both compute the same "next" tag concurrently — mitigate with a concurrency group on the workflow or by re-checking after acquiring a lock/tag-push and retrying on conflict.
- Tagging on every push to a long-lived branch instead of only on merges to the release branch, producing tag spam.
- Forgetting `git push origin <tag>` — a locally created tag that's never pushed gives a false sense that release automation ran.

## Try It Yourself
In a scratch git repository, create a `v1.0.0` tag, make a few commits with `fix:` and `feat:` prefixed messages, then run the script above manually and confirm it computes `v1.1.0`. Add a `BREAKING CHANGE` commit and confirm it jumps to `v2.0.0`.

## Further Reading
- Semantic Versioning specification (semver.org)
- Conventional Commits specification (conventionalcommits.org)
- `git describe` and `git tag` reference in the official Git documentation (git-scm.com/docs)

## Key Takeaways
- Semantic version bumps can be computed deterministically from commit history — no external bot required.
- `git describe --tags` and `git log <tag>..HEAD` are the two commands doing the real work.
- Full tag history (`fetch-depth: 0`) is required for this to work correctly in CI.
- Guard against concurrent runs computing and racing to push the same tag.
