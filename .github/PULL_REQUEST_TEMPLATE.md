## [#{issue}] {Issue title}

Closes #{issue}

### What
- {{what was implemented}}

### Decisions and what was rejected
{{Choices made and alternatives considered. Facts only; this section should already be filled from the commit body, which GitHub seeds into the PR body. If it's empty, the commit message was too thin.}}

### Interpretation (opinion, editable)
{{Anything uncertain or contested about why. Kept here, not in the commit, because a PR body can still be corrected and a commit can't without a force-push.}}

### Files changed
- `{{path}}`: new / modified

### Checks
- [ ] `claude plugin validate ./` clean (counts quoted from the output, written after it ran)
- [ ] Smoke test passing (if this project has one)
- [ ] No licensed content added (if this project has that constraint)
- [ ] Limits live in the constants file, not hardcoded
- [ ] Docs updated if a schema, protocol or product decision changed

_Authored by Claude._
