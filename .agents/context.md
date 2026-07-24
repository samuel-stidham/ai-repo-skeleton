# <project name>

<!-- One paragraph: what this repo is and what it is for. Write it for
     an agent that has never seen the project. -->

This file is the single source of truth for every AI agent working in
this repo. The root `CLAUDE.md` and `AGENTS.md`, plus the entries
under `.cursor/rules/`, `.github/copilot-instructions.md`, and
`.agents/rules/`, are thin pointers here. Change agent guidance in
this file only. Never restate it in a pointer file.

## Tooling

<!-- Language, package manager, test runner, linter, and how to
     invoke them. Record only what an agent could not derive by
     reading the manifests. A standard `npm test` needs no entry. A
     required flag, environment variable, or setup step does. -->

## Conventions

<!-- The rules that differ from defaults: branch naming, commit
     format, review gates, code style the linter does not enforce.
     If a tool enforces a rule mechanically, do not restate it
     here. -->

## Gotchas

<!-- The highest-value section: things that look safe but are not.
     What would burn an agent that read only the code? Failure
     contracts, load-bearing quirks, "X regenerates Y so never edit
     Y directly." Keep every entry. Delete this comment when the
     first real gotcha lands. -->
