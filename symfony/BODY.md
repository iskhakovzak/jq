| Q             | A
| ------------- | ---
| Branch?       | 7.4
| Bug fix?      | yes
| New feature?  | no
| Deprecations? | no
| Issues        | -
| License       | MIT

`UnicodeString` cuts the start or the end to compare by the byte length of the needle, but a letter and its other case can differ in byte length: `ß` takes 2 bytes and `ẞ` takes 3. With `ignoreCase()`, the comparison then runs on the wrong part of the string:

| | before | after
| --- | --- | ---
| `u('STRAẞE')->ignoreCase()->startsWith('straße')` | `false` | `true`
| `u('Maß.')->ignoreCase()->endsWith('ẞ')` | `true` | `false`
| `u('HAUPTSTRAẞE')->ignoreCase()->ensureEnd('straße')` | `HAUPTSTRAẞEstraße` | `HAUPTSTRAẞE`

The part to compare is now cut by the number of code points of the needle. For these strings, `equalsTo()`, `indexOf()` and `CodePointString` already gave the right result.
