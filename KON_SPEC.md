# KON Specification

**Kova Object Notation**, version 0.1.0  
File extension: .kon  
Status: implemented prototype, 2026-12-28  
Reference implementation: this repository, Kova 0.3.1.

## 1. Purpose

KON is a declarative, typed-tag object notation for KUZNEC scenes, resources and configuration. It is designed to be readable by people and coding agents, suitable for version control, and fast to parse. All values are data. A tag, tuple, or resource reference has no executable behavior.

```kon
Scene {
    name: "Forest",
    entities: [
        Entity {
            id: "tree_01",
            position: Vec3(2.0, 0.0, 5.0),
            mesh: Resource("tree.glb"),
            collider: Capsule(0.5, 3.0),
        },
        Light {
            id: "sun",
            rotation: Vec3(-45, 0, 0),
            color: Color(1.0, 0.95, 0.8),
            intensity: 3.0,
        },
    ],
}
```

## 2. Syntax

The following EBNF describes version 0.1. Whitespace and comments can appear between tokens, never within a number, identifier, or string.

```ebnf
document      = value, EOF ;
value         = object | array | tuple | symbol | string
              | integer | float | "true" | "false" | "null" ;
object        = [ tag ], "{", [ field, { ",", field }, [ "," ] ], "}" ;
field         = identifier, ":", value ;
array         = "[", [ value, { ",", value }, [ "," ] ], "]" ;
tuple         = tag, "(", [ value, { ",", value }, [ "," ] ], ")" ;
symbol        = tag ;
tag           = identifier, { ".", identifier } ;
identifier    = ( letter | "_" ), { letter | digit | "_" } ;
letter        = "A" … "Z" | "a" … "z" ;
digit         = "0" … "9" ;
digits        = digit, { digit } ;
integer       = [ "-" ], digits ;
float         = [ "-" ], digits,
                ( ".", digits, [ exponent ] | exponent ) ;
exponent      = ( "e" | "E" ), [ "+" | "-" ], digits ;
```

For clarity, identifier means **(letter | "_"), {letter | digit | "_"}**. The exact standalone names true, false and null are literal tokens and cannot act as object or tuple tags. Qualified symbols such as Material.Wood are allowed. Names are case-sensitive. A document contains exactly one root value. Empty containers and trailing commas are valid. Duplicate field names are an error.

Source encoding is valid UTF-8. String literals use double quotes and these escapes:

| Escape | Meaning |
| --- | --- |
| `\"` | literal double quote |
| `\\` | backslash |
| `\n` | newline |
| `\r` | carriage return |
| `\t` | tab |
| `\0` | NUL |
 Non-ASCII text is written directly in UTF-8. Literal bytes below U+0020 are forbidden inside strings. Version 0.1 does not define raw strings, Unicode escapes, interpolation, or multiline strings. Line comments start with // and end at LF or EOF. Standard ASCII whitespace is ignored outside strings.

Integer values use signed 64-bit decimal. Floating values use finite IEEE-754 binary64, parsed to nearest representable value. Overflow or malformed numeric literals are rejected. Numeric lexemes containing a decimal point or exponent become Float even when mathematically integral. An integer outside i64 is rejected. Leading zeroes have decimal meaning; the canonical writer normalizes numeric spelling.

## 3. Data model

| Kind | Representation |
| --- | --- |
| Object | Ordered, uniquely keyed fields with optional type tag |
| Array | Ordered sequence of values |
| Tuple | Named, ordered sequence of values |
| Symbol | Identifier or qualified identifier |
| Text | UTF-8 string |
| Integer | i64 |
| Float | f64 |
| True / False | Boolean |
| Nil | Null |

A tag such as Scene, Entity, Vec3 or Resource is interpreted by the consuming application's schema. Object fields, tuples, references and symbols do not invoke functions. There is no implicit evaluation, filesystem access, network access, or dynamic code execution. A Resource("tree.glb") is a tagged tuple containing a string; the trusted engine resource resolver decides whether and how to load it.

## 4. Serialization

The reference implementation supports pretty and compact modes. Both preserve field order, container tags, value kinds and decoded values. The writer emits a final LF. It removes comments and insignificant whitespace, normalizes number spelling and preserves validated string escape spelling. Pretty mode uses four spaces, trailing commas in multiline containers, and short inline scalar arrays/tuples. Compact mode removes insignificant whitespace and trailing commas. A parse/serialize/parse round trip is required to preserve semantic data.

## 5. Reference library

