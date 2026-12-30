The "Disable ... for this line" quick fix of the language server often has no effect on a line that already has a directive. For example, on

```ruby
x = "a"; y # rubocop:disable Style/Semicolon -- generated
```

the action for `Style/StringLiterals` adds the cop name to the end of the line, where it becomes part of the reason:

```ruby
x = "a"; y # rubocop:disable Style/Semicolon -- generated,Style/StringLiterals
```

On a line with `# rubocop:todo Style/Semicolon` or `#rubocop:disable Style/Semicolon` it adds a second directive to the same comment, which is ignored and reported by `Lint/CopDirectiveSyntax`.

The code looked for the text ` # rubocop:disable ` in the line. It now finds the comment, reads it with `DirectiveComment`, and adds the cop name to the end of the list of cops. This also means that a string that contains this text is no longer taken for a directive. In that case the action added `,Style/StringLiterals` to the code itself.

If the offense is on a comment line that is itself a directive, the cop name is added to that directive, so it applies to the same lines as the other cops. This was already the case for indented `# rubocop:disable` lines.

Lines with `rubocop:enable`, `rubocop:push` or a `-next` directive get the same edit as before, because the cop name can't be added to those.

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
