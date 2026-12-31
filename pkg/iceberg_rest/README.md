# blood-iceberg-rest (`iceberg_rest`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero dependencies, zero FFI) Apache Iceberg metadata builders/updaters and REST Catalog request/response helpers over `std.json.Value`.

This package is intentionally separate from [`iceberg`](../iceberg/README.md), which provides the capability-bearing table scanner/writer and its own compact `TableMetadata`/`Field`/`Snapshot` reader types. `iceberg_rest` stays `caps: []` and exposes raw Jackson-style Iceberg JSON engines for catalog servers, control planes, and request translators — no duplicate public types with `iceberg`.

## Features

- **Metadata parsing/validation** — Iceberg v1/v2/v3 primitive normalization (`decimal(P, S)`, `fixed[L]`, v3 `timestamp_ns`/`variant`/`unknown`/`geometry`/`geography`), flat `schema` (`build_schema_v1`), recursive `schemaV2` struct/list/map conversion with field-ID allocation (`build_schema_v2`), partition specs, and sort orders.
- **Initial metadata generation** — `build_initial_metadata` accepts control-plane `schema`/`schemaV2` + `partitionSpec` + `writeOrder` + `properties`, defaults Parquet compression to `zstd`, supports format versions 1/2/3, and returns an `InitialMetadata` outcome (`NoFile`, `Generated`, `Invalid`).
- **REST commit engine** — `validate_create`, `metadata_for_create` (`empty_metadata` + 19 update actions), `check_requirements` (all 8 Iceberg REST requirement types with 409/400 `Error` results), `apply_updates` (UUID/format/schema/spec/sort order/snapshots/refs/properties/statistics), and `filter_referenced_snapshots`.
- **REST helpers** — path/body/namespace/table-identifier validation, `stage-create` rejection, S3 URI and strict percent-decoding, URL-safe cursor encode/decode, page bounds, paginated namespace/identifier response bodies, Iceberg `ErrorModel`, `/config`, namespace, LoadTable/CreateTable (vended credentials), and CommitTable response formatters.
- **Pure Blood** — `caps: []`, zero dependencies, no `unsafe`, no FFI.

## Installation

Add `iceberg_rest` to your Blood package (targets Blood `v0.0.28`):

```sh
blood pkg add --name iceberg_rest --path pkg/iceberg_rest github:adonm/blood-data@v0.2.0
```

Or add the dependency directly in `package.blood`:

```blood
deps: [Dep { name: "iceberg_rest", source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/iceberg_rest" } }]
```

## Usage

```blood
// Build initial control-plane metadata from schemaV2 + partitionSpec + writeOrder.
let iceberg = std.json.Value.parse(r#"{
  "schemaV2": {"type":"struct","fields":[{"id":1,"name":"id","type":"long","required":true}]},
  "properties": {"format-version":"2","custom.key":"v"}
}"#) catch { _ => return }
let outcome = iceberg_rest.build_initial_metadata(iceberg, "s3://warehouse/table", "table-uuid", 1000i64)

// Commit REST updates after checking optimistic requirements.
let updates = std.json.Value.parse(r#"[
  {"action":"add-snapshot","snapshot":{"snapshot-id":1,"sequence-number":1,"timestamp-ms":1000,"manifest-list":"s3://wh/m1.avro"}},
  {"action":"set-snapshot-ref","ref-name":"main","type":"branch","snapshot-id":1}
]"#) catch { _ => return }
let base = iceberg_rest.empty_metadata("table-uuid", 1000i64)
let requirements = std.json.Value.parse(r#"[{"type":"assert-create"}]"#) catch { _ => return }
iceberg_rest.check_requirements(.None, requirements) catch { _ => return }
let metadata = iceberg_rest.apply_updates(base, updates, 2000i64) catch { _ => return }

let config = iceberg_rest.build_table_s3_config("us-east-1", "AKIA", .None, "http://localhost:9000", true)
let body = iceberg_rest.format_load_table_result(
    "s3://warehouse/table/metadata/00001-uuid.metadata.json",
    metadata,
    "s3://warehouse/table",
    config,
    true,
)
```

