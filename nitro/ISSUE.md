> **This report is automated.** An AI agent (Claude) working on my account found this by testing links with special characters, reproduced it and wrote this text. It was not hit in a production project. I am opening an issue and not a pull request because of your rule for automation.

### Environment

nitro 3.0.26122300 (the code is the same on `main` at f247103a), Node.js v22.24.0, Linux, preset `static`.

### Reproduction

Two files in an empty folder, then `npm i nitro@3.0.26122300` and `npx nitro build`:

`server.ts`

```ts
export default {
  fetch(req: Request) {
    const { pathname } = new URL(req.url);
    const body = pathname === "/" ? `<a href="/tags/c%23">c#</a>` : `rendered ${pathname}`;
    return new Response(`<!DOCTYPE html><html><body>${body}</body></html>`, {
      headers: { "content-type": "text/html" },
    });
  },
};
```

`nitro.config.ts`

```ts
export default { preset: "static", prerender: { crawlLinks: true, routes: ["/", "/tags/c%2B%2B"] } };
```

The files in `.output/public` then contain:

```
tags/c%23/index.html:     rendered /tags/c%2523
tags/c%2B%2B/index.html:  rendered /tags/c%252B%252B
```

### Describe the bug

A prerendered route with a percent-encoded reserved character (`;/?:@&=+$,#`), such as a tag page for "c#" or "c++" or a slug with `%2F`, is requested under a different path than the one that was linked or configured. The `%` of the escape is encoded again, so the handler gets the tag `c%23` instead of `c#` and renders the wrong page or a 404. Query strings are affected too (`?q=a%26b` is requested as `?q=a%2526b`).

Expected: `/tags/c%23` is requested as `/tags/c%23`.

The cause is in `src/prerender/prerender.ts`: the route goes through `decodeURI()`, which keeps the escapes of reserved characters, and then through `encodeURI()`, which turns their `%` into `%25`. Other escapes (`%C3%A9`, `%20`, `%25`) survive the round trip.

### Additional context

Replacing `encodeURI(routePath)` with this helper, called with the path before it is decoded (`crawledPath || route`), fixes both cases, and the prerender tests pass:

```ts
// Escapes of the reserved characters (`;/?:@&=+$,#`), which `decodeURI` keeps
const RESERVED_ESCAPE_RE = /(%(?:2[346BCF]|3[ABDF]|40))/i;

export function encodeRoute(route: string): string {
  return route
    .split(RESERVED_ESCAPE_RE)
    .map((part, i) => (i % 2 ? part : encodeURI(decodeURI(part))))
    .join("");
}
```

It has to use the original path, because after `decodeURI()` `/c%23` and `/c%2523` are the same string.

This does not change the name of the written file (`tags/c%23/index.html`). Nitro's own server finds it for `/tags/c%23`, a plain static file server does not.

A patch with a unit test is ready if you want to use it.
