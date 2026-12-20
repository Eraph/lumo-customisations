---
name: mcp-github
description: Mechanics for the GitHub connector — file and repository operations, quirks and failure signatures. Load before any call.
---

# GitHub connector (mcp-github) usage

Pure tool mechanics for the GitHub connector — only GitHub-specific details live here.

## Object model

- **Addressing:** `owner` + `repo` identify a repository; `path` is repo-relative with `/` meaning root (the default). Many tools accept a `ref` (branch, tag, or full ref such as `refs/heads/main`); `sha` on read tools overrides `ref` but must identify a COMMIT or TREE — passing a blob SHA fails with "Invalid object requested. SHA must identify a commit or a tree." regardless of the repo's hash format (verified on both SHA-1 and SHA-256 repos). Default branch when omitted.
- **Blob SHAs are write credentials.** Updating an existing file with `create_or_update_file` REQUIRES the file's current blob SHA, obtained from `get_file_contents` on the same path. Never guess one.
- **Repositories can be SHA-256.** lumo-customisations is a SHA-256-format repo: every object ID it serves (blobs, trees, commits) is 64 hex chars, not GitHub's classic 40-hex SHA-1. Ground-truth IDs come from comparing directory listings and commit history, not from assuming a length.
- Repos are case-insensitive for addressing but preserve their declared casing.

## File operations

- **`push_files`** — push multiple files as ONE commit: `owner`, `repo`, `branch`, `message`, and a `files` array of `{path, content}` objects (UTF-8 text; the server handles encoding). Preferred for multi-file changes and for any change that must land atomically. **With large content (multi-KB), draft the file text into the canvas first, then push each file as its own commit in a turn dedicated to that push** — composing large content while doing other turn work elides payloads into placeholder stubs (2026-12-20 incident: a two-file push committed placeholder text in place of both skills, caught immediately by stats verification; single-file pushes of the same sizes succeeded first-try). All write tools accept complete file content only — no partial/delta submission exists at any layer.
- **`create_or_update_file`** — one file, one commit. Requires `branch`, `message`, `content`; the blob `sha` is mandatory when the file already exists.
- **`delete_file`** — one file, one commit: `path`, `message`, `branch`.
- **`get_file_contents`** — read a file (returns the file object with its blob SHA) or list a directory (returns an array of entries). `fields` prunes directory listings to just the fields needed (e.g. `["name", "sha"]`). See the failure signature below before trusting single-file reads on SHA-256 repos.
- **`create_branch`** — from an existing branch (defaults to the repo default).

## Verifying writes

- **Verify after every commit.** `push_files` returns the new commit SHA under `object.sha`. Confirm the change landed with `get_commit(detail="stats")` on that SHA and check the `files` list (status, per-file additions/deletions) and totals against the intended change before reporting success. If they don't match, say so rather than reporting success. **Stats check the shape; read the patch when the change is content you must trust** — a stub commit passes a naive shape check if you expect no change, and only `full_patch` shows what the content actually is.
- **`get_commit` `detail`** — `"stats"` returns change counts and per-file status; `"full_patch"` returns per-file unified diffs (see patch reconstruction below). Omit it for the default summary.
- **A rejected call commits nothing.** A `push_files` call with missing or wrongly shaped arguments fails schema validation and creates no commit — correct the call and retry; there is no partial commit to clean up.
- **`list_commits` `fields` is a closed enum** — only `sha`, `html_url`, `commit`, `author`, `committer` are accepted; naming a nested field (e.g. `commit.message`) fails validation. Omit `fields` for the full shape. `path` narrows to one file's history; `perPage` up to 100.

## Repositories and collaboration

- **`create_repository`** — private by default; pass `private: false` explicitly for public. `autoInit` seeds a README.
- **`fork_repository`** — to personal account or an organisation.
- **Issues, pull requests, releases, code search, and the rest of the ~50-tool surface** follow the same schema discipline: fetch the tool's schema on first use and construct the call from it. A few signed-in-context helpers worth knowing exist (e.g. `run_secret_scanning` scans provided content for leaked credentials). Don't memorise this surface; look it up per task.

## Transport quirks

- `owner` and `repo` are marked as request-header transports (`x-mcp-header`) in the schemas — they move as headers rather than body fields. Transparent in practice, but it means identical `owner`/`repo` values may be echoed differently in logs and error messages.
- Commit responses return the commit SHA under `object.sha` — capture it when the changelog matters (repo history is the config changelog).

