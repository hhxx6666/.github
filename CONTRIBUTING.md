# Contributing

Thank you for your interest in contributing to `hhxx6666` projects!

## Core principles

- **Zero unnecessary runtime dependencies**: Keep tools runnable offline with standard libraries wherever possible.
- **Reproducible, self-contained tests**: Every bug fix or format preset should ship with an offline regression test.
- **Keep Git history lean**: Never commit large generated frames, rendered reports, or binary captures. Generate fixtures by script or attach large sample bundles to GitHub Releases.

## Before opening a pull request

Run the repository's lint and test suites locally:

- **JavaScript / Node.js repositories** (`railtrace`, `tracelab-csv`, `weiqi-ai`, `glanceproof`):
  - `npm run lint`
  - `node --test` (or `npm test`)
  - For `weiqi-ai`: run `npm run build` and confirm `git diff --exit-code -- index.html`
- **Python repositories** (`faultreplay-agent`, `upgrade-rehearsal`, `touch-to-act`):
  - `ruff check .` (or the directories configured in CI)
  - `python -m pytest -q` (or `python -m unittest -v` for `touch-to-act`)

## Reporting unsupported hardware / log formats

Use the repository's **Format Support** Issue Form and attach a minimal anonymized sample (10–15 lines), delimiter/encoding/time unit details, and the exact command and error output. Never upload secrets, credentials, or private personal data.
