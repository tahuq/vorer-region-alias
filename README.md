# vorer-region-alias

vorer-region-alias validates locale identifiers for region alias and reports problems in a stable, sortable format.

Region alias checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about region alias
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vorer-region-alias/releases) and [wiki](https://github.com/tahuq/vorer-region-alias/wiki)

## The problem

BCP 47 tags use hyphens while POSIX locales use underscores. That alone justifies a check. Add the fact that script subtags like zh-Hant matter more than region for Chinese.

## Setup

```sh
pip install git+https://github.com/tahuq/vorer-region-alias
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vorer-region-alias sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Checks

- Plural rules vary: some languages have six plural forms.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[WARN] vorer-region-alias locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] vorer-region-alias locale=2 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] vorer-region-alias locale=3 plural rules vary: some languages have six plural forms
[WARN] vorer-region-alias locale=4 sorting order depends on locale, not on code point order
[FIXABLE] vorer-region-alias locale=5 number formatting swaps comma and period between locales
[OK] vorer-region-alias locale=6 fallback chains decide what a user sees when a translation i
[FIXABLE] vorer-region-alias locale=7 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] vorer-region-alias locale=8 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
