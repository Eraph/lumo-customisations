---
name: mcp-github
description: Mechanics for the GitHub connector — file and repository operations, quirks and failure signatures. Load before any call.
---

# GitHub connector (mcp-github) usage

Pure tool mechanics for the GitHub connector. What repositories are used for (e.g. version-controlling Lumo skills and schedules) is convention — see /global's config-backup section where it applies. The /global connector rules (shape every call from the schema, silent degradation, failure detection) apply throughout; only GitHub-specific details live here.

## Object model

- **Addressing:** `owner` + `repo` identify a repository; `path` is repo-relative with `/` meaning root (the default). Many tools accept a `ref` (branch, tag, or full ref such as `refs/heads/main`); `sha` on read tools accepts a commit SHA and overrides `ref`. Default branch when omitted.
- **Blob SHAs are write credentials.** Updating an existing file with `create_or_update_file` REQUIRES the file's current blob SHA, obtained from `get_file_contents` on the same path. Never guess one.
- Repos are case-insensitive for addressing but preserve their declared casing.

## File operations

- **`push_files`** — push multiple files as ONE commit: `owner`, `repo`, `branch`, `message`, and a `files` array of `{path, content}` objects (UTF-8 text; the server handles encoding). Preferred for multi-file changes and for any config change that must land atomically — see the single-commit convention in /global.
- **`create_or_update_file`** — one file, one commit. Requires `branch`, `message`, `content`; the blob `sha` is mandatory when the file already exists.
- **`delete_file`** — one file, one commit: `path`, `message`, `branch`.
- **`get_file_contents`** — read a file (returns the file object with its blob SHA) or list a directory (returns an array of entries). `fields` prunes directory listings to just the fields needed (e.g. `["name", "sha"]`).
- **`create_branch`** — from an existing branch (defaults to the repo default).

## Repositories and collaboration

- **`create_repository`** — private by default; pass `private: false` explicitly for public. `autoInit` seeds a README.
- **`fork_repository`** — to personal account or an organisation.
- **Issues, pull requests, releases, code search, and the rest of the ~50-tool surface** follow the same schema discipline: fetch the tool's schema on first use and construct the call from it. A few signed-in-context helpers worth knowing exist (e.g. `run_secret_scanning` scans provided content for leaked credentials). Don't memorise this surface; look it up per task.

## Transport quirks

- `owner` and `repo` are marked as request-header transports (`x-mcp-header`) in the schemas — they move as headers rather than body fields. Transparent in practice, but it means identical `owner`/`repo` values may be echoed differently in logs and error messages.
- Commit responses return the commit SHA under `object.sha` — capture it when the changelog matters (per /global, repo history is the config changelog).

## Failure signatures

- **VERIFIED — single-file reads fail with a misleading error.** `get_file_contents` on a FILE path fails with "failed to inspect repository file: contents API returned malformed Git blob SHA" while directory listing on the same parent path, `push_files`, and the same repo's `/` root all succeed. The SHA quoted in the error message matches the file's REAL blob SHA from the directory listing — the connector is misparsing a successful GitHub contents-API response for file objects, not receiving corrupt data. Diagnosis steps that confirmed it: retry with an explicit `ref` (no change), reproduce on files unrelated to any recent commit (no change), cross-check the quoted SHA against the directory listing (match).
- **Workaround for file content:** fetch the rendered GitHub blob page (`https://github.com/<owner>/<repo>/blob/main/<path>`) via web extraction, or a raw URL (`https://raw.githubusercontent.com/<owner>/<repo>/main/<path>`). Directory listings still reveal current blob SHAs when one is needed for `create_or_update_file`.
- Re-test single-file reads when the connector is updated; if they succeed, delete the signature and the workaround above.
