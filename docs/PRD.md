# PRD — maxwell-handler-claude-skills

---

## 1. What this is

The Claude Code plugin marketplace `mhandler1991/maxwell-handler-claude-skills`: the single
published home for the skills Max chooses to share. It serves Max first, across his own
machines, and then anyone who installs his plugins. Max is the only maintainer.
`project-kickoff` is currently the only skill published here.

### What it is not

- Not a store for private skills. They never go in this repo, on any branch.
- Not open to outside contributions (deferred, not ruled out).
- Not a claude.ai distribution channel yet (deferred).
- Not the docs for the plugins it ships. Each plugin's own files document it; `docs/`
  documents how this repo is run.

---

## 2. Why it exists

Max's skills were spread across zips, local folders and an old repo, with no copy
clearly authoritative. Changes to `project-kickoff` went straight to the branch users
install from, with no safer path. More plugins are coming. Running the kit on its own
repo is also how its gaps get found.

---

## 3. Principles

> These decide arguments. When a feature conflicts with one of these, the principle
> wins.

1. **`main` is what users install.** Nothing reaches `main` except through a reviewed
   promotion from `develop`, and Max merges every PR himself. *Why: install
   instructions pin `main`, so a broken `main` breaks every user at once. `develop` is
   the GitHub default branch only so issues close when feature PRs merge.*
2. **One source of truth for published skills.** Every skill Max publishes lives here,
   and no other copy is authoritative. Private skills aren't covered by this. *Why:
   scattered copies are the problem this repo exists to solve.*
3. **Validated, then tested.** Every change under `plugins/` or to
   `.claude-plugin/marketplace.json` passes `claude plugin validate ./` before it
   merges. A change to a skill's behavior is also tested in a scratch project outside
   this repo. *Why: validation proves only that the files are well formed, not that the
   skill works.*
4. **Gaps get written down.** A gap found while using the kit here becomes a
   `kit candidate` audit-log entry or an issue, never a quiet workaround. *Why: finding
   the kit's gaps is one of the reasons this repo exists.*
5. **Publishing is a deliberate choice.** Only skills Max explicitly chooses go in this
   repo, on any branch. *Why: the repo is public, so pushing to any branch publishes.*
6. **Paired versions move together.** When a skill has both a Claude Code and a
   claude.ai version, they are reviewed and updated together. *Why: otherwise the two
   drift apart without anyone noticing.*
7. **Plugin folders ship only what users should receive.** Repo tooling (`docs/`,
   `.claude/`, `.github/`) never goes inside `plugins/<name>/`. *Why: everything in a
   plugin folder is installed on the user's machine.* Known exception until Phase 3:
   `project-kickoff`'s existing `claude-ai/` folder.

---

## 4. Scope

### In scope

| Area | What |
|---|---|
| Marketplace manifest | `.claude-plugin/marketplace.json`: repo plumbing, editable through tickets, production-critical because it controls what users can install |
| Plugins | Everything under `plugins/`, edited through tickets and PRs |
| Published skills | Skills Max explicitly chooses to publish |
| Release flow | `develop` → `main` promotion |

### Out of scope, permanently

- Private skills.

### Deferred

| Item | Why deferred |
|---|---|
| Outside contributions | Max is the only maintainer and isn't looking for contributors yet |
| `version` field in `plugin.json` | Belongs to the wider versioning decision, not settled yet |
| claude.ai distribution | Needs its own decision on how paired versions ship |
| CI | The workflow is being proven manually first, with no extra tooling |

---

## 5. Success

**The bar:** every change to a published skill reaches users through issue → PR →
`develop` → promotion → `main`, run with the kit's own commands, and an install from
GitHub picks it up.

Secondary signals:
- No copy of a published skill outside this repo is treated as current.
- `main` always passes `claude plugin validate ./`.
- Kit gaps found here show up as `kit candidate` entries or issues.