## Public API (`namespace iceberg_rest`)

### Metadata engine (`metadata.blood`)

| Symbol | Description |
|---|---|
| `Error` | `{ status, error_type, message }` for 400 BadRequest / 409 CommitFailed REST errors |
| `InitialMetadata` | `NoFile` / `Generated { metadata_json }` / `Invalid { message }` |
| `normalize_primitive(raw, format_version)` | Parse/normalize Iceberg primitive type for v1/v2/v3 |
| `parse_format_version(raw)` | Parse `"1"`/`"2"`/`"3"` property (default `2`) |
| `build_schema_v1(schema, format_version)` | Validate flat control-plane `schema.fields`, renumber IDs 1..N |
| `build_schema_v2(schema, format_version)` | Recursively normalize `schemaV2` struct/list/map with IDs and identifier fields |
| `build_partition_spec(spec)` | Convert `partitionSpec` to Iceberg `partition-specs` entry |
| `build_write_order(order)` | Convert `writeOrder` to Iceberg `sort-orders` entry |
| `build_initial_metadata(iceberg, warehouse_location, table_uuid, now_ms)` | Validate control-plane `metadata.iceberg` and build initial metadata JSON |
| `empty_metadata(table_uuid, now_ms)` | Build an empty Iceberg v2 metadata document |
| `validate_create(request)` | Validate REST CreateTable request shape |
| `metadata_for_create(request, location, table_uuid, now_ms)` | Create metadata by applying initial updates to empty metadata |
| `check_requirements(base, requirements)` | Check all 8 Iceberg REST requirement types |
| `apply_updates(meta, updates, now_ms)` | Apply all 19 commit update actions in order |
| `filter_referenced_snapshots(meta)` | Filter `snapshots` to refs (for `?snapshots=refs`) |
| `metadata_version(meta_location)` | Parse leading `00003-` version from metadata filename |
| `format_metadata_version_prefix(version)` | Zero-pad version prefix to at least 5 digits |

### REST helpers (`rest.blood`)

| Symbol | Description |
|---|---|
| `is_rest_path(path)` | Match `/iceberg/v1` and below |
| `validate_namespace_segment(ns)` | Enforce single-level namespace (reject `0x1F`) |
| `parse_request_body(raw)` | Parse JSON request body and require object |
| `parse_table_identifier(container, field)` | Parse `{namespace:["ns"],name:"t"}` |
| `validate_stage_create(body)` | Reject `stage-create: true/null/non-bool` |
| `parse_s3_uri(uri)` | Parse `s3://`/`s3a://`/`s3n://` into `(bucket, key)` |
| `percent_decode_strict(s)` | Strict percent decoding (reject malformed sequences) |
| `encode_cursor(raw)` / `decode_cursor(token)` | URL-safe unpadded Base64 pagination cursors |
| `page_bounds(total, page_size_opt)` | Return `(take, has_more)` |
| `format_namespaces_page(names, page_token, page_size)` | Paginated namespace list response body |
| `format_identifiers_page(ns_name, names, page_token, page_size)` | Paginated table identifier list response body |
| `format_error_body(status, error_type, message)` | Iceberg `ErrorModel` JSON body |
| `format_config_response(encoded_prefix)` | `/config` defaults/overrides/endpoints body |
| `format_namespace_response(ns_name)` | Namespace object body |
| `build_table_s3_config(region, access_key_id, session_token, s3_endpoint, vended)` | S3 client config for Load/CreateTable |
| `format_load_table_result(meta_location, meta, warehouse_location, config, vended)` | LoadTable/CreateTable response body + optional vended credentials |
| `format_commit_table_result(meta_location, meta)` | CommitTable response body |

## Development

```sh
blood check --all-errors
blood lint iceberg_rest
blood test --engine vm iceberg_rest
```

## License

Apache-2.0 — see [LICENSE](../../LICENSE).
