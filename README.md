# dibeq

dibeq is a Python utility that inspects archives for symlink entry issues and returns a precise exit code.

dibeq - symlink entry for archives, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

Background. Entries with ../ in the name can write outside the target directory (zip slip). On top of that, ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Running it

```sh
python -m dibeq sample.zip
```

From code:

```python
from main import run

code = run(["--write", "sample.zip"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A small archive can expand to a huge size (decompression bombs).
- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.
- Timestamps in zip have two-second resolution and no time zone.

## Getting it

```sh
pip install git+https://github.com/tahuq/dibeq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N entrys |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on archives

Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone.

## Sample output

```
dibeq [pass] entry #1: entries with ../ in the name can write outside the target di
dibeq [note] entry #2: ZIP file names have no fixed encoding unless the UTF-8 flag 
dibeq [pass] entry #3: a small archive can expand to a huge size (decompression bom
dibeq [note] entry #4: the central directory at the end of a zip is the authoritati
dibeq [pass] entry #5: tar stores Unix permissions and owners that zip usually does
dibeq [repair] entry #6: timestamps in zip have two-second resolution and no time zon
dibeq [repair] entry #7: entries with ../ in the name can write outside the target di
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- main: work in progress.
