# ai-repo-skeleton

A minimal skeleton for AI-aware repositories. One canonical
instructions file, `.agents/context.md`, with thin pointers for every
agent that reads its own file:

- `CLAUDE.md` — Claude Code, imports the canonical file directly
- `AGENTS.md` — Codex, Cursor, and anything else reading the standard
- `.cursor/rules/context.mdc` — Cursor project rules, always applied
- `.github/copilot-instructions.md` — GitHub Copilot
- `.agents/rules/context.md` — Google Antigravity (its native
  workspace rules directory; machine-specific `antigravity-*` files
  there stay gitignored)

No repeated sources of truth. Instructions drift when maintained in
parallel files. Pointers cannot drift.

## Usage

```sh
npx degit <owner>/ai-repo-skeleton my-new-repo
cd my-new-repo
git init
```

Then:

1. Fill in `.agents/context.md`. Start with one paragraph on what the
   repo is. Add tooling, conventions, and gotchas as they become
   real. Keep it to what an agent could not derive from the code.
2. Replace this README with the project's own.
3. Leave the pointer files alone. They never change.

## The one rule

Agent guidance lives in `.agents/context.md` and nowhere else. When
an instruction is worth writing down, it goes there, once.
