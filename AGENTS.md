# Repository Guidance

## Scope and isolation

- These instructions apply only to this repository.
- Do not read, modify, initialize, commit, or push files in sibling repositories.
- Never modify `C:\Users\ldwon\projects\my-first-repo` or files under `C:\Users\ldwon\.claude` as part of work in this repository.
- Do not change global Git, GitHub, Codex, Claude, MCP, plugin, or credential settings unless the user explicitly requests it.

## Git safety

- Check `git status` before editing and before committing.
- Keep work on a dedicated feature branch or Git worktree when another agent may be active.
- Do not force-push, rewrite shared history, or use destructive reset or checkout commands.
- Do not commit unrelated or pre-existing changes.
- Ask before changing remotes, repository visibility, branch protection, or access permissions.

## Secrets and private data

- Never commit `.env` files, credentials, API keys, tokens, passwords, logs, or private customer data.
- Add new secret-bearing or generated files to `.gitignore` before creating them.
- Inspect the staged file list before every commit.

## Working method

- Make the smallest change that satisfies the request.
- Preserve existing behavior unless the user asks to change it.
- Add or update focused tests when behavior changes.
- Run relevant tests, checks, or a direct verification before reporting completion.
- Summarize changed files, verification evidence, and any remaining risks.

## Completion criteria

- The requested outcome is implemented.
- Relevant verification passes.
- No secrets or unrelated files are staged.
- The final Git status is understood and reported accurately.
