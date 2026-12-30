| Q             | A
| ------------- | ---
| Branch?       | 7.4
| Bug fix?      | yes
| New feature?  | no
| Deprecations? | no
| Issues        | -
| License       | MIT

`title(true)` finds the start of a word with `\b.`. In the PCRE versions that PHP 8.2 and 8.3 bundle, `\w` doesn't match combining marks, so there is a word boundary between a mark and the next letter, and that letter is uppercased (with `u()`, this happens for the marks that have no precomposed form):

| | before | after
| --- | --- | ---
| `u('за́мок двери')->title(true)` | `За́Мок Двери` | `За́мок Двери`
| `u('ŞEHİR')->lower()->title(true)` | `Şehi̇R` | `Şehi̇r`

Since PCRE2 10.43, `\w` matches non-spacing marks, so with the version bundled in PHP 8.4 only spacing and enclosing marks are still affected. Similar to #71027.
