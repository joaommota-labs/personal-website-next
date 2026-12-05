# personal-website-next agent guide

## Choose tests for a change

Start with `git diff --name-only origin/main...HEAD` for the PR diff and `git status --short` for local work. For a merge commit, compare against its first parent. Check imports and callers with `rg`. If Codebase Memory is available and the call crosses modules, use it to identify indirect callers and verify them in source.

| Changed area or test | Focused check |
| --- | --- |
| Biome rules contract | `node --test scripts/biome-plugins.contract.mjs` |

Run the full `npm run lint` check for changes that affect shared behavior, dependency versions, or test configuration.
Use the existing integration or end-to-end gates for behavior that crosses service, data, or UI boundaries.
