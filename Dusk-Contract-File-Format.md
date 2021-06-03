This document describes the binary encoding of the Dusk Smart Contract files.

## File Format
| Field | Type | Description |
| ----- |  ----- | ----- |
| magic number | `u32` |  Magic number `0x6b736400` ('\0dsk') |
| version | `u32` | Version number, `0x1` |
| contract | `[u8]` | [zstd](https://github.com/facebook/zstd) compressed [Contract](#contract-uncompressed) |

### Contract (Uncompressed)

| Field | Type | Description |
| ----- |  ----- | ----- |
| metadata length | `varint` | Metadata's length (`0 < n < 2^128 - 1`)
| metadata | `[u8]` | [Metadata](#metadata-json) |
| WASM | `[u8]` | Contract WebAssembly bytecode |

#### Metadata (JSON)

| Field | Type | Description |
| ----- |  ----- | ----- |
| version | `String` | Metadata's version in [SemVer](https://semver.org/)  |
| contract | `Object` | [Contract information](#contract-information-json) |

#### Contract Information (JSON)

| Field | Type | Description |
| ----- |  ----- | ----- |
| name | `String` | Contract's name  |
| version | `String` | Contract's version in [SemVer](https://semver.org/)  |
| authors | `Array<String>` | Contract's Authors  |
| types | `Object` | reserved, TBD |
| methods | `Object` | reserved, TBD |

#### Example

```json
{
  "version": "0.1.0",
  "contract": {
    "name": "test",
    "version": "0.1.0-rc.1",
    "authors": [
      "Dusk Network <dev@dusk.network>"
    ],
    "types": {},
    "methods": {}
  },
}
```

## Parsing and validation

1. Read the first 8 bytes as `u64` in LE, assert is equals to `0x6b73640001000000`
2. Read until the EOF (`buffer`)
3. Assert the `buffer` is not empty
4. Assert the `buffer` is compressed with `zstd`
5. Uncompress `buffer` (`uncompressed`)
6. Read the next `varint` from `uncompressed`, assert is greater than zero (`len`)
7. Read the next `len` bytes from `uncompressed`, assert is valid JSON
8. Parse JSON, assert is a valid [Metadata](#metadata-json)
9. Read until `uncompressed` EOF (`WASM`)
10. Assert `WASM` is a valid WebAssembly

