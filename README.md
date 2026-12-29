# pre-merge-review

A skill that reviews a code change before merging. It finds bugs, security holes and missing tests, gives a verdict, and suggests a test for each bug.

## Example

**Input:**

```python
# login.py
def get_user(db, name):
    return db.execute(f"SELECT * FROM users WHERE name = '{name}'").fetchone()
```

**Output:**

[paste Codex's actual answer here, exactly as it was printed]

## Install

1. Copy `pre-merge-review/SKILL.md` into `~/.agents/skills/pre-merge-review/SKILL.md`.
2. Restart Codex, then type `$pre-merge-review` followed by your code.

## Tests run

| Test | Result |
|---|---|
| SQL injection in login code | Caught, Major, "Do not merge" |
| Page numbers starting at 1 | Caught, fix and test suggested |
| Safe cart total | Merge, no false alarms |
