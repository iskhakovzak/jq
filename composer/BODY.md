`composer init` guesses the default package name from the directory name and the user name. `sanitizePackageNameComponent()` strips leading and trailing `_`, `.` and `-` in the same pass that removes the characters a package name cannot contain, so a separator that only becomes first or last once those characters are gone is kept. The guessed name is then rejected by `init` itself:

```
$ mkdir my-проект && cd my-проект && composer init -n
The package name zak/my- is invalid, it should be lowercase and have a vendor name, ...
```

The same happens for `проект-app` (`zak/-app`) or `my-app - копия` (`zak/my-app-`), and in interactive mode the invalid name is offered as the default and refused again on Enter. This is a follow-up to the fix for #12276 (8d8f4e8ab), which added the sanitizing.

The invalid characters are now removed first and the separators trimmed afterwards. The new test fails on main with `The package name vendor-name_/-foo_bar- is invalid`. A name made only of invalid characters (`проект`) still gives an empty component, this is not changed here.

Tested on Linux with PHP 8.3 only.

I prepared this with the help of an AI assistant (Claude).
