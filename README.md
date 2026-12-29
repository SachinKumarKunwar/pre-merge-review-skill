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

**Verdict:** Do not merge

**Findings:**

- **Severity:** Critical
- **Line:** 3
- **Input that triggers it, and what goes wrong:** A `name` value containing SQL syntax can alter the query, enabling SQL injection and potentially exposing or modifying database data.
- **Smallest fix:** Use a parameterized query, such as `db.execute("SELECT * FROM users WHERE name = ?", (name,))` (adjust placeholder syntax for the database driver).
- **Test that fails before the fix and passes after:** Pass a name containing a SQL injection payload and verify the query returns only rows matching that literal name and does not expose other users.

**Not checked:** The database driver's parameter syntax and existing test coverage.

## Install

1. Copy `pre-merge-review/SKILL.md` into `~/.agents/skills/pre-merge-review/SKILL.md`.
2. Restart Codex, then type `$pre-merge-review` followed by your code.

## Tests run

| Test | Result |
|---|---|
| SQL injection in login code | Caught, Critical, "Do not merge" |
| Page numbers starting at 1 | Caught, fix and test suggested |
| Safe cart total | Merge, no false alarms |
