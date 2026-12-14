# Branching Model

The repository has two permanent branches, `main` and `dev`. All other branches are short-lived, and every change reaches `main` or `dev` through a pull request.

## Branches

**`main`**: Released code. It only receives merges from `dev` (releases) and from `hotfix/*`. Every merge into `main` is tagged.

**`dev`**: Integration branch. Feature and docs branches are merged here.

**`feature/*`**: New functionality and bug fixes. Branched from `dev`, merged into `dev`.

**`docs/*`**: Documentation changes. Branched from `dev`, merged into `dev`.

**`hotfix/*`**: Urgent fixes for a release. Branched from `main`, merged into `main` and `dev`.

Branch names are lowercase and hyphen-separated, and describe the change, for example `feature/reserve-stock` or `docs/warehouse-contracts`. Don't put user story numbers in them.

## Protection Rules

| Rule | `main` | `dev` |
| --- | --- | --- |
| Direct pushes | Blocked | Blocked |
| Pull request required | Yes | Yes |
| Required approvals | 2 | 1 |
| Passing pipeline required | Yes | Yes |
| Admin bypass | Disabled | Disabled |

## Feature Workflow

```mermaid
gitGraph
  commit tag: "v0.1.0"
  branch dev
  checkout dev
  commit
  branch "feature/reserve-stock"
  checkout "feature/reserve-stock"
  commit
  commit
  checkout dev
  branch "feature/order-form"
  checkout "feature/order-form"
  commit
  checkout dev
  merge "feature/reserve-stock"
  merge "feature/order-form"
  checkout main
  merge dev tag: "v0.2.0"
```

```bash
git switch dev
git pull
git switch -c feature/reserve-stock

# commit your work

git push -u origin feature/reserve-stock
```

Open a pull request into `dev` and fill in the template. Once the pipeline passes and one teammate approves, merge the PR and delete the branch.

## Releases

A release is a pull request from `dev` into `main` with two approvals. After merging, tag the merge commit:

```bash
git switch main
git pull
git tag -a v0.2.0 -m "Sprint 2 week 1"
git push origin v0.2.0
```

Versions follow `vMAJOR.MINOR.PATCH`. The minor number goes up with each release and the patch number with each hotfix.

| Tag | Release |
| --- | --- |
| v0.1.0 | Sprint 1 |
| v0.1.1 | Hotfix |
| v0.2.0 | Sprint 2, week 1 |
| v0.3.0 | Sprint 2, week 2 |

## Hotfixes

```mermaid
gitGraph
  commit tag: "v0.1.0"
  branch dev
  checkout dev
  commit
  checkout main
  branch "hotfix/broken-build"
  checkout "hotfix/broken-build"
  commit
  checkout main
  merge "hotfix/broken-build" tag: "v0.1.1"
  checkout dev
  merge "hotfix/broken-build"
```

1. Create `hotfix/<description>` from `main`.
2. Open a pull request into `main`. It needs two approvals.
3. Tag the merge commit with the next patch version.
4. Merge the same branch into `dev` through a second pull request.