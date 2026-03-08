Review the GitHub pull request number: $ARGUMENTS

## Steps

1. Run `gh pr view $ARGUMENTS` to get the PR title, author, description, and file list.
2. Run `gh pr diff $ARGUMENTS` to get the full diff.
3. For each changed file, also run `gh api repos/{owner}/{repo}/contents/{path}?ref={base_sha}` or use `gh pr view $ARGUMENTS --json files` to understand the surrounding context where needed.

## What to check

Analyze the diff for each of the following categories. Apply judgment — not every pattern violation is equally severe.

### 1. Logical Errors
Look for: incorrect conditions, off-by-one errors, null reference risks, incorrect async/await usage (e.g. `.Result` or `.Wait()` on async methods causing deadlocks), race conditions, wrong variable used, logic that doesn't match the apparent intent.

### 2. RelayCommand Error Handling (Hard Rule)
In WPF MVVM (C#): every `RelayCommand`, `AsyncRelayCommand`, or method decorated with `[RelayCommand]` (CommunityToolkit.Mvvm) **must** have a `try/catch` block wrapping its body. Flag any that are missing one.

### 3. gRPC Endpoint Error Handling (Hard Rule)
For Grpc.AspNetCore: every method that overrides a generated gRPC service base class method **must** have a `try/catch` block. Flag any overrides missing one.

### 4. Commented-Out Code
Flag any block of commented-out code (i.e. code, not explanatory prose). **Exception:** if the comment on the same line or an immediately adjacent line contains a clear reason (e.g. `// Disabled until issue #42 is resolved`, `// TODO: re-enable after X`), do not flag it.

### 5. Code Consistency
Compare the new code against the patterns already present in the same file or nearby files visible in the diff. Flag: naming convention mismatches, inconsistent null-checking style, inconsistent error logging approach, inconsistent use of existing helpers or abstractions.

### 6. Code Quality / Hygiene
Flag: unused variables or imports in changed lines, overly complex methods added in the PR, missing null guards on parameters that could clearly be null.

## Output format

Produce a single markdown table with these columns:

| # | File | Line | Category | Severity | Finding |
|---|------|------|----------|----------|---------|

**Category** must be one of: `Logic Error`, `RelayCommand Catch`, `gRPC Catch`, `Commented Code`, `Consistency`, `Code Quality`

**Severity** must be one of:
- `🔴 Critical` — Hard rule violation or clear bug that will cause a runtime failure
- `🟡 Warning` — Likely problem, should be fixed before merge
- `🟢 Info` — Style/consistency issue, worth noting but not blocking

After the table, add a short **Summary** section:
- Total findings by severity
- One sentence on the overall quality of the PR
- Any patterns (e.g. "RelayCommand catch blocks are consistently missing — may need a team-wide reminder")

If there are no findings, say so clearly and give a brief positive summary.
