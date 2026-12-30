| Q             | A
| ------------- | ---
| Branch?       | 7.4
| Bug fix?      | yes
| New feature?  | no
| Deprecations? | no
| Issues        | -
| License       | MIT

With `parse_html: true`, `PseudoLocalizationTranslator` writes an end tag for every element, so `foo<br>bar` becomes `[ƒöö<br></br>ƀåŕ]`. Browsers read `</br>` as another `<br>`, so each line break shows twice.

Void elements now get no end tag. Their child nodes are still written, because `DOMDocument` doesn't know some of them, such as `<wbr>` and `<source>`, as void and puts what follows them inside.
