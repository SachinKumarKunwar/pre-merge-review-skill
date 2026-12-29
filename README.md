**Verdict:** Do not merge

**Findings:**

- **Severity:** Critical
- **Line:** 3
- **Input that triggers it, and what goes wrong:** A `name` value containing SQL syntax can alter the query, enabling SQL injection and potentially exposing or modifying database data.
- **Smallest fix:** Use a parameterized query, such as `db.execute("SELECT * FROM users WHERE name = ?", (name,))` (adjust placeholder syntax for the database driver).
- **Test that fails before the fix and passes after:** Pass a name containing a SQL injection payload and verify the query returns only rows matching that literal name and does not expose other users.

**Not checked:** The database driver's parameter syntax and existing test coverage.
