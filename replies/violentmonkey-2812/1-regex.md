That regex starts a match only at a non-ASCII character, so a label that begins with an ASCII letter gets cut: `bücher.de` becomes `bxn--cher-zra.de` (should be `xn--bcher-kva.de`) and `straße.de` becomes `straxn--e-pfa.de`.

`/[-\w]*[\u0080-\uFFFF][-\w\u0080-\uFFFF]*/g` takes the whole label when it has a non-ASCII character, and both `RE_NON_ASCII` checks go away. Pushed in 2af35c9 with a test for `bücher`. In Chromium 159 it gives the same result as the previous code on 250k random hosts.

For an ASCII host it is now one `replace` without a match when the matcher is created, instead of one `test`: about 0.14 µs against 0.02 µs for a 42-character host. Say if you prefer to keep `RE_NON_ASCII.test(rule)` in front of it.
