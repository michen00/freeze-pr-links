# freeze-pr-links

[![Build Status](https://img.shields.io/github/actions/workflow/status/michen00/freeze-pr-links/CI.yml?branch=main&style=plastic)](https://github.com/michen00/freeze-pr-links/actions/workflows/CI.yml)
[![Coverage](https://img.shields.io/codecov/c/github/michen00/freeze-pr-links?style=plastic)](https://codecov.io/gh/michen00/freeze-pr-links)
[![Release](https://img.shields.io/github/v/release/michen00/freeze-pr-links?style=plastic)](https://github.com/michen00/freeze-pr-links/releases)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Freeze%20PR%20links-blue?logo=github&style=plastic)](https://github.com/marketplace/actions/freeze-pr-links)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=plastic)](CONTRIBUTING.md)
[![License](https://img.shields.io/github/license/michen00/freeze-pr-links?style=plastic)](LICENSE)

A pull request often links files on its own head branch, as `https://github.com/OWNER/REPO/blob/my-branch/src/app.py`. Once the pull request merges and the branch is deleted, those links return 404. This action runs when a pull request merges and rewrites each such link as a permalink to the head commit, as `https://github.com/OWNER/REPO/blob/<head-sha>/src/app.py`, which keeps working after the branch is gone.

It edits the pull request body, its conversation comments, its review-thread replies, and its submitted review summaries.

## Usage

Add a workflow that runs on merge:

```yaml
name: Freeze PR links

on:
  pull_request_target:
    types: [closed]

permissions:
  contents: read
  pull-requests: write

concurrency:
  group: freeze-pr-links-${{ github.event.pull_request.number }}
  cancel-in-progress: false

jobs:
  freeze:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - uses: michen00/freeze-pr-links@v0.1.2
```

To freeze a pull request that merged before the workflow existed, add a `workflow_dispatch` trigger with a `pr_number` input, let the job's `if:` also accept `github.event_name == 'workflow_dispatch'`, and pass the number as `pr-number: ${{ github.event.pull_request.number || inputs.pr_number }}`. This repository's own [workflow](.github/workflows/freeze-pr-links.yml) does that.

The action needs `bash`, `jq` and `gh` on the runner, which GitHub-hosted Ubuntu and macOS runners have. It sets up Python 3.13 itself, so give it a job of its own.

### Pull requests closed without merging

GitHub can [delete a branch automatically](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches) when its pull request merges, but not when the pull request is closed without merging. The links then work until someone deletes the branch. To freeze them before that, add the manual trigger described above, and turn on `include-unmerged` for manual runs:

```yaml
        with:
          pr-number: ${{ github.event.pull_request.number || inputs.pr_number }}
          include-unmerged: ${{ github.event_name == 'workflow_dispatch' }}
```

Before deleting the branch, start the workflow with the pull request's number from the Actions tab, or with `gh workflow run freeze-pr-links.yml -f pr_number=123`.

Turn on `include-unmerged` only for manual runs, so that closing a pull request without merging does not freeze its links. The pull request can still be reopened and get more commits, and a frozen link would go on naming the old commit, because the action does not change a link that names a commit.

### Inputs

| Input | Default | Meaning |
| -- | -- | -- |
| `pr-number` | the pull request that triggered the run | The pull request to freeze. |
| `include-unmerged` | `false` | `true` also freezes a pull request that was closed without merging. An open one is always skipped. |
| `github-token` | `github.token` | A token that can read the pull request and edit its body and comments. It needs `pull-requests: write`. |

## What changes and what does not

A link changes only when all of these hold:

- It points under `/blob/` or `/tree/` at the repository the head branch lives in, which is this repository or the fork the pull request came from.
- It names the pull request's head branch, in any percent-encoded spelling of the branch name.
- Its path exists at the head commit.

The rewritten link always points at the base repository. GitHub keeps the head commit reachable there through `refs/pull/<n>/head`, while a link into a fork stops working once the fork is deleted. When a `/blob/` link names a directory, or a `/tree/` link names a file, the rewrite corrects that as well.

Everything else stays as written:

- links that already name a commit or a tag
- links to the default branch or to other branches
- other repositories
- commit, compare and issue URLs
- text inside code spans and fenced code blocks
- paths that no longer exist at the head commit, which are reported as skipped

The action changes only a pull request from another branch into the default branch. The pull request must have merged or, with `include-unmerged: true`, been closed without merging. Before writing, it reads the body or comment again and leaves it alone if it changed while the action ran. A second run over the same pull request changes nothing.

## Command line

The transform is also a standard-library Python command, `freeze-pr-links`, which rewrites one body or comment file:

```console
$ freeze-pr-links --body-file body.md \
    --head-repository OWNER/REPO --base-repository OWNER/REPO \
    --head-ref my-branch --head-sha <40-character sha> \
    --files-from files.txt --directories-from directories.txt \
    --write --json
```

`files.txt` and `directories.txt` list the paths at the head commit, one per line. `freeze-pr-links --help` describes every option.

## Development

```bash
make develop   # dependencies and the git hooks
make check     # the full local gate
```

[CONTRIBUTING.md](CONTRIBUTING.md) has the commit and pull-request rules.

## Security

The workflow runs on `pull_request_target`, so it holds a write token while it reads text that the pull request's author wrote. [SECURITY.md](SECURITY.md) says what the action guarantees about that text and what a calling workflow has to keep true.

## Documentation [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/michen00/freeze-pr-links)

- [Releases](https://github.com/michen00/freeze-pr-links/releases) — each version's notes, with its signed wheel, sdist and checksum file
- [CHANGELOG.md](CHANGELOG.md) — every release's changes, grouped by Conventional Commit type
- [SECURITY.md](SECURITY.md) — supported versions, reporting a vulnerability privately, what the action can reach, and what a calling workflow has to keep true
- [CONTRIBUTING.md](CONTRIBUTING.md) — setup, branch and commit rules, the checks to run before a pull request, and what a merge into `main` needs
- [RELEASING.md](RELEASING.md) — how a release is tagged, signed and published, and how to verify a tag or an artifact
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — the Contributor Covenant 3.0, which everyone taking part follows
