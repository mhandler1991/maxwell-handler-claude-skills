# maxwell-handler-claude-skills

A Claude Code plugin marketplace: the published home for the skills its maintainer
chooses to share. It currently publishes one plugin, `project-kickoff`.

Install from `main`, pinned as shown below. `develop` is the GitHub default branch and
holds unreleased work; it reaches `main` only through a reviewed promotion.

---

## What it does

- Publishes Claude Code plugins installable straight from this GitHub repo.
- `project-kickoff`: sets up a new project with a right-sized doc set, repo scaffolding,
  GitHub setup and slash commands. See [its README](plugins/project-kickoff/README.md).

## What it deliberately does not do

- Hold private skills.
- Accept outside contributions (not for now).
- Distribute claude.ai versions of skills (not yet).

---

## Getting started

Install and run:

```bash
claude plugin marketplace add mhandler1991/maxwell-handler-claude-skills#main
```

Checks:

```bash
claude plugin validate ./
```

---

## Documentation

Mirrors `CLAUDE.md`'s doc map.

| File | What it covers |
|---|---|
| `CLAUDE.md` | Development standards |
| `docs/PRD.md` | What we're building, why, principles, scope |
| `docs/ROADMAP.md` | Build order, phase status |
| `docs/RATIONALE.md` | Why the rules are what they are |
| `docs/workflow.md` | Branching, CI, the sync loop |
| `docs/commands.md` | Cheat sheet for the `.claude/skills/` commands |
