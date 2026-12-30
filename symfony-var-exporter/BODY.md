| Q             | A
| ------------- | ---
| Branch?       | 7.4
| Bug fix?      | yes
| New feature?  | no
| Deprecations? | no
| Issues        | -
| License       | MIT

`VarExporter::export()` sets the properties of `Exception` and `Error` from the scope of `ErrorException` and `TypeError`. That works for the protected ones. `previous` and `string` are private, so these classes cannot set them:

| exported value | before | after
| --- | --- | ---
| `new \Exception('a', 0, new \LogicException('b'))` | `Error: Cannot access private property Exception::$previous` when the code runs | same as `unserialize()`
| `new \LogicException('a', 0, new \Exception('b'))` | the previous exception is lost, with a "Creation of dynamic property" deprecation | same as `unserialize()`

For example, `PhpFilesAdapter` returns a cached `\LogicException` without its previous exception, and `FilesystemAdapter` keeps it.

Private properties are now set from the scope of the class that declares them, as was already done for `trace`.

Merge-up to 8.1: `Internal/Exporter.php` conflicts, keep the 8.1 version. 8.1 and up use `deepclone_to_array()` and do not have the bug. The new test merges without a conflict.
