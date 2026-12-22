# zowek

CSV dialect sniffer tool: zowek inspects a delimited text file and reports which separator, quoting rule and line ending it was written with.

## Why guessing matters

Exports from spreadsheet software in one country use semicolons while the same program elsewhere emits commas. A loader that assumes the wrong one does not crash; it quietly produces a single enormous column and lets you discover that in production. zowek answers the question before the import runs.

## Running it

```sh
python3 zowek.py orders.csv
python3 zowek.py --rows 500 --json exports/*.tsv
```

The default sample is the first two hundred records, which is enough for most files and keeps memory flat on very large ones.

## What the report contains

- The delimiter, chosen from comma, tab, semicolon and pipe.
- The quote character and whether embedded quotes are doubled or backslash escaped.
- The line terminator, including the unpleasant case of a mixture.
- Whether the first record looks like a header rather than data.
- A confidence figure between zero and one.

## How it decides

Each candidate delimiter is tried against the sample with a small state machine that respects quoting. The candidate whose field count stays most consistent across records wins, with ties broken by the higher field count. Lines inside a quoted value are folded into their record, so an address column with embedded newlines does not spoil the statistics. The header guess compares the types found in row one with those below it: a text label sitting above a column of numbers is strong evidence.

## Limits

Fixed width files are out of scope and will be reported with very low confidence. A file with a single column is genuinely ambiguous, and zowek says so instead of inventing a delimiter. It never rewrites the input. If you want conversion, feed the JSON report to whatever loader you already use.

## Exit codes

Zero means every file was classified with confidence above the threshold, one means at least one file fell below it, and two means a file could not be read at all. The threshold defaults to 0.8 and is set with `--min`.

## Encoding

A byte order mark is honoured when present. Otherwise the sample is decoded as UTF-8 and, failing that, as Windows-1252, and the report names which of the two succeeded so that the loader can be told.

## Interpreting a low score

A weak result usually means a preamble above the real header, such as a title line or an export timestamp, and `--skip 3` steps over it. Trailing summary rows cause the same effect at the other end and are simply outside the sample on long files.

## Using it from a script

With `--json` each file produces one object containing the chosen settings and the runner-up, so a pipeline can refuse anything ambiguous. The runner-up is worth logging. When two delimiters score within a few points of each other, the sample usually contains free text full of punctuation, and a person should look at it once.

## Huge files

Sampling only the top of a file is a trade. If a later section was appended by a different program, the first rows will not reveal it, and `--spread` takes samples from the middle and the end as well. Disagreement between those regions is reported as a warning naming the byte offset where the style appears to change.

## Installation

The tool is a single Python file with no third party imports, so copying it into a repository next to the loader is a perfectly reasonable way to ship it.
