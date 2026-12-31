# wihes

wihes checks DNS records for svcb grade problems and prints a short, stable report you can diff in CI.

wihes - svcb grade for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx wihes sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
wihes [pass] record #1: wildcard records do not match names that exist with other ty
wihes [repair] record #2: trailing dots make a name absolute; without one it may be co
wihes [note] record #3: a CNAME cannot coexist with other records at the same name
wihes [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
wihes [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
wihes [pass] record #6: TXT records longer than 255 bytes are split into several str
wihes [note] record #7: wildcard records do not match names that exist with other ty
wihes [repair] record #8: trailing dots make a name absolute; without one it may be co
wihes [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wihes only handles svcb grade for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
