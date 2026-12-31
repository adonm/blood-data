# blood-data

[![BloodPkg](https://bloodpkg.org/badge/adonm/blood-data.svg)](https://bloodpkg.org/pkg/adonm/blood-data/)

Pure-[Blood](https://github.com/anomalyco/blood) data & lakehouse monorepo — **zero `unsafe`, zero FFI**, capability-typed across all 10 workspace packages (targets Blood `v0.0.28`).

## Packages

| Package | Path | Capabilities | Workspace Deps | Description |
|---|---|---|---|---|
| [`s3fifo`](pkg/s3fifo/README.md) | `pkg/s3fifo` | `.Clock, .Scheduler` | — | 16-shard S3-FIFO scan-resistant block cache, aligned range coalescer, singleflight deduplicator, archive virtual folders (`.zip`/`.tar`/`.tar.zst`), and `ObjectStore` VFS |
| [`columnar`](pkg/columnar/README.md) | `pkg/columnar` | `[]` | — | Vectorized columnar engine primitives: `LogicalType`, `Value`, `Schema`, `ValidityMask`, `ColumnVector`, `DataChunk`, `SelectionVector`, SIMD kernels, and SQL total-order comparisons |
| [`formats`](pkg/formats/README.md) | `pkg/formats` | `.Clock, .Scheduler` | `s3fifo`, `columnar` | Parquet v2 reader/writer (Bloom filters, ZSTD/Snappy/LZ4, ranged reads), CSV reader/writer, JSON/NDJSON + JSONPath ops, and Arrow IPC stream codecs |
| [`iceberg`](pkg/iceberg/README.md) | `pkg/iceberg` | `.Clock, .Scheduler` | `s3fifo`, `columnar`, `formats` | Apache Iceberg v2 table reader/writer with Avro OCF manifests, bounds & partition pruning, time travel, positional deletes, and schema evolution |
| [`iceberg_rest`](pkg/iceberg_rest/README.md) | `pkg/iceberg_rest` | `[]` | — | Pure Apache Iceberg v1/v2/v3 metadata builders/updaters, requirement checks, and REST Catalog request/response helpers |
| [`jsonpath`](pkg/jsonpath/README.md) | `pkg/jsonpath` | `[]` | — | Pure JSONPath evaluation, filter/result paths, payload templates, intrinsic expressions, and deterministic SplitMix64 RNG |
| [`delta`](pkg/delta/README.md) | `pkg/delta` | `.Clock, .Scheduler` | `s3fifo`, `columnar`, `formats` | Delta Lake `_delta_log` NDJSON replay, Parquet checkpoints, `_last_checkpoint`, stats & partition pruning, time travel, and ZSTD Parquet commits |
| [`ducklake`](pkg/ducklake/README.md) | `pkg/ducklake` | `.Clock, .Fs, .Random, .Stdio, .Scheduler` | `s3fifo`, `columnar`, `formats` | DuckLake lakehouse catalog backed by `bsqlite` (SQLite ACID WAL) and `formats` over `s3fifo` |
| [`tpch`](pkg/tpch/README.md) | `pkg/tpch` | `[]` | `columnar` | Deterministic TPC-H dataset generator producing `columnar` chunks plus canonical TPC-H SQL queries |
| [`slt`](pkg/slt/README.md) | `pkg/slt` | `[]` | `columnar` | SQLLogicTest (`.test`) parser, `loop`/`foreach` expander, value formatter, result comparator, MD5 hash verifier, and pluggable `SltExecutor` runner |

## Usage

Depend on any subset of packages directly from this monorepo using Git subfolder paths in `package.blood` (Blood automatically resolves sibling workspace dependencies at the same tag/commit):

```blood
deps: [
    Dep { name: "s3fifo",   source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/s3fifo" },   caps: [.Clock, .Scheduler] }
    Dep { name: "columnar", source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/columnar" } }
    Dep { name: "formats",  source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/formats" },  caps: [.Clock, .Scheduler] }
    Dep { name: "iceberg",  source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/iceberg" },  caps: [.Clock, .Scheduler] }
    Dep { name: "delta",    source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/delta" },    caps: [.Clock, .Scheduler] }
    Dep { name: "ducklake", source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/ducklake" }, caps: [.Clock, .Fs, .Random, .Stdio, .Scheduler] }
    Dep { name: "tpch",     source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/tpch" } }
    Dep { name: "slt",      source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/slt" } }
    Dep { name: "jsonpath", source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/jsonpath" } }
    Dep { name: "iceberg_rest", source: .Git { url: "https://github.com/adonm/blood-data.git", tag: "v0.2.0", path: "pkg/iceberg_rest" } }
]
```

Or add an individual package via the CLI:

```sh
blood pkg add --name formats --path pkg/formats github:adonm/blood-data@v0.2.0
```

> **Transitive capability grants:** If you depend on a higher-level package (for example `formats`) without also listing its capability-bearing sibling (`s3fifo`) in your direct `deps`, Blood requires an explicit `Grant` in your `package.blood` or `workspace.blood`:
>
> ```blood
> grants: [
>     Grant { via: ["formats", "s3fifo"], caps: [.Clock, .Scheduler] }
> ]
> ```
>
> Running `blood pkg add` prints the exact `Grant` entries needed for any package you add.

## Development

```sh
blood pkg fetch
blood check --all-errors
blood lint pkg
blood test
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
