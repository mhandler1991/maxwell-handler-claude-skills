# Roadmap — maxwell-handler-claude-skills

> Build order and phase status. Product decisions live in `PRD.md` — this file assumes
> them and doesn't re-argue them.

---

## Build order

**Do not reorder** — later phases may depend on earlier ones being proven. Each phase
should be independently testable and leave the project in a usable state.

### Phase 1: Prove the workflow

Run the existing loop on `project-kickoff` with no extra tooling. Add install
instructions to the plugin README. Delete `scripts/update-project-kickoff.sh`, which the
marketplace replaces, and update any current instructions that mention it. Past
changelog entries are left alone.

**Done when:** both changes have gone issue → PR → `develop` → `main` through the kit's
own commands, and a fresh install from GitHub shows them.

**Milestone:** `Phase 1: Prove the workflow`

### Phase 2: Improve project-kickoff

Install the slash commands into an existing project or repo without running the full
kickoff. Start a kickoff from an existing PRD, asking only about what's missing. The
features aren't designed yet: their acceptance criteria get written when each ticket is
sharpened. Each ticket says whether the change also applies to the claude.ai version.

**Done when:** each feature has been tested in a scratch project outside this repo and
released to `main`.

**Milestone:** `Phase 2: Improve project-kickoff`

### Phase 3: Versioning and distribution

Decide plugin versioning (including the `plugin.json` `version` field) and claude.ai
distribution, including where `project-kickoff`'s `claude-ai/` folder belongs (the
known exception to PRD principle 7). Apply both decisions to `project-kickoff`. After
that, add other skills as Max chooses them.

**Done when:** both decisions are recorded and applied to `project-kickoff`.

**Milestone:** `Phase 3: Versioning and distribution`

---

## Current status

Phase 1 is active. Until Phase 3, each release updates the plugin's `VERSION` and
`CHANGELOG.md` by hand.

```bash
gh issue list --milestone "Phase 1: Prove the workflow"
```

---

## How to iterate

Test any behavior change in a scratch project outside this repo before calling it
done. Confirm a release by installing from GitHub, not from the local checkout.

**Always include, regardless of project:** never ship a fix that hasn't been observed
working, and say plainly when a fix is inferred rather than confirmed — so the next
session targets the right thing instead of confirming a guess that was never actually
checked. This is the same discipline `CLAUDE.md` applies to tools and APIs, stated
here as a rule for the person and the process, not just the tooling: a
confidently-stated fix that was never observed to work is worse than one honestly
labeled as unverified.
