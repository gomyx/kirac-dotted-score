# kirac-dotted-score

I wrote kirac-dotted-score after the third time dotted score in TOML files broke a release; it is one Python file.

kirac-dotted-score - dotted score for TOML files, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about dotted score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/kirac-dotted-score/releases) and [wiki](https://github.com/gomyx/kirac-dotted-score/wiki)

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m kirac-dotted-score sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/kirac-dotted-score
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
kirac-dotted-score [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
kirac-dotted-score [note] table #2: inline tables cannot span multiple lines in TOML 1.0
kirac-dotted-score [note] table #3: a table cannot be defined twice, even with the same keys
kirac-dotted-score [pass] table #4: integers are 64-bit, so larger values must be strings
kirac-dotted-score [note] table #5: local date-times carry no offset and are easy to misread as 
kirac-dotted-score [pass] table #6: dotted keys and table headers can define the same table in c
kirac-dotted-score [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
kirac-dotted-score [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
kirac-dotted-score [note] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
