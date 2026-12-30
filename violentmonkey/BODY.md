`@match *://пример.рф/*` never matches: browsers report the page as `https://xn--e1afmkfd.xn--p1ai/`, and `hostMatcher()` compares that with the host as typed. The same goes for `@exclude-match` and blacklist lines (a domain, `@match`, `@exclude-match`). Chromium's own match patterns accept the Unicode form (checked with an unpacked extension in Chromium 159).

Now `hostMatcher()` converts the non-ASCII labels of the pattern host with `tryUrl()` when the matcher is built. It is done per label so that `*`, `*.`, `.tld` and the port never reach `URL`. An ASCII pattern gets one extra `RegExp#test` at creation; nothing changes per URL.

Not covered: `@include`/`@exclude` globs and regexps, which match the whole URL as text. The MCP tool `scripts_test_match` (`src/background/utils/mcp.js:366`) passes the URL as typed, unlike `scripts_for_url`, so for a URL typed with a Unicode host its answer changes from matched to not matched; `url = parseUrl(url)` there should fix it, say if you want it in this PR. A non-ASCII label made only of digits (`１２３`) is not handled.

The two new tests fail without the change; `jest test/background` (155 tests) and eslint on the two files pass. In a browser, a second independent check of this patch built the MV3 extension from v2.50.8 and from this branch and ran both in headless Chromium 159 with a local server. Before, a script with `@match *://пример.рф/*` did not run on `http://пример.рф/` and `@exclude-match *://сайт.рф/*` did not exclude; after, both work. Not tested in Firefox.

Related: #2149 has IDN in the title but was about Firefox's PDF viewer; I found no issue or PR about a Unicode host in a pattern.

I prepared this with AI assistance (Claude).
