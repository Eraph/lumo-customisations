---
name: mcp-github
description: Mechanics for the GitHub connector — file and repository operations, quirks and failure signatures. Load before any call.
---

# GitHub connector (mcp-github) usage

Pure tool mechanics for the GitHub connector. What repositories are used for (e.g. version-controlling Lumo skills and schedules) is convention — see /global's config-backup section where it applies. The /global connector rules (shape every call from the schema, silent degradation, failure detection) apply throughout; only GitHub-specific details live here.

## Object model

- **Addressing:** `owner` + `repo` identify a repository; `path` is repo-relative with `/` meaning root (the default). Many tools accept a `ref` (branch, tag, or full ref such as `refs/heads/main`); `sha` on read tools overrides `ref` but must identify a COMMIT or TREE — passing a blob SHA fails with "Invalid object requested. SHA must identify a commit or a tree." regardless of the repo's hash format (verified on both SHA-1 and SHA-256 repos). Default branch when omitted.
- **Blob SHAs are write credentials.** Updating an existing file with `create_or_update_file` REQUIRES the file's current blob SHA, obtained from `get_file_contents` on the same path. Never guess one.
- **Repositories can be SHA-256.** lumo-customisations is a SHA-256-format repo: every object ID it serves (blobs, trees, commits) is 64 hex chars, not GitHub's classic 40-hex SHA-1. Ground-truth IDs come from a local clone (`git rev-parse HEAD`, `git ls-tree`, `git hash-object`), not from assuming a length.
- Repos are case-insensitive for addressing but preserve their declared casing.

## File operations

- **`push_files`** — push multiple files as ONE commit: `owner`, `repo`, `branch`, `message`, and a `files` array of `{path, content}` objects (UTF-8 text; the server handles encoding). Preferred for multi-file changes and for any config change that must land atomically — see the single-commit convention in /global.
- **`create_or_update_file`** — one file, one commit. Requires `branch`, `message`, `content`; the blob `sha` is mandatory when the file already exists.
- **`delete_file`** — one file, one commit: `path`, `message`, `branch`.
- **`get_file_contents`** — read a file (returns the file object with its blob SHA) or list a directory (returns an array of entries). `fields` prunes directory listings to just the fields needed (e.g. `["name", "sha"]`). See the failure signature below before trusting single-file reads on SHA-256 repos.
- **`create_branch`** — from an existing branch (defaults to the repo default).

## Repositories and collaboration

- **`create_repository`** — private by default; pass `private: false` explicitly for public. `autoInit` seeds a README.
- **`fork_repository`** — to personal account or an organisation.
- **Issues, pull requests, releases, code search, and the rest of the ~50-tool surface** follow the same schema discipline: fetch the tool's schema on first use and construct the call from it. A few signed-in-context helpers worth knowing exist (e.g. `run_secret_scanning` scans provided content for leaked credentials). Don't memorise this surface; look it up per task.

## Transport quirks

- `owner` and `repo` are marked as request-header transports (`x-mcp-header`) in the schemas — they move as headers rather than body fields. Transparent in practice, but it means identical `owner`/`repo` values may be echoed differently in logs and error messages.
- Commit responses return the commit SHA under `object.sha` — capture it when the changelog matters (per /global, repo history is the config changelog).

## Failure signatures

- **VERIFIED — single-file reads fail on SHA-256 repos.** `get_file_contents` on a FILE path fails with "failed to inspect repository file: contents API returned malformed Git blob SHA" on lumo-customisations (a SHA-256 repo), quoting the file's REAL 64-hex blob SHA from the directory listing. The identical read succeeds on a 40-hex SHA-1 repo (control-tested on octocat/Hello-World). Root cause: the contents-read path validates blob SHAs as 40-hex SHA-1 and rejects the repo's legitimate 64-hex SHA-256 IDs; directory listings do not validate, which is why they work. Repo state is healthy — github.com serves it fine and a local clone negotiates the hash format without complaint. Explicit commit SHAs as `ref`/`sha` do NOT bypass the failure (verified). Diagnostic history: an earlier "stale-cache" hypothesis was disproved — a listing that disagreed with a later clone was compared across a push boundary and was correct at the time it was taken; beware comparing connector listings against clone state without pinning both to the same commit.
- **Workaround for file content, in order of reliability:** (1) a local clone of the repo — reads stay on trusted ground and every other connector operation (directory listings for blob SHAs, `push_files`, `create_or_update_file`, `delete_file`, commits, history) works against SHA-256 repos; (2) web extraction of the blob page (`https://github.com/<owner>/<repo>/blob/main/<path>`) or raw URL (`https://raw.githubusercontent.com/<owner>/<repo>/main/<path>`) — FLAKY: failed twice on 2026-12-19 with valid URLs on this repo, treat as opportunistic, not dependable.
- Re-test single-file reads on lumo-customisations when the connector is updated; if they succeed on the SHA-256 repo, delete the signature and restore web extraction to a non-flaky footing.
