# Session 2 Reflection

### Q1. How do Issues and pull requests together support change control?
An Issue records the reason for a change by stating the context, expected result, and acceptance criteria before any files are edited. A pull request then provides a controlled space to propose branch updates, discuss line-level feedback, and check that the acceptance criteria are met. Linking them with keywords like `Closes #1` creates a clear record connecting every merged change back to its original request.

### Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict in Part 4 happened because `branch-a` and `branch-b` both branched from the same commit on `main` and modified the exact same line in `session2/conflict-demo.md` with different values (`staging` versus `production`). Since Git could not automatically choose which version to keep, it paused the merge for manual resolution. A team can reduce these conflicts by keeping branches short-lived, pulling changes from `main` regularly, and dividing work so teammates do not edit the same lines at once.

### Q3. What would be lost if people merged straight into `main` without a pull request?
Merging straight into `main` removes the pre-merge review checkpoint, allowing bugs, incomplete work, or accidental secrets to enter the main codebase unnoticed. It also eliminates structured review discussions and comments that document why specific changes were approved. Finally, bypassing pull requests weakens traceability because commits are no longer verified against an Issue's acceptance criteria before integration.