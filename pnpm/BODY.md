## Summary

`ParsedSemverRange::parse` returns `None` for a hyphen range whose upper bound is a wildcard (`1.2.3 - x`, `1 - *`) or lies below its lower bound (`3 - 2`), although `is_valid_semver_range` accepts both. It passes the hyphen range to `Range::parse`, which reports no valid range for them. npm reads the first as `>=1.2.3` and the second as a range that matches nothing.

What a user sees, with pnpm 12.31.0 and `"is-number": "^7.0.0"` as the dependency:

```yaml
overrides:
  'is-number@6 - x': '6.0.0'
  'is-number@^7.0.0': '7.0.0'
```

pnpm installs 6.0.0 and warns that the two overrides match "just as specifically". With `is-number@>=6` in place of the hyphen range it installs 7.0.0, and pnpm 11.29.1 installs 7.0.0 for both spellings. The selector with the hyphen range falls back to `SelectorBound::NonSemver`, so the narrower override no longer outranks it.

The hyphen range is now read by `parse_strict_semver_range`, which already desugars it the way npm does. `Range::parse` also accepted a hyphen range with `=` before a bound and misread it (`1 - =x` as `>=1.0.0 <2.0.0-0`). These ranges get npm's reading too, so a few answers change from `true` to `false`. `pnpm audit --fix` compares advisory ranges through the same function and gets the same reading.

Testing: two unit tests in `subset/tests.rs` fail without the change and pass with it; `cargo test -p pnpm-semver-include-prerelease` (37 tests) and `cargo clippy -p pnpm-semver-include-prerelease --all-targets -- --deny warnings` pass on Linux x64. 60,000 random range pairs were compared before and after the change against `semver.satisfies` from semver 7.8.6 over a grid of versions: every answer that changed moved to npm's, except two pairs whose dominating range holds a `*` alternative next to a prerelease one. npm collapses such a union to `*`, the subset check does not, and that was already so before this change (`is_semver_subset(">2.3.2-alpha.1 >=1", "* || ^2.3.2-1")` is `true` on `main`). It is not addressed here.

Not run: the `pnpm-package-manager` and `pnpm-cli` tests, `typos`, Vale, and the workspace-wide check and lint. The override scenario was reproduced with the released binaries only. `satisfies_safe` in `audit/version_ranges.rs` parses with `Range::parse` as well and still matches nothing for `1 - *`. It is left alone.

## Checklist

- [x] Added a changeset (`pnpm changeset`) if this PR changes any published
  package. Keep it short and written for pnpm users — it becomes a release note.
- [x] Added or updated tests.

---
Written by an agent (Claude Code, claude-fable-5-2).
