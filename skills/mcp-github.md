---
name: mcp-github
description: "Mechanics for the GitHub connector — a delta over tool discovery: SHA-256 repo facts, the single-file read failure, failure signatures. Load before any call."
---

# GitHub connector (mcp-github) usage

This file is a **delta over tool discovery**. Parameter names, types, enums and per-tool semantics come from live discovery; the point-of-use gate in /global requires fetching a tool's schema before composing a call. Only what no schema states — or what a schema gets wrong — lives here.

## Object model

- **Addressing:** `owner` + `repo` identify a repository; `path` is repo-relative with `/` meaning root. `ref` accepts branches, tags and PR refs; `sha` on read tools overrides `ref`, but must identify a COMMIT or TREE — a blob SHA fails with "Invalid object requested. SHA must identify a commit or a tree." regardless of the repo's hash format.
- **Repositories can be SHA-256.** lumo-customisations is a SHA-256-format repo: every object ID it serves (blobs, trees, commits) is 64 hex chars, not GitHub's classic 40-hex SHA-1. Ground-truth IDs come from comparing directory listings and commit history, not from assuming a length.
- Repos are case-insensitive for addressing but preserve their declared casing.
- **Blob SHAs are write credentials.** Updating an existing file with `create_or_update_file` requires the file's current blob SHA — obtained from a directory listing, not from a single-file read (see below).

## File content on SHA-256 repos

**VERIFIED — single-file reads fail on SHA-256 repos.** `get_file_contents` on a FILE path fails with "failed to inspect repository file: contents API returned malformed Git blob SHA" on lumo-customisations, quoting the file's REAL 64-hex blob SHA. Root cause: the contents-read path validates blob SHAs as 40-hex SHA-1 and rejects the repo's legitimate 64-hex SHA-256 IDs; directory listings do not validate, which is why they work. Explicit commit SHAs as `ref`/`sha` do NOT bypass the failure. Repo state is healthy.

**The schema's own advice fails on this repo.** `create_or_update_file`'s description says to get the blob SHA via `get_file_contents` on the same path — exactly the call that fails here. Get the blob SHA from the directory listing of the parent path instead (its `sha` field).

Workarounds for file content, ranked by reliability:

1. **Patch reconstruction via `get_commit(detail="full_patch")`.** List the file's commits with `list_commits(path=...)`; the CREATION commit's patch is the whole file (strip the `@@` hunk header and one leading `+` per line). Later modification commits carry ~3 context lines around each change, so sparse-edit files reconstruct almost completely from their latest patch alone. Corner cases: multi-file commits yield one patch per file (concatenate per file); binary files never appear in patches; a file rewritten wholesale in one commit is fully recoverable only from that commit's patch.
2. **Directory listings** for metadata and current blob SHAs — unaffected by the read failure.
3. **Web extraction of the blob page** (`https://github.com/<owner>/<repo>/blob/main/<path>`) — works but LOSSY: heading structure and text fragments, not the full file. Structure checks only, never reconstruction or byte-level verification.
4. **A local clone, only if Phil offers one** — ground truth during diagnosis, never the standing plan.

## Verifying writes

- **Verify after every commit.** Confirm the change landed with `get_commit(detail="stats")` on the returned commit SHA and check the files list (status, per-file additions/deletions) and totals against the intended change before reporting success. If they don't match, say so rather than reporting success.
- **Response shapes:** `push_files` returns the new commit SHA under `object.sha`; capture it when the changelog matters (repo history is the config changelog). `create_or_update_file` returns the content's blob SHA and the commit SHA.
- **A rejected call commits nothing.** A schema-validation failure creates no commit — correct the call and retry; there is no partial commit to clean up.

## Failure signatures

- **VERIFIED — single-file reads fail on SHA-256 repos** (see above).
- **VERIFIED — raw.githubusercontent.com is unextractable through web extraction.** Plain-text responses defeat the extraction parser regardless of URL shape or file size; the failure is a backend parse error on the plain-text response — not cache, not host rejection, not URL formatting. Do not attempt raw URLs for any repo.
- **`search_code` works but its index lags recent pushes** (~40 minutes observed). Usable for "does this concept exist in the repo"; NOT trustworthy for just-pushed content — use patch reconstruction for that.
- **Re-test single-file reads on lumo-customisations when the connector is updated**; if they succeed on the SHA-256 repo, delete this signature and restore web extraction to a non-flaky footing. Nothing fixed as of 2026-12-20.
