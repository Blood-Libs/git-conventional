# Changelog

All notable changes to `git_conventional` (`Blood-Libs/git-conventional`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Error & Span Taxonomy (`error.blood`):** Zero-allocation `@derive(Copy, Eq, Show)` `Range`,
  `Span`, `ErrorKind` (`MissingType`, `InvalidScope`, `MissingDescription`, `InvalidBody`,
  `InvalidFooter`, `InvalidFormat`, `InvalidUtf8`, `TruncatedStream`, `BufferTooSmall`), and
  `ParseError` carrying kind, byte offset, 1-based line number, and offending `Range`.
- **Semantic Types & SIMD Tables (`types.blood`):** `CommitTypeKind`, `CommitType` with canonical
  constants (`FEAT`, `FIX`, `BUILD`, `CHORE`, `CI`, `DOCS`, `PERF`, `REFACTOR`, `REVERT`, `STYLE`,
  `TEST`) and case-insensitive `std.Eq`, `Scope`, `FooterSeparator` (`ColonSpace`, `SpaceHash`),
  `FooterToken`, `Footer`, `Commit`, exact 25-code-point Unicode `White_Space` UTF-8 scanners, and
  zero-false-positive SIMD nibble lookup tables (`TYPE_STOP_*`, `SCOPE_STOP_*`).
- **Zero-Allocation SIMD View Parser & Batch Streams (`view.blood`):** Compact 52-byte
  `@derive(Copy)` `CommitView`, `FooterView`, `FooterIter`, `parse_commit_view`, standalone
  validators (`validate_type`, `validate_scope`, `validate_footer_token`), plus zero-allocation
  batch stream decoders `LengthPrefixedCommitIter` (`u32 LE`) and `DelimitedCommitIter`
  (`git log -z --format=%B`).
- **Owned Parser API (`parser.blood`):** `parse_commit`, `parse_commit_bytes` (with UTF-8
  validation), `CommitView.to_owned`, `parse_commits_nul`, and `parse_commits_length_prefixed`.
- **SemVer 2.0.0 Bump Engine (`semver_bump.blood`):** `BumpLevel` (`None`, `Patch`, `Minor`,
  `Major`), `BumpPolicy` (`strict_spec`, `extended`, `pre_1_0`), `commit_view_bump`,
  `commit_bump`, `compute_bump`, `compute_bump_from_messages`, and zero-allocation
  `compute_bump_from_stream` (`StreamBumpSummary`).
- **Canonical Writer & Changelog Renderer (`writer.blood`):** `FormatOptions`, `CommitWriter`,
  `format_commit`, `format_commit_with`, zero-allocation `format_commit_into` /
  `format_commit_view_into`, and grouped Markdown `render_changelog` / `render_changelog_with`.
- **Verification Suite:** 43 tests across `parser_tests.blood`, `writer_bump_tests.blood`, and
  `property_tests.blood` covering the full upstream `git-conventional 1.1.0` test suite,
  Conventional Commits v1.0.0 edge cases, `@budget(max_heap_allocs: 0)` proofs, `std.Tape`
  round-trip / differential / SemVer monotonicity properties, and arbitrary-byte zero-trap fuzzing.
