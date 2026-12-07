# Auto-merge criteria

Arm auto-merge only for Renovate dependency update PRs authored by
the Renovate GitHub App (`app/renovate`, login `renovate`) and targeted at `master`. Use the PR metadata
to verify the author, target branch, and Renovate head branch (prefix `renovate/`).

Gitar requires auto-approval before it arms auto-merge. GitHub enforces
required CI checks.
