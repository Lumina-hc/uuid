# uuid

Random identifiers for [LuminaLang](https://github.com/Lumina-hc/LuminaLang):
RFC 4122 version 4 UUIDs, short base36 ids and validation helpers.

## Install

```bash
pho add uuid
```

## Usage

```lum
use io::println
use uuid::v4, is_valid, version, short

fn main() i32 {
    let id: string = v4()
    println(id)
    println(is_valid(id))
    println(version(id))
    println(short(8))
    back 0
}
```

```
3f2c...-....-4...-a...-............
true
4
k3x9a2bq
```

## API

| Function | Result |
| -------- | ------ |
| `v4() string` | random version 4 UUID, 36 characters, lower-case hex with RFC 4122 variant bits |
| `nil() string` | `00000000-0000-0000-0000-000000000000` |
| `is_valid(s) bool` | checks `8-4-4-4-12` layout with hyphens at positions 8, 13, 18 and 23 and hex digits elsewhere |
| `version(s) i32` | the version nibble at index 14, or `-1` if invalid |
| `variant(s) i32` | top two variant bits of the clock-seq high byte at index 19 (RFC 4122 variants give `2`), or `-1` if invalid |
| `upper(s) string` | upper-cases `a-f` characters |
| `short(n) string` | `n` random characters from `0-9a-z`; `n <= 0` gives `""`, `n > 128` is clamped to `128` |

Randomness comes from the standard library `random` module, which seeds from the
clock on first use.

## License

Apache-2.0
