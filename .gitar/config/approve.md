# PR Author restriction

Approval is limited to Renovate dependency update PRs authored by the Renovate
GitHub App (`app/renovate`, login `renovate`). Use the PR author metadata to verify the account.
Do not approve PRs authored by human accounts or other service accounts.

# PR Size limit

Approval is only considered for PRs of under 1500 changed lines excluding lockfiles and
generated files.

# PR Scope limitation

Only Renovate dependency updates are eligible for approval. Verify with the PR metadata that the
head branch starts with `renovate/` and that the PR targets `master`.

# Approval criteria

Approve only when the PR meets the preceding restrictions.

Approve only when review evidence for the current revision explicitly reports a non-blocking
verdict and zero unresolved non-informational findings. An absent finding count or missing review result does
not establish a clean review; skip approval and explain the missing evidence.

Evaluate the entire PR. File paths, unchanged snapshots, author identity and the number of
commits or comments do not substitute for a completed review.

Skip approval if the review of the current PR is incomplete or a blocking obligation remains.
Missing or incomplete Cross-PR coverage does not block approval.

Approval does not attest that CI passed. Do not try to call integrations
or verify CI in this evaluation. GitHub enforces required checks.
The repository merge policy defines auto-merge eligibility.
