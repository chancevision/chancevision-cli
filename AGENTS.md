# ChanceVision CLI

The `chancevision` command, published to npm as `@chancevision/cli`. This repository is public, so nothing internal to Chance belongs in its code, docs, commits or PRs.

## What users depend on

People and agents script against the published versions, and we can't update those installs. Treat the command, its flags, the `CHANCEVISION_API_KEY` variable and the output as the public API:

- stdout carries only the model's answer, or the raw response with `--json`. Errors and `--verbose` output go to stderr so pipes stay clean.
- `--verbose` output must be safe to paste into a public issue: no API key and no image data (`redactRequestBody` in `src/commands/see.ts`).
- The README holds an install prompt that people paste into their agents. Update it when a command or flag changes.

## Releasing

Publish only when asked: an npm release can't be taken back and its version number can't be reused.

Creating a GitHub Release runs `.github/workflows/publish.yml`, which runs `npm publish` with the version in `package.json`, so bump that on `main` first. That workflow has not published a version yet: everything on npm so far was published by hand, and the runs for 0.2.1 and 0.2.2 failed. Confirm on npm that the version is there before calling a release done.

## Checks

CI runs `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `pnpm build` and `pnpm test:coverage` (80% minimum, on Node 20 and 22). `pnpm test` alone skips the coverage minimum.
