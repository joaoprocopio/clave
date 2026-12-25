# AGENTS.md

This repo holds clave, an open-source, agent-native digital audio workstation (DAW) that any agent can play.

## Rules

- Work in a git worktree. Reuse the session's worktree when it has one, and otherwise create one at `.worktrees/branch_name`.
- Finish every change with an open pull request, and leave it for review. Merge when asked.
- Write commit messages as Conventional Commits.
- Write everything in English.
- Load the `writing` and `writing-for-agents` skills before writing or editing any Markdown.
- Write repo docs as pointers. A rule that fits in one sentence stays inline, and anything longer moves to its own file behind a one-line pointer that says when to read it.
- Use generic examples, since this repo is public.

## Agent skills

### Issue tracker

GitHub Issues through `gh`. Read `docs/agents/github/issues.md` before creating, reading, or labelling an issue.

### Pull requests

Read `docs/agents/github/pull-requests.md` before opening or merging a pull request.

### Domain docs

Single-context: `GLOSSARY.md`, `docs/rfcs/`, and `docs/adr/`. Read `docs/agents/domain.md` before exploring, defining a term, or recording a decision.
