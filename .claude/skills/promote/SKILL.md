---
description: Open the integration-to-production promotion PR
disable-model-invocation: true
allowed-tools: Bash(git fetch:*), Bash(git log:*), Bash(gh pr create:*), Bash(gh pr list:*), Bash(claude plugin validate:*)
---

# Promote develop → main

## Before

- Fetch latest: !`git fetch origin --quiet`
- Recent history on develop: !`git log --oneline -10 origin/develop`
- Commits ahead of main: !`git log --oneline origin/main..origin/develop`

## Sequence

1. Confirm CI is green on develop before opening anything. A red integration branch is never promoted.
2. If there's any doubt CI covered them, run this project's checks as one chained command:
   ```bash
   claude plugin validate ./
   ```
3. Open the PR from develop into main using the promotion shape in `.github/PULL_REQUEST_TEMPLATE.md`: a one-line summary of what's included and a reminder to tag after merge. End the body with "Authored by Claude."
4. Do not merge or tag it yourself. Report the PR URL and stop, in two or three plain sentences.

After you merge: tag the release (`v0.{phase}.{patch}`) and push it with `git push origin main --tags`. Tags are the rollback handle, so this is deliberately manual.