KON is implemented in Kova without third-party dependencies.

- kon::parse(own text) -> Document!ParseError, strict full document parse.
- Document.len(), Document.node(i), Document.raw(span), Document.find(parent, name), Document.string_at(i), Document.serialize(pretty).
- Encoder.new(): typed builder with object, array, tuple, text, integer, number, boolean, nil, symbol, end, finish methods. The key is empty for the root and sequence items. finish validates the generated document.
- kon::preview(source, field) -> Preview!ParseError, returns completed object records from a root field containing an object or array and whether the document is complete.

The parsed Document owns its immutable source and a contiguous pre-order arena of Node values. The root is node 0. Each node has Kind, key span, token span, next index after its descendants, end_offset, integer and number. For a container, the first child is index + 1 and iteration advances via child.next until parent.next. Empty containers have next == index + 1. Numeric fields must be interpreted according to Kind. For Text, string_at decodes the validated token. Spans are byte offsets, end-exclusive. Indices/spans supplied to accessors must refer to the document. The arena layout is an internal API, not an on-disk binary representation.

Errors include a fault and a zero-based byte offset. Parsing rejects invalid UTF-8, duplicate keys, malformed values, missing delimiters, and trailing data. The reference parser limits recursion depth to 64 (root depth 0); the CLI limits input to 128 MiB. The caller should apply its own resource/time limits for untrusted data.

## 6. Live scene preview

For streaming agent output, call preview on the current text buffer, selecting the entities field. Each complete object is exposed as key and text. A partly written object remains invisible. The caller replaces the entire previous overlay snapshot on each successful update, stages objects by stable ID, and removes obsolete objects. The current prototype reparses the buffer on each update and may report a syntax error before the end of partial input. When a preview fails, retain the last successful overlay. Never execute embedded text during preview. Commit only after strict full-document parse plus application schema/resource validation; cancellation discards the overlay.

## 7. KUZNEC application conventions (proposed)

- Root scene tag: Scene; reusable resources may use their own type tags.
- Entity IDs are stable and unique within a scene. A keyed entities object may use its field names as IDs; an array may use an explicit id field.
- Resource paths are relative to the project or use a controlled engine URI scheme; validate against the project root and permitted resource types before loading.
- Tag names map to registered engine schemas. Schema validation, defaults, automatic native struct mapping, resource resolution, cross-reference validation, and binary export remain subsequent layers. The v0.1 parser accepts generic tagged data independently of this proposed engine schema.
- Editable .kon is the source format. A compact, versioned binary runtime format can be generated during export in a later revision.

## 8. Build and validation

From the sibling KON package:

```powershell
kova test --release
kova build --release
.\kova-out\release\kon.exe check examples/forest.kon
.\kova-out\release\kon.exe fmt examples/forest.kon
.\kova-out\release\kon.exe compact examples/forest.kon examples/forest.compact.kon
.\kova-out\release\bench.exe
```

Reference implementation passed 11 release tests, including malformed values, duplicate keys, Unicode and numeric limits, round trips, typed builder and incomplete-scene preview. The CLI validated the example scene and a 10,000-entity fixture.

Benchmark: Ryzen 5 7600, Windows, Kova 0.3.1 release, TOML++ 3.4.0 C++17 GCC 15.2 -O3, Godot 4.8, median of 11 after two warm-ups. Same 10,000 entities and values (position, rotation, scale, mesh, visibility, layer and stable key):

| Format | Readable bytes | In-memory write (ms) | In-memory parse (ms) | File save (ms) | File load (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| KON | 2,569,212 | 3.4520 | 7.3979 | 4.4240 | 13.0486 |
| TOML | 1,739,178 | 72.1006 | 237.208 | 77.3286 | 241.515 |
| TRES | 1,749,346 | 62.4180 | 55.3560 | 73.0650 | 170.4120 |

Compact KON: 1,459,197 bytes. KON uses parsed numeric values and source-backed string spans; TOML++ and Godot materialize their native dynamic structures. The TRES file load includes ResourceLoader. The KON in-memory parse includes a source clone. These are measurements of implementations on one workload, without cold-storage, scene instantiation or asset loading costs.

## 9. Integration

The current reference package is separate from KUZNEC. A Kova package can use a relative dependency in kova.toml:

```toml
[deps]
kon = { path = "../KON" }
```

Adjust the path relative to the particular consuming Kova package. The package root and the scene loader are separate layers. Integrating KON into the runtime, selecting the final schema and committing changes are separate development steps.
