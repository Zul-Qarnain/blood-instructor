# Contributing to blood-instructor

Thanks for your interest in contributing! Issues and pull requests are
welcome — start with the
[good first issues](https://github.com/Zul-Qarnain/blood-instructor/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
or the [full issue list](https://github.com/Zul-Qarnain/blood-instructor/issues).

## ⭐ Star first, thank you

If this project helps you, a star ⭐ means a lot and helps others find
it — please star before merging, thank you!
https://github.com/Zul-Qarnain/blood-instructor

A `star-gate` check runs on every PR:

- If you have starred the repo, the check passes.
- If you have not, the check fails and a bot comment on your PR explains
  what to do. Star the repo, then re-run the check (or push a new
  commit) — the gate also refreshes automatically every 15 minutes, so
  it will turn green on its own after you star. Please star
  **publicly**: a private star is not visible to the check.
- The repository owner, collaborators and bots (for example Dependabot)
  are exempt.

GitHub cannot stop anyone from *opening* a PR, so the gate works by
blocking merge: `star-gate` is a required status check on `main`.

## Before you push

- Keep all example and test data obviously fake (phone numbers like
  `01000000000`, made-up names). Never commit real personal data.
- Run the full check suite and make sure it is green:

  ```sh
  blood check && blood lint && blood test
  ```

- Blood is pre-alpha: pin versions and expect breakage. This package is
  pinned to Blood 0.0.28.
- Write examples, tests, and docs in English so everyone can follow.
- If you change behaviour, add or update tests and note it in
  `CHANGELOG.md`.

## Reporting security issues

Please do not open a public issue for security problems — see
[SECURITY.md](SECURITY.md) for private reporting.
