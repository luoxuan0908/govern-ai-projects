# Manual Release Workflow

Use this workflow for a manual production release from a `release/*` or `hotfix/*` branch. Follow the repository's protected-branch and MR/PR rules when they are stricter. Replace `master`, `develop`, versions, and build commands with values confirmed from the repository.

## Preconditions

Before changing remote state:

1. Confirm the production branch, development branch, release branch, version, target environment, build command, config source, and artifact destination.
2. Require a clean working tree and fetch current remote refs and tags.
3. Confirm required reviews, CI checks, database migration order, rollback procedure, and deployment authorization.
4. Confirm the version tag does not already exist locally or remotely. Never move or overwrite a published release tag.
5. Keep production secrets outside Git and keep test/pre-production configuration out of the production artifact.

Example inspection commands:

```bash
git status --short
git branch --show-current
git fetch --prune origin
git fetch --tags origin
git tag --list v1.3.0
git ls-remote --tags origin refs/tags/v1.3.0
```

Stop if the working tree is dirty, the intended tag exists, branch protection would be bypassed, or any required value is unknown.

## 1. Verify On The Release Or Hotfix Branch

Perform final fixes on the release branch, never directly on `master`:

```bash
git switch release/v1.3.0
git pull --ff-only origin release/v1.3.0
```

Run the repository's documented clean build and checks, deploy that candidate to test/pre-production, and complete final verification there. Record at least:

- candidate commit from `git rev-parse HEAD`;
- build and verification commands with results;
- non-secret configuration source;
- artifact location and checksum;
- test/pre-production deployment result.

Commit every accepted fix to the release branch and repeat verification. Never package uncommitted local changes.

## 2. Merge Into The Production Branch

Prefer an MR/PR from `release/v1.3.0` to `master`, with required review and CI. After the platform reports the merge complete, refresh local state:

```bash
git switch master
git pull --ff-only origin master
git status --short
```

Do not run another local merge after the MR/PR has already merged the branch.

Only when the repository explicitly permits a maintainer-driven local merge, use this alternative instead of an MR/PR:

```bash
git switch master
git pull --ff-only origin master
git merge --no-ff release/v1.3.0
# Run required checks before pushing.
git push origin master
```

Use `--no-ff` when the project requires an explicit release merge node. Do not bypass a protected branch or required review merely because a local merge is possible.

## 3. Tag The Exact Accepted Commit

After the production branch update succeeds, record its commit and create an annotated tag:

```bash
git switch master
git pull --ff-only origin master
release_sha="$(git rev-parse HEAD)"
git tag -a v1.3.0 -m "20260629 release v1.3.0 by jack" "$release_sha"
git push origin refs/tags/v1.3.0
```

Push the named tag only. Avoid `git push origin master --tags`, which can publish unrelated local tags. Verify the local tag resolves to the recorded release commit:

```bash
test "$(git rev-parse v1.3.0^{commit})" = "$release_sha"
git ls-remote --tags origin 'refs/tags/v1.3.0' 'refs/tags/v1.3.0^{}'
```

If signing is required by project policy, create and verify a signed tag instead of an unsigned annotated tag.

## 4. Build Production From The Tag

Build in a new detached worktree or fresh clone, not in a developer's active working directory. Point `BUILD_WORKTREE` to an approved disposable build location outside the active source tree:

```bash
git worktree add --detach "$BUILD_WORKTREE" v1.3.0
cd "$BUILD_WORKTREE"
test -z "$(git status --porcelain)"
git rev-parse HEAD
```

Run the project's documented reproducible build command using locked dependencies, for example one of:

```bash
npm ci && npm run build
mvn -B clean package
```

Use only the command proven for that repository. Record the tag, commit, production config source without secret values, toolchain version, command, output path, artifact checksum, and verification result. Keep generated packages out of Git unless project policy explicitly versions them.

Deploy or upload the artifact only with explicit authorization. If the delivery system supports promotion of the already verified immutable artifact, prefer promotion over an untracked rebuild. Otherwise retain the production artifact built from the tag and its checksum.

Remove the disposable worktree after preserving required artifacts and records:

```bash
git worktree remove "$BUILD_WORKTREE"
git worktree prune
```

## 5. Synchronize The Released Commit Back

After production verification, synchronize the exact released tag or commit into `develop`. Use the repository's MR/PR path when available. For a permitted local merge:

```bash
git switch develop
git pull --ff-only origin develop
git merge --no-ff v1.3.0
# Run required checks before pushing.
git push origin develop
```

Merging the release tag makes the released production state the source of truth and avoids accidentally including later `master` changes. Resolve conflicts deliberately, rerun required checks, and confirm the synchronization reached the remote development branch.

## 6. Clean Up The Temporary Branch

Delete a release branch only after all of the following are confirmed:

- the production tag and immutable artifact are retained;
- production verification passed;
- the released commit was synchronized to the development line;
- no open work still depends on the release branch;
- remote branch deletion is authorized.

Then clean up explicitly:

```bash
git branch -d release/v1.3.0
git push origin --delete release/v1.3.0
```

Do not replace `-d` with `-D` merely to bypass Git's unmerged-work warning. Investigate the ancestry first, especially when the MR/PR used squash merging.

## Rollback Record

Treat the tag as the source revision identifier, not the entire rollback mechanism. Retain or link:

- immutable artifact and checksum;
- production configuration version or reference;
- database migration and rollback compatibility notes;
- deployment command or runbook;
- smoke-test evidence and release owner.

Never delete, move, or force-update a published release tag to represent a different build.
