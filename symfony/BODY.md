| Q             | A
| ------------- | ---
| Branch?       | 7.4
| Bug fix?      | yes
| New feature?  | no
| Deprecations? | no
| Issues        | -
| License       | MIT

The `Url` constraint accepts combining marks (`\pM`) in the host and in the path, but not in the query string or in the fragment. So `http://www.example.com/คนแซ่ลี้/` is valid while `http://www.example.com/?q=คนแซ่ลี้` and `http://www.example.com/#คนแซ่ลี้` are not, and the same happens with every script whose words contain marks (Thai, Devanagari, Arabic with vowel signs, decomposed Latin or Cyrillic). This adds `\pM` to the query and fragment classes, as #57905 did for the path. `\pS` is left out because it also contains `<`, `>`, `^`, `` ` `` and `|`, which #70941 removed from the host.
