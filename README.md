# .github

Shared GitHub configuration and reusable workflows for nexence-labs repositories.

## Workflows

### `auto-code.yml`

A reusable workflow (`on: workflow_call`) that turns a spec issue plus one `@claude` comment from the repository owner into a ready (not draft) pull request opened by `claude[bot]`. It does only that. Each repository reviews the PR with its own workflows.

How it decides to run:

- The event must be a new comment on an issue, not on a pull request.
- A line of the comment must start with `@claude`.
- The comment and the issue must both be by `owner_user_id`. Numeric ids are compared, never logins.
- The issue body must have an `## Acceptance` heading. Case doesn't matter.
- No open PR may already have a head branch starting with `<branch_prefix>issue-<n>-`.

Comments on pull requests and comments from anyone else end the run with no reply. If the owner's own spec issue fails the heading or duplicate check, the run posts one comment saying why, and Claude doesn't run.

Jobs:

| Job | Secrets | What it does |
| --- | --- | --- |
| `preflight` | none | Runs the checks above. |
| `implement` | the OAuth token, in the Claude step only | Checks again for an open PR, then checks out the default branch. Names the branch `<branch_prefix>issue-<n>-<slug of the title>` and sets up PHP and Node if asked. Claude creates that branch, implements the spec, runs the test and lint commands, pushes through the action's `git-push.sh` wrapper, and opens a PR with `Closes #<n>`. |
| `after` | `GITHUB_TOKEN` only | Marks the PR ready if it's a draft. Comments on the issue if there's no PR or Claude was denied any tools. |

Claude's allowed tools:

```
Read,Edit,Write,Glob,Grep,Bash(git checkout:*),Bash(git switch:*),Bash(git add:*),Bash(git commit:*),Bash(<runner.temp>/claude-code-action/scripts/git-push.sh:*),Bash(git status:*),Bash(git diff:*),Bash(git log:*),Bash(gh pr create:*),Bash(gh pr ready:*),Bash(<test_command>:*),Bash(<lint_command>:*)[,<extra_allowed_tools>]
```

The permission mode is `acceptEdits`, so any call outside this list is denied.

Pushes go only through `git-push.sh`, the action's own wrapper at the same pinned SHA. It accepts exactly `origin HEAD` with no flags and pushes to the one branch the workflow chose, so pushes are never forced and never land on another branch. A plain `git push:*` rule would also let through `--force` after the refspec and `--receive-pack` command execution. The wrapper copy is read-only, and Edit and Write are denied on it.

A deny list also blocks:

- plain `git push`,
- `gh api`, `gh pr merge` / `review` / `edit` / `close` / `comment`, `gh issue`, `gh label`, `gh workflow`, `gh secret`, `gh repo`, `gh release`,
- `curl` and `wget`,
- edits under `.github/`.

#### Calling it

The caller grants the permissions the jobs need and passes the secret explicitly. Never use `secrets: inherit`. Pin the workflow to a full commit SHA.

```yaml
name: Auto-code

on:
  issue_comment:
    types: [created]

jobs:
  auto-code:
    # Cheap pre-filter. The reusable workflow checks everything again by numeric id.
    if: ${{ !github.event.issue.pull_request }}
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
    uses: nexence-labs/.github/.github/workflows/auto-code.yml@<full-40-hex-sha>
    with:
      owner_user_id: 12345678 # numeric id of the repository owner
      test_command: composer test
      lint_command: composer lint
      php_version: '8.4'
    secrets:
      claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

Inputs:

| Input | Type | Default | Notes |
| --- | --- | --- | --- |
| `owner_user_id` | number | required | The only user who may open spec issues and post the trigger. |
| `branch_prefix` | string | `claude/` | |
| `test_command` | string | required | Letters, digits, spaces and `. _ / : = @ + -` only. |
| `lint_command` | string | required | Same rule as `test_command`. |
| `php_version` | string | empty | If set, runs `shivammathur/setup-php` and then `composer install --no-interaction --no-progress --prefer-dist --no-scripts`. |
| `node_version` | string | empty | If set, runs `actions/setup-node` and then `npm ci`. |
| `extra_allowed_tools` | string | empty | Comma-separated rules appended to the allowlist. It can't allow all of Bash. |

Secret: `claude_code_oauth_token` (required).

The Claude GitHub App must be installed on the calling repository. The `implement` job gets its app token through an OIDC exchange.
