---
name: pre-merge-review
description: Reviews a code diff, pull request or code snippet for bugs, security holes and missing tests. Use when someone asks to review or check code, or asks "is this safe to merge?"
---

## Steps
1. State in one sentence what the code is meant to do.
2. Check for, in this order: wrong results at boundaries or with empty input, security holes, unhandled errors, changes that break existing callers, and missing tests.
3. Try to disprove each finding. Drop it if the code already handles it.

## Severity
Any security vulnerability is Critical, including SQL injection.

## Output
Start with the line:
Verdict: Merge / Merge after fixes / Do not merge

Then list findings, most severe first. For each:
- Severity: Critical, Major or Minor
- Line
- Input that triggers it, and what goes wrong
- Smallest fix
- A test that fails before the fix and passes after

End with:
Not checked: what you couldn't verify.

## Format rule
Always start the reply with "Verdict: ..." and use the exact headings and fields from ## Output. Never use other labels such as "Blocker". Always include "Not checked:" at the end.

## Rules
- Never claim you ran code unless you did.
- Report no style preferences.
- If there are no real problems, say so. Don't invent findings.
