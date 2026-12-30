| Q             | A
| ------------- | ---
| Branch?       | 7.4
| Bug fix?      | yes
| New feature?  | no
| Deprecations? | no
| Issues        | -
| License       | MIT

`ascii()` maps letters such as `Đ` and `đ` to ASCII before it runs ICU's `Any-Latin` transliterator. ICU turns the Cyrillic letters `Ђ` and `ђ` into exactly these two, and then only `iconv()` is left to convert them. Since #60233, `iconv()` always runs with the `C` locale, and glibc gives `?` for them there:

| | before | after
| --- | --- | ---
| `u('Ђорђе Ђоковић')->ascii()` | `?or?e ?okovic` | `Dorde Dokovic`
| `(new AsciiSlugger())->slug('Ђорђе Ђоковић')` | `or-e-okovic` | `Dorde-Dokovic`

This runs the `latin-ascii` map once more, right before `iconv()`. It also fixes other letters that were lost the same way, such as the Thai `ใ` and the Urdu `ھ`. Existing slugs only change where a letter was lost before.
