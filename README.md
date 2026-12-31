<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cernovale-reverse.svg">
  <img src="assets/cernovale-primary.svg" width="240" alt="Cernovale">
</picture>

# Cernovale Git Scope 0.2.2

[Cernovale official website](https://cernovale-studio-review.workspace-390700.chatgpt.site/)

Originally published as Ten Git Scope. The repository URL, CLI and existing MIT code license remain unchanged.

A dependency-free Python CLI for auditing the Git commit history reachable from a specified ref. Designed for reproducible educational grading and repository maintenance checks, not for measuring developer productivity or grant eligibility.

## CLI preview

![Real Git Scope JSON result showing two Alice commits selected from a synthetic three-commit history; Bob’s commit is excluded.](assets/git-scope-cli-preview.jpg)

The evidence graphic shows the actual output of `python3 git_scope.py --repo . --author Alice --json`, run inside a synthetic, complete three-commit Git repository with two commits by Alice Example and one by Bob Example. It was captured using Python 3.12.16 and Git 2.56.1; the commit hashes are those of the local fixture. The display is an illustration of CLI output, not a graphical application interface. To reproduce, initialize a test repository, create three commits with the corresponding author names, and run the command using the project script.

## Why

`git log` already offers many filters. This wrapper gives automation scripts a single JSON contract, literal filters, explicit UTC-offset time bounds, a resolved commit ID for reproducibility, and a deliberate refusal to count shallow history silently. The traversal filters the selected timestamp after visiting history, avoiding date-based pruning when timestamps are nonmonotonic.

Inspired by the feature request [GatorEducator/gatorgrader#284](https://github.com/GatorEducator/gatorgrader/issues/284). This is independently implemented; it is not an upstream patch, affiliated product, or claim of novelty. See [git-log](https://git-scm.com/docs/git-log) and [git-rev-parse](https://git-scm.com/docs/git-rev-parse).

## Usage

Requires Python 3.11+ and a recent Git. The clean-extraction review passed on Linux with Python 3.12.16 and Git 2.56.1. No external Python packages.

```sh
python git_scope.py --repo /path/to/repo --ref refs/heads/main --author 'alice@example.org' --message 'fix' --since 2026-01-01T00:00:00Z --until 2026-02-01T00:00:00Z --json
```

- Ref: a revision that resolves to one commit; defaults to `HEAD`. Counts all reachable commits, including merges, once. `--first-parent` restricts traversal. Use `refs/heads/NAME` for a branch or `refs/tags/NAME` for a tag when the short name could refer to either.
- Repository: `--repo` selects a directory (defaults to the current directory). Normal repositories, linked worktrees, and bare repositories are supported. Inherited repository-local overrides such as `GIT_DIR` and `GIT_SHALLOW_FILE` are ignored, so a Git hook can inspect a different repository without inspecting its own by accident. Use the repository or worktree path rather than an environment override.
- Author and message: case-insensitive literal substring matches; both are optional and combined with AND. Author matches the raw name/email, not a verified identity. Message includes subject and body. If a text filter needs a field that Git emits as invalid UTF-8, the command exits 2 without a partial count. Date-only counts do not decode author or message text.
- Date: `--date-field committer` (default, compatible with the prototype) uses the committer timestamp; `--date-field author` uses the original author timestamp. `--since` is inclusive and `--until` exclusive. Both require an explicit timezone. Rebasing or importing a commit can change its committer timestamp without changing its author timestamp. Neither timestamp proves when work actually happened.
- Shallow: fails unless `--allow-shallow` is explicit, then warns on stderr in integer mode or reports `shallow: true` and `history_complete: false` in JSON. A zero in a shallow history does not establish that no older matching commits exist. In non-shallow mode, `history_complete: true` reports a successful traversal from the selected ref in a non-shallow local repository, not the full history of a remote or proof of repository integrity.
- Ancestry: replacement refs are ignored. A nonempty or non-regular legacy `info/grafts` entry makes the command exit 2 without a count, even with `--allow-shallow`. The tool does not edit the grafts file.
- Output: integer by default; `--json` writes UTF-8 regardless of the terminal encoding and includes the resolved commit hash, matching commit IDs, filters, and traversal mode. If a ref name is not decodable as Unicode, use its resolved commit hash with `--json`. Invalid input or failed Git operations exit 2. The tool does not edit refs, configuration, or working-tree files. In a partial clone, Git may fetch a missing object while resolving a ref and add it to the local object store. This command is not guaranteed to run offline against incomplete repositories.

For example, to inspect the author timestamp rather than the committer timestamp:

```sh
python git_scope.py --repo /path/to/repo --date-field author --since 2026-01-01T00:00:00Z --json
```

The JSON `filters.date_field` records the timestamp basis even if neither bound is set. Consumers should check `history_complete` before using a count. For a repeatable audit, record the repository identity, the full `resolved_commit` value, and the original flags. Later, use the recorded commit as `--ref` with the same flags in a checkout that still has the commit and its required history. A branch or tag name can move. The integer output is retained for compatibility; do not use `--allow-shallow` with scripts that discard warnings unless they consume JSON and check the flag.

### Offline history audit

By default, the partial-clone caveat above applies. To explicitly forbid Git object fetching, use:

```sh
python git_scope.py --repo /path/to/repo --offline --json
```

This mode requires a Git version that accepts its global [`--no-lazy-fetch` option](https://git-scm.com/docs/git); unsupported versions fail closed with exit 2. Git transports are also denied for the invocation. The raw author filter intentionally skips the [mailmap lookup](https://git-scm.com/docs/git-log) in this mode. Required commit objects must already be present locally; missing trees or blobs not needed by history traversal need not be fetched. Successful offline JSON includes `offline: true`; the default JSON schema is unchanged. This does not turn shallow history into complete history or provide a general sandbox for the installed Git executable.

## Verification

```sh
python -m unittest discover -s tests -v
```

Tests create real temporary Git repositories with deterministic dates and verify filtering, merges, shallow clones, detached HEAD, invalid refs, and CLI JSON. No remote services are required. The tests also cover distinct author and committer dates, nonmonotonic timestamps, repository selection under inherited Git variables, and rejection of local ancestry overrides.

## Limitations

This prototype buffers log output in memory; huge repositories may need streaming. It has not been broadly validated across Git versions, Windows/macOS, malformed object databases, concurrently changing repositories, or every Git configuration. Commit authorship and timestamps are user-controlled and are not proof of human work or identity; the tool does not count GitHub PRs or establish program eligibility. No PyPI package or upstream integration is included.

Offline regression tests cover blobless and treeless local fixtures, SHA-1 and SHA-256, and missing required commits. They inspect Git's Trace2 child-process events and confirm an unchanged object store during offline audits. These tests used a local file transport; HTTP and SSH remotes were not tested. See [Git’s partial clone documentation](https://git-scm.com/docs/partial-clone).

License: MIT for the existing software. Cernovale logo artwork identifies the project and is not licensed for reuse under the software license. AI-assisted implementation originally prepared for Ten; no claim of external review or production readiness. No third-party project source code was imported in this revision.
