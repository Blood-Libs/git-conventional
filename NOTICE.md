# NOTICE

`git_conventional` (`Blood-Libs/git-conventional`) is an independent, clean-room pure Blood
implementation of the official **Conventional Commits v1.0.0** specification, featuring a
SIMD-accelerated zero-allocation view parser (`CommitView`, `FooterIter`, `parse_commit_view`),
zero-copy batch stream iterators (`LengthPrefixedCommitIter`, `DelimitedCommitIter`), SemVer
2.0.0 bump calculation (`BumpLevel`, `BumpPolicy`, `compute_bump`), canonical commit formatting
(`CommitWriter`, `format_commit`, `format_commit_into`, `format_commit_view_into`), and grouped
Markdown changelog generation (`render_changelog`).

## Upstream Reference Studied

- **Project:** `crate-ci/git-conventional` (crate `git-conventional` `1.1.0`)
  - **Repository:** <https://github.com/crate-ci/git-conventional>
  - **Published `1.1.0` Commit SHA (crates.io `.cargo_vcs_info.json`):** `055d262a75bff407b6aff97fa8dce1f06826bf74`
  - **Upstream `main` Commit SHA studied:** `727913fa7263c1d1af1d92139b2289dfa5b4f9af`
  - **Original Authors:** Ed Page (`<eopage@gmail.com>`), Jean Mertz (`<helloworld@rustic.games>`)
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0`

## Specifications Implemented

- **Conventional Commits v1.0.0** (<https://www.conventionalcommits.org/en/v1.0.0/>, CC BY 3.0):
  - Summary syntax: `<type>["("<scope>")"]["!"]":"<whitespace>*<description>`
  - Blank-line separation between summary, free-form multi-paragraph body, and footers
  - Git trailer / RFC 822 footers (`git interpret-trailers`) with `:` / `: ` and ` #` separators,
    including `BREAKING CHANGE:` and `BREAKING-CHANGE:`, multi-line folded footer continuations,
    LF and CRLF line endings, and full Unicode `White_Space` handling
  - SemVer 2.0.0 release bump mapping (`Major`, `Minor`, `Patch`, `None`) with strict, extended,
    and pre-1.0 (`0.y.z`) policies

This repository contains no code copied verbatim from any upstream crate; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the Apache License,
Version 2.0 (see `LICENSE`).
