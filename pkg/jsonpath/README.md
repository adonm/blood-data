# blood-jsonpath (`jsonpath`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero runtime dependencies, zero FFI) JSONPath evaluator, filter/result path helpers, payload templates, and ASL-style intrinsic expressions over `std.json.Value`.

## Features

- **JSONPath evaluation** — `$` paths with dot fields, quoted bracket keys (`$['weird.key']`, `$["user"]`), signed array indices, and `$$` context-object paths. Malformed expressions return `Err(msg)`; missing paths return `.Ok(.None)`.
- **Filter & result paths** — `apply_filter_path` handles absent/`$`/null filter paths; `apply_result_path` deep-merges results into object/array paths (`null` discards the result, `$` replaces input).
- **Payload templates** — recursively evaluates keys ending in `.$` against input/context as JSONPath or intrinsic expressions, stripping the `.$` suffix while preserving literals.
- **Intrinsic expressions** — `States.Format`, `JsonToString` / `StringToJson`, array functions (`Array`, `ArrayLength`, `ArrayGetItem`, `ArrayContains`, `ArrayPartition`, `ArrayRange`, `ArrayUnique`), `MathAdd`, `MathRandom`, `UUID`, `StringSplit`, `Base64Encode` / `Base64Decode`, `Hash` (MD5/SHA-1/SHA-256/SHA-384/SHA-512), and `JsonMerge`.
- **Deterministic RNG** — pure SplitMix64 `Rng` (`new`, `next_u64`, `next_bytes`, `next_uuid`) for reproducible `MathRandom`/`UUID` evaluation with no system entropy capability.
- **Pure Blood** — `caps: []`, zero dependencies, no `unsafe`, no FFI.

## Installation

Add `jsonpath` to your Blood package (targets Blood `v0.0.28`):

```sh
blood pkg add --name jsonpath --path pkg/jsonpath github:adonm/blood-data@v0.2.0
```

Or add the dependency directly in `package.blood`:

```blood
deps: [Dep { name: "jsonpath", source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/jsonpath" } }]
```

## Usage

```blood
let input = std.json.Value.parse(r#"{"user":{"name":"Ada"},"items":["alpha","beta"],"a":10,"b":32}"#) catch { _ => return }
let context = std.json.Value.parse(r#"{"Execution":{"Name":"run-1"}}"#) catch { _ => return }
let rng = jsonpath.Rng.new(7u64)

let name = match jsonpath.eval(r"$.user.name", input, context) {
    .Ok(.Some(v)) => v,
    _ => return,
}
let first = jsonpath.eval_required(r"$.items[0]", input, context) catch { _ => return }

let greeting = jsonpath.eval_expr(
    "States.Format('Hello, {}!', $.user.name)",
    input,
    context,
    mut rng,
) catch { _ => return }

let template = std.json.Value.parse(r#"{"sum.$":"States.MathAdd($.a, $.b)","exec.$":"$$.Execution.Name"}"#) catch { _ => return }
let mapped = jsonpath.eval_payload_template(template, input, context, mut rng) catch { _ => return }

// Deep-merge a result at $.computed while preserving the rest of the input.
let result_path = std.json.Value.Str { value: "$.computed" }
let result = std.json.Value.parse(r#"{"done":true}"#) catch { _ => return }
let merged = jsonpath.apply_result_path(.Some(result_path), input, result) catch { _ => return }
```

## Public API (`namespace jsonpath`)

| Symbol | Description |
|---|---|
| `Rng` | `@derive(Copy, Eq, Show)` SplitMix64 state; `.new(seed)`, `.next_u64`, `.next_bytes(len)`, `.next_uuid` |
| `eval(path, input, context)` | Evaluate `$...` / `$$...`; returns `Result<Option<Value>, str>` |
| `eval_required(path, input, context)` | Evaluate and fail with an error message when the path is absent |
| `apply_filter_path(path_val, data, context)` | Apply optional filter path (`None` identity, `null` -> `{}`, string path) |
| `apply_result_path(result_path_val, raw_input, result)` | Merge result at an optional `ResultPath` (`None`/`$` -> result, `null` -> input) |
| `eval_payload_template(template, input, context, mut rng)` | Recursively evaluate `.*.$` payload template entries |
| `eval_expr(expr, input, context, mut rng)` | Evaluate a path or `States.*` intrinsic expression |
| `eval_intrinsic(expr, input, context, mut rng)` | Evaluate an intrinsic call directly |

## Development

```sh
blood check --all-errors
blood lint jsonpath
blood test --engine vm jsonpath
```

## License

Apache-2.0 — see [LICENSE](../../LICENSE).
