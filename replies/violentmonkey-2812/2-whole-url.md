That works in Node, so jest passes, but not in Chrome, where `URL` percent-encodes `*` in a host:

```js
new URL('http://*.пример.рф').hostname // %2A.xn--e1afmkfd.xn--p1ai
new URL('http://пример.*').hostname    // xn--e1afmkfd.%2A
```

(Chromium 159; Node 22 keeps the `*`.) Then `*.host` and `host.*` patterns stop matching. `tryUrl` also returns null for a host like `пример.123`, so `.hostname` would throw. That is why only the labels go through `URL`; I added a comment about it in 2af35c9. I have not checked Firefox.
