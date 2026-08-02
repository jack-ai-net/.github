# Security Policy

## Reporting a vulnerability

Please do **not** open a public issue for a security problem.

Use GitHub's private vulnerability reporting on the affected repository
(Security → Report a vulnerability), or contact the maintainers through
[jack-ai.net](https://jack-ai.net).

Include what you found, how to reproduce it, and what an attacker could do with
it. We'll acknowledge within a few days.

## Scope note

Our MCP servers run locally and hold API keys supplied by the user. Anything
that could leak such a key — into logs, error messages, or network requests —
is in scope and treated seriously.
