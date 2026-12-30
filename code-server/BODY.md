There is no existing issue for this; the fix is one line.

A `--proxy-domain` entry with an uppercase letter never matches. The host from the request headers is lowercased (`getHost()`, and the URL parser in `getCookieOptions()`), but the entries are used as written:

- `--proxy-domain Example.COM`: a request for `8080.example.com` is not proxied and is answered by code-server itself.
- The login cookie is set for the exact host instead of the proxy domain, so it is not shared with the port subdomains.

This is the same kind of mismatch as #8124 for `--trusted-origins`.

The entries are now lowercased in `setDefaults()`, where the leading `*.` is already removed, so the domain proxy, the cookie domain and `VSCODE_PROXY_URI` all get the normalized value. The `{{port}}` and `{{host}}` placeholders are lowercase already. One typed in another case (`{{PORT}}`) was treated as literal text before and is now recognised as the placeholder.

Tests: a parser test in `test/unit/node/cli.test.ts` and a proxy test in `test/unit/node/proxy.test.ts`; both fail without the change. Run on Linux with Node 22.24 (not the Node 24 the project pins):

```
./test/node_modules/.bin/jest --forceExit --coverage=false --testRegex "./test/unit/node/(cli|proxy|http|main).test.ts|./test/unit/node/routes/.*ts"
```

All 10 suites pass. `prettier --check` and `eslint --max-warnings=0` pass on the touched files. Not run: the e2e and integration tests (they need a built VS Code), other platforms.

AI-assisted: I found the bug and drafted the change with Claude; I ran the tests above locally.
