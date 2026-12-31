# lexan

lexan exists because lame tally on DNS records kept going wrong in our scripts.

lexan - lame tally for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

It is easy to assume this is solved. It is not: trailing dots make a name absolute; without one it may be completed with a search domain, while a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx lexan sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
lexan [note] record #1: trailing dots make a name absolute; without one it may be co
lexan [pass] record #2: a CNAME cannot coexist with other records at the same name
lexan [note] record #3: TXT records longer than 255 bytes are split into several str
lexan [repair] record #4: wildcard records do not match names that exist with other ty
lexan [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
lexan [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
lexan [pass] record #7: trailing dots make a name absolute; without one it may be co
lexan [note] record #8: a CNAME cannot coexist with other records at the same name
lexan [pass] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lexan only handles lame tally for DNS records. Anything else is left to other tools.
