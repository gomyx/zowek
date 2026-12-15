# zowek

I wrote zowek after the third time duration iso in dates and durations broke a release; it is one TypeScript file.

zowek - duration iso for dates and durations, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/zowek/releases)
- [Wiki](https://github.com/gomyx/zowek/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/zowek
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zowek sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
zowek [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
zowek [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
zowek [pass] timestamp #3: adding a month to January 31 has no single right answer
zowek [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
zowek [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
zowek [note] timestamp #6: the IANA time zone database changes several times a year
zowek [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
zowek [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
zowek [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
