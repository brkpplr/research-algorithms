# Agent Instructions

## Project Scope

- This is a multi-language archive for algorithm practice and interview preparation, not a shared production library. Start with [README.md](README.md).
- Keep exercises in their language-specific directories: [C++](CppAlgorithms/), [C#](CSharpAlgorithms/), [Python](PythonAlgorithms/), [TypeScript](TypeScriptAlgorithms/), [HackerRank](HackerRank/), and [Azure](Azure/). General problem notes are in [Problems](Problems/) and [leetcode.md](leetcode.md).
- Preserve independent exercise behavior and avoid introducing a root-wide build system. The C# solution is [CSharpAlgorithms.sln](CSharpAlgorithms/CSharpAlgorithms.sln); its MSTest project targets .NET 8.
- Run only relevant checks: `dotnet test CSharpAlgorithms/CSharpAlgorithms.sln` for C#; Python exercises can be checked with `python -m py_compile <file>` or their focused tests. Check language-specific tooling before assuming a command is available.

## Branch and Commit Constitution

Follow the [Branch and Commit Constitution](https://github.com/brkpplr/code/blob/main/BRANCH_AND_COMMIT_CONSTITUTION.md):

1. Use `local-setup-<machine-name>-machine` as the one work branch per machine and repository; keep new work off `main`.
2. Before editing for new work and submission, fetch `origin/main` and fast-forward local `main` to it; never rewrite local `main`. Read-only investigation and Law 6 recovery may come first. Resolve divergence without rewriting history before continuing the affected operation.
3. Merge refreshed `main` into the machine branch before editing for new work and submission; do not merge or push topic branches through this workflow.
4. Make focused, traceable commits: include `owner/repo#number` when an issue exists; otherwise name the concrete fix or initiative. Keep unrelated changes separate.
5. Promptly push committed checkpoints to `origin` on the machine branch. Open or reuse a PR targeting `main`, verify it is open with the correct head and base, and leave it open unless explicitly asked to merge. Never push directly to `main`.
6. Investigate dirty work and recover as authorized under Law 6; preserve unknown, sensitive, unfinished, or active changes. Do not overwrite, discard, automatically stash, or rewrite history. If recovery is unsafe, stop the affected operation and continue independent work.
7. Use the canonical clone at `<vault-root>/<repo-name>`; do not create extra clones or worktrees. Before switching away, confirm the machine branch is clean, push all local commits, and verify its remote tip matches. Analyze an existing branch only; if authorized changes are made there, publish and verify them on that existing branch, then return to and verify the machine branch. If publishing is blocked or unauthorized, report it; never redirect work silently or push directly to `main`.

Use the repo-scoped Oltra commands from the vault root:

```powershell
oltra --local-setup --machine <machine-name> --repo research-algorithms
oltra --merge-local-setup --machine <machine-name> --repo research-algorithms
oltra --submit-local-setup --machine <machine-name> --repo research-algorithms
# From the repository root:
git push origin HEAD:refs/heads/local-setup-<machine-name>-machine
```