## Failure signatures

- **VERIFIED — single-file reads fail on SHA-256 repos.** `get_file_contents` on a FILE path fails with "failed to inspect repository file: contents API returned malformed Git blob SHA" on lumo-customisations (a SHA-256 repo), quoting the file's REAL 64-hex blob SHA from the directory listing. The identical read succeeds on a 40-hex SHA-1 repo (control-tested on octocat/Hello-World). Root cause: the contents-read path validates blob SHAs as 40-hex SHA-1 and rejects the repo's legitimate 64-hex SHA-256 IDs; directory listings do not validate, which is why they work. Repo state is healthy — github.com serves it fine and standard tooling negotiates the hash format without complaint. Explicit commit SHAs as `ref`/`sha` do NOT bypass the failure (verified). Root cause located upstream in the connector's own code (github/github-mcp-server, `repositories_helper.go` → `inspectRepositoryFile()`): a `looksLikeSHA()` check added during the August 2026 symlink-disclosure hardening accepts only 40-hex IDs. Filed upstream as issue #4066; its findings match ours exactly (directory listings work, file reads fail, repo healthy). Phil commented on the issue 20 Dec 2026. Note: the MCP protocol's *resource* URIs (`repo://{owner}/{repo}/sha/{sha}/contents/{path}`) do return file content on SHA-256 repos per that issue, but resources are a different mechanism from tools and this connector exposes tools only — unreachable in practice. Diagnostic history: an earlier "stale-cache" hypothesis was disproved — a listing that disagreed with a later clone was compared across a push boundary and was correct at the time it was taken; beware comparing connector listings against clone state without pinning both to the same commit.
- **Workaround for file content on SHA-256 repos, ranked by reliability:**
  1. **Patch reconstruction via `get_commit(detail="full_patch")`.** List the file's commits with `list_commits(path=...)`; the CREATION commit's patch is the whole file (strip the `@@` hunk header and one leading `+` per line). Later modification commits carry ~3 context lines around each change, so sparse-edit files reconstruct almost completely from their latest patch alone — verified on a 13.4KB file. Corner cases: multi-file commits yield one patch per file (concatenate per file); binary files never appear in patches; a file rewritten wholesale in one commit is only fully recoverable from that commit's patch.
  2. **Directory listings** for metadata and current blob SHAs (needed for `create_or_update_file`); they are unaffected by the read failure.
  3. **Web extraction of the blob page** (`https://github.com/<owner>/<repo>/blob/main/<path>`) — works but LOSSY: returns heading structure and text fragments, not the full file (verified 2026-12-20). Usable for structure checks and confirming a section exists; never sufficient for reconstruction or byte-level verification.
  4. **A local clone, only if Phil offers one** — useful for ground-truth verification during diagnosis, never the standing plan.
- **VERIFIED — raw.githubusercontent.com is unextractable through web extraction.** Plain-text responses defeat the extraction parser regardless of URL shape or file size: clean URLs, query-stringed URLs, and short files all fail identically (verified repeatedly 2026-12-20, including reproduction on first-ever URLs). The failure is a backend parse error on the plain-text response — not cache, not host rejection, not URL formatting. Do not attempt raw URLs for any repo. (An earlier hypothesis that tacked-on query strings caused the failures was wrong: the blobs' HTML pages extract fine with or without parameters.)
- **VERIFIED — content-elision under compositional load.** A push composed while the same emission carried other narrative work committed literal placeholder text (`"[...full text as composed...]"`) in place of both files' real content — schema-valid arguments, semantically empty files (`+2/−180` against expectation, caught by the stats gate). Recovery lesson: large content is drafted to the canvas first and pushed in a dedicated turn, one file per commit; the verification gate then catches anything that slips through. This is a generator capacity failure, not a tool defect — the connector, bridge and upstream API all behaved correctly throughout.
- **`search_code` works but its index lags recent pushes.** Verified: text pushed ~40 minutes earlier was absent from search results while older text matched. Usable for "does this concept exist in the repo"; NOT trustworthy for just-pushed content — use patch reconstruction for that.
- Re-test single-file reads on lumo-customisations when the connector is updated; if they succeed on the SHA-256 repo, delete the signature and restore web extraction to a non-flaky footing. Nothing fixed as of 2026-12-20 — the malformed-blob-SHA failure reproduces identically.