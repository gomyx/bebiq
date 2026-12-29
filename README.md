# bebiq

I wrote bebiq after the third time unix fix in dates and durations broke a release; it is one TypeScript file.

bebiq - unix fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bebiq/releases) and [wiki](https://github.com/gomyx/bebiq/wiki)

## Getting it

```sh
npm install github:gomyx/bebiq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bebiq sample.time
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
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, time zone abbreviations like CST are ambiguous across regions.

## What it catches

- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
bebiq [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
bebiq [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
bebiq [repair] timestamp #3: the IANA time zone database changes several times a year
bebiq [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
bebiq [pass] timestamp #5: adding a month to January 31 has no single right answer
bebiq [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
bebiq [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
bebiq [pass] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
