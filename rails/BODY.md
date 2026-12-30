### Motivation / Background

Fixes #46514.

This Pull Request has been created because `highlight` matches the phrases against the sanitized text, where `&`, `<` and `>` are written `&amp;`, `&lt;` and `&gt;`. A short phrase can match inside such a character reference, and the result shows the reference as literal text:

```ruby
highlight("Tom & Jerry", "a")
# Before: "Tom &<mark>a</mark>mp; Jerry"   (displayed as "Tom &amp; Jerry")
# After:  "Tom &amp; Jerry"

highlight("1 < 2 times", "t")
# Before: "1 &l<mark>t</mark>; 2 <mark>t</mark>imes"
# After:  "1 &lt; 2 <mark>t</mark>imes"
```

It happens with search-as-you-type queries like "a", "am", "t" or "g" on any text that has `&`, `<` or `>`, and with the references of the text itself when `sanitize: false` is used.

### Detail

This Pull Request changes the pattern when the text has an ampersand: an alternative consumes a character reference that no phrase matches from its first character, and such a reference is returned as it is, for the `:highlighter` option and for a block. A phrase can still match a whole reference (`highlight("> 1", "&gt;")`, already tested) or text that contains one (`/\S+/` on `Q&A`).

The alternative is the last group of the pattern, named when a phrase has named groups, so the groups of regexp phrases keep their numbers.

### Additional information

- Not changed: a phrase that starts at the `&` or before it and ends inside the reference. `highlight("Q&A", "&")` gives `Q<mark>&amp;</mark>amp;A` before and after.
- With `sanitize: false`, anything of the form `&name;` is skipped, including names that are not HTML references.
- #46638 tried a negative lookbehind on `&` and was closed as incomplete (`highlight("x & y", "mp")` still matched). That case no longer matches.
- A text without `&` uses the same pattern as before. With `&`, on Ruby 3.3.6: a 2 KB text with three `&amp;` and no match takes 0.06 ms instead of 0.03 ms, and a 1 MB text with 1000 `&amp;` about the same time as before. The worst case I found is a text dense in references: 1 MB where every third word is `&amp;` takes 90 to 120 ms instead of 60 to 70 ms. The time stays linear in the length of the text.
- I compared the old and the new code on 75,000 random texts and phrases, including regexps with numbered and named groups. 11,137 outputs differ, all of them where the old code had a match starting inside a character reference.
- No CHANGELOG entry, like the previous fix of this helper (#61142).

I used AI assistance (Claude) to find and fix this.
