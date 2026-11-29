# Local tooling for this checkout

The tracked `AGENTS.md` at the repository root is the source of truth for how to work here: branches, build, code
conventions, translations, deployment and staging. This file only adds what can't be public, and the tooling that
ai-tooling links into `.claude/`.

## Private code

- `private/` is a separate, private repository checked out inside this one. Nothing from it goes into the public
  repository. Its commits go to its own repository.

## Secrets

- Never write a token, password, key or database login into a file in this checkout, tracked or not. Ask the user when
  a secret is missing.

## Tooling

- System docs for each subsystem live in `.claude/docs/` (listed in `.claude/docs/ARCHITECTURE.md`). Read the relevant
  one before changing that subsystem, and update it when the code changes.
- A Stop hook compiles the modules you changed, and a PostToolUse hook flags convention breaks in new code. Fix what they
  report.
- Run the `convention-reviewer` agent on the branch before opening a pull request.
- After a code task, run `./gradlew shadowJar` for the whole suite so `build/` holds a matching set of jars.
- Edits to `.claude/docs`, `.claude/skills`, `.claude/agents` and `.claude/shared` land in the ai-tooling repository.
  Commit them there.

## Rules

@shared/house-rules.md
