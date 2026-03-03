# Fix TypeScript Warning Workflow

Follow this process to fix TypeScript build warnings one at a time. Each warning gets its own branch and PR.

## Prerequisites

- Working directory: `typescript/`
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

From `main`, create a branch named after the fix:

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

| Type | Fix |
|------|-----|
| Unused local variable | Remove the declaration |
| Unused private field with no purpose | Remove the field |
| Unused prop | Either use it or remove from interface + caller |
| Unused parameter with tests/API contract | **Implement the feature** as described in code comments so the parameter is actually used |
| Unused callback parameter | Use it or prefix with `_` |

Key constraint: the tests in `src/TodoService.test.ts` verify that certain parameters exist in the API. Do not remove parameters that tests rely on. Instead, implement the behavior they imply.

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
