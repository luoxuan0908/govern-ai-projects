---
name: govern-ai-projects
description: Govern real software projects developed with AI agents. Use whenever Codex starts or resumes non-trivial work in a repository, and especially when the repo has no Git discipline, a dirty worktree, scattered debug files, unclear agent boundaries, missing verification, repeated AI mistakes, mixed test/production build and release artifacts, or needs release/hotfix branch management, manual production packaging, tagging, or rollback controls. Audit or bootstrap project governance, preserve user changes, isolate tasks, control temporary files, separate build environments, verify results, and promote repeatable lessons into durable project rules.
---

# Govern AI Projects

Apply lightweight controls during normal coding. Create governance files only when the user asks to bootstrap/audit a project or when persistent project disorder makes them necessary.

## Start With Evidence

Before non-trivial edits:

1. Read applicable `AGENTS.md` and project documentation.
2. Inspect the repository root, current branch, and `git status --short`.
3. Identify existing user changes and do not overwrite or reformat them.
4. Find the project's real lint, test, typecheck, and build commands.
5. Check `docs/AI_LEARNINGS.md` when it exists and apply relevant rules.

If the directory is not under Git, surface that before substantial edits. Initialize or snapshot it only when the user authorizes that repository-level change.

## Keep Work Bounded

- Translate the request into explicit success criteria and focused verification.
- Use a task branch or worktree for substantial work when the repository workflow allows it.
- Touch only files required by the task. Do not clean unrelated code or user changes.
- Review the final diff for scope, temporary instrumentation, secrets, and unintended config changes.
- Never commit or push unless the user requested it or the active workflow explicitly authorizes it.

## Control Temporary Files

Put disposable investigation artifacts only under an approved location such as `debug/`, `tmp/`, `scratch/`, or `reports/`. Do not scatter logs, dumps, screenshots, backups, or one-off scripts through source, test, config, deployment, or repository-root directories.

Before finishing:

- remove disposable artifacts;
- list any retained artifacts and explain why they remain;
- ensure temporary files and build outputs are not staged by default;
- confirm production logic was not changed only to make debugging easier.

## Separate Build And Release Environments

For packaging or release work, identify the target environment before running commands. Treat test and production as distinct contracts:

- separate config sources and tracked example files;
- keep real secrets outside Git;
- separate artifact directories and deployment instructions;
- record the build command, source commit, config source, output path, and verification;
- keep generated packages out of Git unless the project explicitly requires otherwise.

For production, require an explicit target and verify that no test config, debug artifact, local secret, or dirty source change is accidentally included. Never perform an external deployment or publish action without the user's authorization.

## Govern Branches And Manual Releases

For release branches, hotfixes, manual packaging, production tags, branch synchronization, or release cleanup, read and apply [references/manual-release-workflow.md](references/manual-release-workflow.md). Adapt branch names and commands to the repository's documented workflow instead of assuming `master` and `develop` exist.

Enforce these release gates:

- Finish fixes and pre-production verification on `release/*` or `hotfix/*`; do not patch the production branch for convenience.
- Use the repository's MR/PR workflow when available. Treat an MR/PR merge and a local `--no-ff` merge as alternatives, never consecutive duplicate steps.
- Create a new annotated version tag on the exact accepted production commit. Never reuse or move a published release tag.
- Push only the intended branch and named tag. Do not use `git push --tags` unless every local tag has been explicitly audited and approved.
- Build production from the tag in a clean, detached worktree or fresh clone. Record the tag, commit, config source, build command, artifact path, and checksum.
- After release verification, synchronize the exact released tag or commit back to the development line, verify it, and only then delete temporary release branches.
- Retain the immutable artifact, configuration version, and migration/rollback procedure with the tag; a tag alone is not a complete rollback plan.
- Require explicit authorization before pushing, creating remote tags, deploying, deleting remote branches, or performing rollback actions.

## Bootstrap Or Repair Governance

When governance files are requested or clearly needed:

1. Read [references/adoption-guide.md](references/adoption-guide.md).
2. Use the templates under `assets/project-governance/` as source material.
3. Merge with existing files; never blindly replace project instructions.
4. Fill placeholders from repository evidence. Leave a clearly marked `TODO` only when the value cannot be discovered.
5. Add only the files justified by the repository's actual complexity.

The full document chain is:

```text
AGENTS.md
docs/PROJECT.md
docs/GIT_WORKFLOW.md
docs/DEBUG_POLICY.md
docs/AI_LEARNINGS.md
docs/BUILD_RELEASE.md
docs/AI_TASK_REPORT.md
```

## Turn Mistakes Into Rules

Add a learning only when it prevents a repeatable or dangerous mistake. Record context, mistake, confirmed root cause, executable prevention rule, verification, and related files. Keep evidence separate from inference.

Promote learning strength deliberately:

```text
one-off useful warning -> WARNING
repeated mistake -> CHECKLIST
dangerous repeated mistake -> HARD_RULE
stable project-wide constraint -> AGENTS.md or PROJECT.md
```

Do not use `AI_LEARNINGS.md` as a diary.

## Finish With A Verifiable Report

Report:

- behavior changed and files touched;
- checks run and exact result, including checks not run;
- branch and working-tree state;
- temporary files created, removed, and retained;
- build target, config source, and artifact paths when relevant;
- relevant lessons applied and any new learning candidate;
- residual risk and a suggested commit message.

Do not claim completion when required checks failed or were not run without explanation.
