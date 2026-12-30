`format_number`, the `format_*_number` filters and `format_currency` pass the value unchanged to `NumberFormatter::format()` and `NumberFormatter::formatCurrency()`. Since PHP 8.1, passing `null` to these methods is deprecated, so a `null` value, or an undefined variable when `strict_variables` is off, triggers a deprecation on each call:

```twig
{{ product.discount|format_currency('EUR') }}
{# product.discount is null: €0.00 is printed, and PHP reports
   "NumberFormatter::formatCurrency(): Passing null to parameter #1 ($amount) of type float is deprecated" #}
```

The filters now pass `0` when the value is `null`, like the `number_format` filter does with its `(float)` cast. The rendered output is the same as before (`0`, `€0.00`, `zero`, ...), only the deprecation is gone. Other values are passed as before.

The fixtures of both filters get a `null` case; `intl-extra` runs PHPUnit with `failOnDeprecation`, so they fail without the fix.

I found and fixed this with the help of an AI assistant (Claude).
