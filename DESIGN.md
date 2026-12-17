# jobiv design notes

These design notes explain why jobiv keeps its explain score report sorted, small and free of runtime dependencies.

Scope: explain score for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A trailing semicolon is optional in some clients and required in others, so the parser treats that case explicitly.
