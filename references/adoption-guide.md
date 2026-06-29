# Adoption Guide

Use this guide only when bootstrapping or repairing repository governance.

## Choose The Smallest Adoption

### Existing mature repository

Keep its established structure. Add only missing rules to existing documentation. Do not introduce duplicate policy files.

### Existing disordered repository

First inventory Git state, temporary files, build outputs, environment files, and current instructions. Preserve a recoverable state before cleanup. Separate cleanup from feature work when possible.

### New or unmanaged repository

Propose the full template chain, but populate it from repository evidence. Do not initialize Git, create a baseline commit, or move files without authorization.

## Template Mapping

- `AGENTS.md.template`: short routing rules and completion gates.
- `docs/PROJECT.md.template`: architecture, commands, boundaries, and ownership.
- `docs/GIT_WORKFLOW.md.template`: branch, diff, commit, and rollback policy.
- `docs/DEBUG_POLICY.md.template`: approved temporary locations and cleanup.
- `docs/AI_LEARNINGS.md.template`: durable, executable project lessons.
- `docs/BUILD_RELEASE.md.template`: environment/config/artifact separation.
- `docs/AI_TASK_REPORT.md.template`: consistent completion evidence.
- `.gitignore.snippet`: optional ignore rules; merge selectively with the project's existing file.

## Merge Rules

1. Never overwrite an existing instruction file.
2. Prefer linking existing documents from `AGENTS.md` over duplicating their content.
3. Replace template commands with commands proven by manifests, CI, or existing docs.
4. Do not ignore files that are intentionally versioned fixtures or reports.
5. Do not move real environment configuration into a new layout unless the application and deployment tooling are updated together.
6. Treat production configuration, signing, publishing, and deployment as separate high-risk work.

## Suggested Layout

```text
config/env/
  .env.test.example
  .env.production.example
deploy/
  test/README.md
  production/README.md
artifacts/
  test/<version>-<short-sha>/
  production/<version>-<short-sha>/
```

This is a default, not a mandate. Adapt it to the repository's existing framework and deployment system.
