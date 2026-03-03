# Fix TypeScript Warning Workflow

Follow this process to fix TypeScript build warnings one at a time. Each warning gets its own branch and PR.

## Running Independently (Git Worktree)

This agent must NOT work in the user's primary checkout. Use a git worktree so the user can keep working on `main` undisturbed.

**One-time setup** (run from the repo root):

```bash
git worktree add ../cop-ai-agent-workspace main
cd ../cop-ai-agent-workspace/typescript
pnpm install
```

This creates a second checkout at `../cop-ai-agent-workspace` that shares the same git history but has its own working directory and branch pointer.

**How to use it:**

1. Open the worktree folder (`../cop-ai-agent-workspace`) in a separate Cursor window
2. Start the agent in that window with: "Follow the fix-warnings-workflow rule to fix the next build warning"
3. All branch switches, edits, and commits happen in the worktree -- the primary checkout stays on `main`

**Cleanup** (when done):

```bash
git worktree remove ../cop-ai-agent-workspace
```

## Prerequisites

- Working directory: the `typescript/` folder inside the worktree
- Build command: `pnpm build --force`
- Test command: `pnpm test`
- Base branch: `main`

## Process

### 1. Capture Warnings

Run the build and extract the warning list:

```bash
pnpm build --force 2>&1 | grep "error TS"
```

If no errors are found, the job is done.

### 2. Pick One Warning

Select the first warning from the output. Parse it into:
- **File**: e.g. `src/TodoList.tsx`
- **Line**: e.g. `9`
- **Code**: e.g. `TS6133`
- **Message**: e.g. `'maxItems' is declared but its value is never read.`

### 3. Create a Feature Branch

From `main`, create a branch named after the fix. If you are in a worktree, run these from the worktree root (one level above `typescript/`):

```bash
git checkout main && git pull
git checkout -b fix/<short-description>
```

Use a descriptive name like `fix/use-priority-param-in-addItem` or `fix/remove-unused-serviceName`.

### 4. Understand the Warning

Read the file and surrounding context. Determine:
- What is the unused symbol?
- Is it a local variable, parameter, private field, or prop?
- Are there tests that depend on it staying in the signature?
- Are there code comments describing intended behavior?

### 5. Choose the Right Fix

Decide on the minimal, correct fix. Consider:
- Are there tests that depend on this symbol staying in the code? If so, don't just delete it -- make it actually used.
- Are there code comments describing intended behavior? If so, implement that behavior.
- Could removing the symbol break callers or change the public API?
- Is the simplest fix (remove, rename, implement) also the safest one?

### 6. Apply the Fix

Make the minimal code change. Do not refactor unrelated code.

### 7. Verify Build

```bash
pnpm build --force 2>&1 | grep "error TS"
```

Confirm:
- The specific warning you targeted is gone
- No new warnings were introduced

If the build still fails for your warning, go back to step 5.

### 8. Verify Tests

```bash
pnpm test
```

All tests must pass. If they fail, go back to step 5.

### 9. Self-Review

```bash
git diff
```

Check that:
- Only the targeted file(s) changed
- The change is minimal and correct
- No unrelated modifications crept in

### 10. Commit, Push, and Create PR

```bash
git add -A
git commit -m "fix: <description of what was fixed and why>"
git push -u origin HEAD
gh pr create --title "fix: <short title>" --body "<summary, verification results, self-review notes>" --base main
```

### 11. Return to Main and Repeat

```bash
git checkout main
```

Go back to step 1 and pick the next warning.

## Stopping Condition

When `pnpm build --force 2>&1 | grep "error TS"` produces no output, all warnings are resolved.