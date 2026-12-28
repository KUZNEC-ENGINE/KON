# KON — Kova Object Notation v0.1.0

[![Kova 0.3.2](assets/kova-version.svg)](https://github.com/kovalang-org/kova)

Portable, dependency-free library written in [Kova](https://github.com/kovalang-org/kova) 0.3.1 for the [KUZNEC ENGINE](https://github.com/KUZNEC-ENGINE) project. The native CLI checks, formats and compacts .kon documents. No evaluation, I/O or resource loading occurs during parsing. [Kova for Zed](https://github.com/KUZNEC-ENGINE/kova-zed) provides KON syntax highlighting and language-server integration.

## Example

```kon
Scene {
    name: "Forest",
    entities: [
        Entity {
            id: "tree_01",
            position: Vec3(2.0, 0.0, 5.0),
            mesh: Resource("tree.glb"),
        },
    ],
}
```

See [the full example](examples/forest.kon) and [the specification](KON_SPEC.md).

## Grammar (v0.1)

- document = value EOF
- value = object | array | tuple | symbol | string | integer | float | true | false | null
- object = [qualified-name] "{" [field {"," field} [","]] "}"
- field = identifier ":" value
- array = "[" [value {"," value} [","]] "]"
- tuple = qualified-name "(" [value {"," value} [","]] ")"
- identifier = ASCII letter or underscore, then ASCII letters, digits or underscores
- qualified-name = identifier {"." identifier}
- Numbers: signed decimal i64 or finite decimal f64 with decimal point or exponent.
- Strings: UTF-8 bytes between double quotes, escapes backslash, quote, n, r, t, 0. Literal control bytes below 32 rejected.
- Line comments //, trailing commas, whitespace. Duplicate keys, trailing data and excessive nesting (>64) rejected. Names are case-sensitive.
- Type names/symbols are declarative tags. Application schema validation, field defaults, automatic struct reflection, resolution of asset references, and a binary export codec are future layers.

## CLI

    kova test --release
    kova build --release
    kova-out/release/kon.exe check examples/forest.kon
    kova-out/release/kon.exe fmt examples/forest.kon
    kova-out/release/kon.exe compact examples/forest.kon examples/forest.compact.kon

On Linux and macOS, omit the `.exe` suffix. An output filename writes the formatted document; otherwise stdout. Input is validated before any output is opened. Errors contain a zero-based byte offset. The CLI accepts inputs up to 128 MiB.

## Library

Install in an existing Kova package:

```sh
kova add https://github.com/KUZNEC-ENGINE/KON@0.1.0
```

For a local checkout, add to your package manifest:

    [deps]
    kon = { path = "../KON" }

(adjust the relative path). Import kon. Use kon::parse(own text) for a Document. The root node is index 0; node(i) returns a typed Node, and next points after its descendants. find(parent,key) locates a field, string_at(i) decodes a validated text value, raw(span) returns a borrowed source slice. integer and number contain parsed numeric values (check Kind first). serialize(true) indents, serialize(false) compacts. Comments and original whitespace are omitted, field order preserved. The arena retains its immutable source and decodes escaped strings on access.

Encoder.new() builds a document programmatically; ->object(key,tag), ->array(key), ->tuple(key,tag), ->text, ->integer, ->number, ->boolean, ->symbol, ->nil, ->end and finish(). Empty key is used for root and array/tuple elements. finish validates the constructed document.

kon::preview(source,"entities") returns a reversible snapshot of complete object records in the named root field (array or object), including keys and text. Replace the old snapshot on each update. It reparses the buffer; this is a safe preview prototype, not yet a stateful incremental parser. Incomplete objects remain invisible. Invalid syntax before EOF is reported. The whole document still requires strict parse before commit.

## Benchmark

Ryzen 5 7600, Windows, Kova 0.3.1 release, TOML++ 3.4.0 C++17 GCC 15.2 -O3, Godot 4.8. Same dataset from SceneFormatBench: 100/1,000/10,000 entities with 3 position, 3 rotation, 3 scale numbers, mesh string, visible bool, layer int, stable key. 2 warm-ups + median of 11; all values independently validated and round-trip checked. Run kova-out/release/bench.exe from package root. The repository includes the input fixtures (examples/scene_N.kon); the benchmark generates the pretty and compact output files. 

10,000 entities:

| Format | bytes (readable) | write in RAM ms | parse in RAM ms | file save ms | file load ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| KON | 2569212 | 3.4520 | 7.3979 | 4.4240 | 13.0486 |
| TOML | 1739178 | 72.1006 | 237.208 | 77.3286 | 241.515 |
| TRES | 1749346 | 62.4180 | 55.3560 | 73.0650 | 170.4120 |

KON compact: 1459197 bytes. KON parser produces a typed arena with borrowed string spans; TOML++ and Godot materialize their native dynamic structures; TRES file load includes resource loader. KON memory parse includes source clone. These measurements compare these implementations and workloads, not intrinsic format limits. No cold-storage or runtime GPU/asset loading measurement.

## License

MIT. See [LICENSE](LICENSE).
