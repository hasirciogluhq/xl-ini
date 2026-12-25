# xl-ini

INI files for [xlang](https://github.com/hasirciogluhq/xlang) that keep their comments and order when they are changed.

[![ci](https://github.com/hasirciogluhq/xl-ini/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-ini/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-ini
xl pkg install
```

## Usage

```xlang
from "std" import print, println, String
from "github.com/hasirciogluhq/xl-ini" import parseIni

@entry fn main() -> i32 {
    local text = String("; who may connect\n[server]\nhost = localhost\nport = 8080\n")
    local config = parseIni(&text).unwrap()
    println("{}:{}", &config.getOr("server", "host", "0.0.0.0"), config.getI64("server", "port").unwrapOr(80))

    config.set("server", "host", "example.com")
    print(&config.toText())         // the comment is still there
    return 0
}
```

`loadIni(&path)` and `config.save(&path)` do the same with a file. Both readers return a `Result`; its `IniError` has the `line`
(from 1, or 0 when the file could not be read) and a `message`.

| Read | |
|---|---|
| `get(section, key)` | `Option<String>` |
| `getOr(section, key, fallback)` | `String` |
| `getI64`, `getF64`, `getBool` | an `Option`, `None` when the value is missing or is something else |
| `getAll(section, key)` | every value of a key that is there more than once |
| `has(section, key)`, `hasSection(section)` | |
| `sections()`, `keys(section)` | the names in order |

| Change | |
|---|---|
| `set(section, key, value)` | changes the value or adds the key, and the section if needed; false when an INI file cannot hold the name |
| `add(section, key, value)` | adds another pair with the same key |
| `remove(section, key)`, `removeSection(section)` | false when there was nothing to remove |

### The format

There is no standard for INI files. This reader takes:

- `key = value` and `key: value`. Spaces around both sides are dropped, and names are case-sensitive.
- Pairs before the first section, which belong to the section `""`.
- Comment lines that start with `;` or `#`. With `parseIni(&text, true)` or `loadIni(&path, true)` a `;` or `#` behind a space also
  ends a value; without it, it is part of the value.
- Values in quotes. In `"..."`, `\n`, `\r`, `\t`, `\"` and `\\` are escapes; in `'...'` nothing is. `set` writes quotes when a value needs
  them.
- A section or key that is there more than once: `get` takes the last value, `getAll` gives all of them.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
