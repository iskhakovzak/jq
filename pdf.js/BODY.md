## Summary

A non-ASCII file name that is split over RFC 2231 continuations in the `Content-Disposition` header was only partly decoded:
`filename*0*=UTF-8''%D0%BE%D1%82; filename*1*=%D1%87%D1%91%D1%82.pdf` gave `отÑÑÑ.pdf` instead of `отчёт.pdf`.

## Root cause

The charset is only given in the first segment but applies to all extended segments (RFC 2231 section 4.1).
`rfc2231getparam` converted only segment 0 and left the others as raw bytes; that conversion also turns off `fixupEncoding`.

The segments are now joined and decoded once with the charset of the first one, as Firefox does in
`netwerk/mime/nsMIMEHeaderParamImpl.cpp`. Two things follow from that: raw 8-bit bytes in a non-extended later segment
(`filename*1="..."`) are decoded with that charset too, and if the bytes do not fit the charset the whole value goes
through `fixupEncoding`, as it already does for `filename*=`. Continuations without a usable charset (none, empty or
unknown) and ASCII-only values give the same result as before.

## Testing

Node.js 22 only, after `TESTING=true npx gulp lib-legacy`:

- new expectations on the unpatched code: `network_utils_spec.js` → `21 specs, 1 failure` (the UTF-8 and the windows-1251 names);
- with the fix: `network_utils_spec.js`, `fetch_stream_spec.js` and `node_stream_spec.js` → `30 specs, 0 failures`;
- `npx eslint` and `npx prettier --check` on the two touched files: clean.

Not run: the browser unit tests and the full `gulp test` / `gulp lint`.

There is no user report behind this; I found it while checking how non-ASCII file names from this header are handled.

I prepared the analysis, patch and tests with the help of an AI assistant (Claude).
