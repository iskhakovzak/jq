The language server publishes no diagnostics for a file with characters such as spaces, non-ASCII letters or brackets in its path, as soon as the file has an offense. For example, for `file:///path/with%20spaces/file.rb` it logs this error instead:

```
[server] Error URI::InvalidURIError bad URI(is not URI?): "/path/with spaces/file.rb"
```

This started in 1.79.1. Since #14395 the server decodes the document URI into a real path, so that `.rubocop.yml` is found, but `Diagnostic` parsed that path as a URI again to build the code actions. The Ruby LSP add-on has the same problem independently of that change, because it also passes a decoded path.

`Diagnostic` now gets the URI that the client sent, so the code actions always refer to the same document. Before, a file with an escaped `#` or `?` in its path got code actions for another URI.

`+` failed with the same error, because `decode_www_form_component` turns it into a space. Some clients, such as Neovim, don't escape it. The path now keeps the `+`, which also makes the server find the configuration file in a directory like `c++`.

I tested this on Linux only.

-----------------

Before submitting the PR make sure the following are checked:

* [x] The PR relates to *only* one subject with a clear title and description in grammatically correct, complete sentences.
* [x] Wrote [good commit messages][1].
* [x] Commit message starts with `[Fix #issue-number]` (if the related issue exists).
* [x] Feature branch is up-to-date with `master` (if not - rebase it).
* [x] Squashed related commits together.
* [x] Added tests.
* [ ] Ran `bundle exec rake default`. It executes all tests and runs RuboCop on its own code. (I ran it. One spec fails for me, also on `master`: the MCP one for "permission denied", because my container runs as root. I then ran `internal_investigation` separately, and codespell on the changed files.)
* [x] Added an entry (file) to the [changelog folder](https://github.com/rubocop/rubocop/blob/master/changelog/) named `{change_type}_{change_description}.md` if the new code introduces user-observable changes. See [changelog entry format](https://github.com/rubocop/rubocop/blob/master/CONTRIBUTING.md#changelog-entry-format) for details.

[1]: https://chris.beams.io/posts/git-commit/
