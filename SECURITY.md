# Security policy

## Reporting a vulnerability

Report vulnerabilities privately through GitHub:
[open a security advisory](https://github.com/syz51/ireval/security/advisories/new).
Please do not open a public issue, pull request or discussion for them.

Include what an attacker can do, the affected command or input, the version or commit
(`ireval --version`), and minimal steps to reproduce. Synthetic qrels and run excerpts are
enough.

This is a one-maintainer project. Expect an acknowledgement within a week, and a fix or a
plan once the report is confirmed. You will be credited in the advisory unless you ask not
to be.

## Supported versions

Only the latest release, and `main`, get fixes while the project is pre-1.0.

## Scope

`ireval` reads local `research.toml` files and TREC or JSON Lines qrels and run files,
writes tables, CSV, JSON, or JSON Lines (`rf.finding/1`) to standard output and standard
error, and makes no network requests. Issues involving panics or unbounded memory/CPU
blowups on crafted qrels, runs, or config files, malformed CSV/JSON escaping, or silent
corruption of evaluation results outside the documented `trec_eval` semantics are in scope.
