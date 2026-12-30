## Summary

The message of an uncaught error is cut off at its first NUL character:

```console
$ jq -n '"x\u0000y\u0000z" | error' 2>&1 | tr '\0' '.'
jq: error (at <unknown>): x
```

With this change the whole message is written:

```console
$ jq -n '"x\u0000y\u0000z" | error' 2>&1 | tr '\0' '.'
jq: error (at <unknown>): x.y.z
```

`halt_error` and `try ... catch` already keep the whole string, so only the last step, printing the uncaught error, lost data.

## Root cause

`process()` in `src/main.c` printed a string error message with `fprintf(stderr, "jq: error (at %s): %s\n", ...)`. `%s` stops at the first NUL, but a jq string can contain NUL.

## Changes

- `src/main.c`: build the line (`jq: error (at ...): `, the message, a newline) as a jv string and write it with one `priv_fwrite()` and its byte length, as the `halt_error` branch a few lines above does. The line is still written with a single `write(2)`, so error lines of concurrent jq processes that share a stderr do not interleave more than before. If the line cannot be built because it would exceed the string length limit, `<value too large>` is printed instead of the message, as the non-string branch does.
- `tests/shtest`: two cases next to the `halt_error` NUL check (`-n` with `<unknown>`, and an input from stdin with `<stdin>:1`) that compare the whole stderr line.

Errors whose value is not a string are unchanged; they are printed as JSON, where NUL is already escaped.

## Reproduction

```sh
jq -n '"x\u0000y\u0000z" | error' 2>&1 | od -c
```

On master (8488216) the output ends in `x \n`; `\0 y \0 z` is missing.

## Testing

Run in a Linux x86_64 container (gcc 13, glibc, dash as `/bin/sh`); not run on macOS, BSD or Windows.

- The new `tests/shtest` cases fail with a binary built from master and pass with the change; `tests/shtest` passes completely.
- The other `make check` scripts pass: `tests/jqtest` (667 of 667), `mantest`, `onigtest`, `manonigtest`, `utf8test`, `base64test`, `uritest`, `optionaltest`.
- `strace -e trace=write` shows one `write(2)` for the error line, with and without NUL in the message, as on master.
- Four jq processes writing 20 000 error lines each into one pipe: 80 000 lines, none malformed (same as master).
- 42 invocations were run with a master binary and with the patched one, and stdout, stderr and the exit status were compared byte for byte: string and non-string errors, errors with a file or stdin position, `--seq`, `-e`, `-r`, `-j`, `-C`, `--raw-output0`, `--stream`, `halt_error`, messages of 600 kB and 5 MB, a missing file and a parse error. The only differences are the stderr lines of messages that contain NUL, which are now complete.
- An ASan/UBSan build (jq sources instrumented) reported nothing on 20 invocations of the error path.

On Windows, when stdout and stderr are both a console, the line is now written with `WriteConsoleW()` as `halt_error` output already is; otherwise with `fwrite()`. Not tested on Windows.

## Related issue

None found. #3698 edits the same block (it adds the program location after this line) but does not change how the message is printed.

I prepared this change and its tests with the help of an AI assistant (Claude).
