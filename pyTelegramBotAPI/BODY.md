## Description

A `ReplyKeyboardMarkup` built with the `keyboard` parameter, as its docstring describes it, cannot be sent:

```python
markup = types.ReplyKeyboardMarkup(keyboard=[[types.KeyboardButton("Yes"), types.KeyboardButton("No")]])
markup.to_json()
# TypeError: Object of type KeyboardButton is not JSON serializable
```

The parameter was added in c14b6c2 (2026-08-21), but `to_dict()` still returns `self.keyboard` as it is. That only works for rows filled by `add()`/`row()`, which store dicts.

`to_dict()` now converts `KeyboardButton` objects, the same place where `InlineKeyboardMarkup` does it. Dicts and strings in the rows are passed through unchanged, and `markup.keyboard` itself is not modified.

Compatibility:

- The JSON for keyboards that could be serialized before (filled by `add()`/`row()`, or rows of dicts/strings/tuples) is byte-identical.
- `to_dict()['keyboard']` is now a new list; tuple rows come back as lists.
- A row that is not a list or tuple is left as it is, so a malformed flat keyboard such as `keyboard=['Yes', 'No']` is not silently regrouped into letters. A `keyboard` that is not a list of rows at all is still not supported.

## Describe your tests

Added to `tests/test_types.py`: constructor rows of `KeyboardButton` objects, a mixed row (object, dict, string), rows of dicts and strings, constructor keyboard followed by `add()`/`row()`, and a flat list that must stay as it is.

- Without the fix, 3 of the 5 new tests fail with the `TypeError` above.
- Full suite as in CI (`cd tests && python -m pytest -q`): 830 passed, 100 skipped on Python 3.11.18, 3.12.3 and 3.13.18. Unpatched master gives 825 passed, 100 skipped on 3.13.18. The skipped tests need a bot token; nothing was run against the Telegram API.
- A script printing `to_json()` for 22 ways of filling the markup gives identical output before and after.

Not run: Python 3.14, 3.15 and PyPy.

Python version: 3.11.18, 3.12.3, 3.13.18

OS: Ubuntu 24.04.5 LTS (Linux container)

## Checklist:
- [ ] I added/edited example on new feature/change (if exists) — not applicable: bug fix, and no example passes `keyboard=` to `ReplyKeyboardMarkup`
- [x] My changes won't break backward compatibility
- [ ] I made changes both for sync and async — not applicable: only `telebot/types.py` changes, which sync and async share

I prepared this fix and its tests with AI assistance (Claude) and checked them with the commands above.
