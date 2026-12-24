# cabob

cabob handles decimal sep for locale identifiers with no configuration and no third-party packages.

cabob - decimal sep for locale identifiers, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/tahuq/cabob
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cabob sample.locale
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.locale"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N locales |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Sorting order depends on locale, not on code point order. On top of that, script subtags like zh-Hant matter more than region for Chinese.

## What it catches

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Number formatting swaps comma and period between locales.
- Plural rules vary: some languages have six plural forms.

## Questions

**Will it modify my locale identifiers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed locale by locale, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing locale get fixed first.

## Notes on locale identifiers

Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing.

## Sample output

```
cabob [repair] locale #1: sorting order depends on locale, not on code point order
cabob [repair] locale #2: script subtags like zh-Hant matter more than region for Chin
cabob [repair] locale #3: BCP 47 tags use hyphens while POSIX locales use underscores
cabob [pass] locale #4: number formatting swaps comma and period between locales
cabob [note] locale #5: plural rules vary: some languages have six plural forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
