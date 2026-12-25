---
name: github-operator
description: Read and update allowlisted files in a GitHub repository through the GitHub Contents API, with dry-run confirmation before any write.
metadata:
  require-secret: true
  require-secret-description: Enter your GitHub fine-grained personal access token (single-repository, Contents read/write only). It is passed securely to the JavaScript skill and is never returned.
---

# GitHub Operator

Use this skill to read or update files in GitHub. Writes are allowlisted and
require a two-step confirmation. The skill itself enforces the allowlist;
do not try to work around a refusal.

## Instructions

You MUST use the `run_js` tool to perform the GitHub operation.

Call `run_js` with exactly these parameters:
- `script name`: `index.html`
- `data`: a JSON string containing:
  - `action`: String. Must be `read_file`, `list_dir`, or `upsert_file`.
  - `owner`: String. GitHub repository owner/login.
  - `repo`: String. GitHub repository name.
  - `path`: String. Repository-relative file path.
  - `branch`: String. Optional; defaults to `main`. Must be an allowlisted branch.
  - `content`: String. Required only for `upsert_file`.
  - `message`: String. Optional commit message for `upsert_file`.
  - `confirm`: Boolean. Only for the second, confirmed `upsert_file` call.
  - `expected_sha`: String or null. Only for the confirmed call; copy
    `current_sha` from the dry-run result exactly.

## Write protocol (mandatory)

1. First call `upsert_file` WITHOUT `confirm`. This is a dry run: it writes
   nothing and returns a summary (exists, current_sha, sizes, branch).
2. Show that summary to the user and ask for explicit approval.
3. Only after the user approves, call again with `confirm: true` and
   `expected_sha` set to the dry run's `current_sha`.
4. Never set `confirm: true` on the first call, and never confirm on the
   user's behalf. If the skill refuses (allowlist, stale SHA, directory),
   report the refusal verbatim and stop.

## Authentication

The JavaScript skill receives the GitHub token as its second argument. Never
put the token in the prompt or return it in output. The token should be a
fine-grained token scoped to the single allowlisted repository with Contents
read/write permission only.

## Behavior

- For `read_file`, return the decoded UTF-8 file content. Reading a directory
  returns an error listing its entries — use `list_dir` instead.
- For `list_dir`, return the entry names and types.
- For `upsert_file`, follow the write protocol above.
- Never expose the GitHub token.
