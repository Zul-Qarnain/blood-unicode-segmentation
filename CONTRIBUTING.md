# Contributing to blood-unicode-segmentation

Thanks for your interest in contributing! Issues and pull requests
are welcome.

## Before you push

- Keep all example and test data obviously fake. Never commit real
  personal data.
- Run the full check suite and make sure it is green:

  ```sh
  blood check && blood lint && blood test
  blood run unicode_segmentation.examples.count_and_truncate.main
  ```

- Behaviour must keep matching Rust `unicode-segmentation`
  1.14.0 / UAX #29 semantics, including edge cases and the
  documented limits in the README. If you change behaviour,
  add or update tests (prefer the Rust crate's or Unicode's
  own vectors) and note it in `CHANGELOG.md`.
- Never edit `src/tables.blood` or
  `tests/unicode_vectors.blood` by hand. Regenerate the
  tables with `python3 tools/generate_tables.py` and commit
  the result.
- Blood is pre-alpha: pin versions and expect breakage. This
  package is pinned to Blood 0.0.26 and declares `caps: []` —
  keep it that way; no host access and no dependencies.
- Write examples, tests and docs in English so everyone can follow.
