# Agent Instructions

## Project Scope

- This is a multi-language archive for algorithm practice and interview preparation, not a shared production library. Start with [README.md](README.md).
- Keep exercises in their language-specific directories: [C++](CppAlgorithms/), [C#](CSharpAlgorithms/), [Python](PythonAlgorithms/), [TypeScript](TypeScriptAlgorithms/), [HackerRank](HackerRank/), and [Azure](Azure/). General problem notes are in [Problems](Problems/) and [leetcode.md](leetcode.md).
- Preserve independent exercise behavior and avoid introducing a root-wide build system. The C# solution is [CSharpAlgorithms.sln](CSharpAlgorithms/CSharpAlgorithms.sln); its MSTest project targets .NET 8.
- Run only relevant checks: `dotnet test CSharpAlgorithms/CSharpAlgorithms.sln` for C#; Python exercises can be checked with `python -m py_compile <file>` or their focused tests. Check language-specific tooling before assuming a command is available.

## Branch and Commit Constitution

Follow the [Branch and Commit Constitution](https://github.com/brkpplr/code/blob/main/BRANCH_AND_COMMIT_CONSTITUTION.md):

1. Use `local-setup-<machine-name>-machine` as the one work branch per machine and repository; keep new work off `main`.
2. Before starting and submitting, fetch `origin/main` and fast-forward local `main` to it; never rewrite `main` history. Stop if it has diverged.
3. Merge the updated `main` into the machine branch before starting and submitting; stop on conflicts rather than overwriting work.
4. Make focused, traceable commits: include `owner/repo#number` when an issue exists; otherwise name the concrete fix or initiative. Keep unrelated changes separate.
5. Promptly push committed checkpoints to `origin` on the machine branch. Open or reuse a PR targeting `main`, verify it is open with the correct head and base, and leave it open unless explicitly asked to merge. Never push directly to `main`.
6. Preserve uncommitted work; do not overwrite or automatically stash it. If the tree is dirty, local `main` cannot fast-forward, or a merge fails, stop and report it.
7. Use the canonical clone at `<vault-root>/<repo-name>`; do not create extra clones or worktrees. Before switching away, confirm the machine branch is clean, push all local commits, and verify its remote tip matches. Analyze an existing branch only; if authorized changes are made there, publish and verify them on that existing branch, then return to and verify the machine branch. If publishing is blocked or unauthorized, report it; never redirect work silently or push directly to `main`.

Use the repo-scoped Oltra commands from the vault root:

```powershell
oltra --local-setup --machine <machine-name> --repo research-algorithms
oltra --merge-local-setup --machine <machine-name> --repo research-algorithms
oltra --submit-local-setup --machine <machine-name> --repo research-algorithms
# From the repository root:
git push origin HEAD:refs/heads/local-setup-<machine-name>-machine
```
