# Annotation reference

| Annotation | On | Arguments |
| --- | --- | --- |
| `@timescale.hypertable` | model | `column` (required), `chunkInterval` (default `"7 days"`); `partitionColumn` + `partitions` (optional) — a hash space dimension; `chunkSkipping` (optional) — secondary column(s) to enable [chunk skipping](Hypertables#chunk-skipping) on |
| `@timescale.retention` | model (also a hypertable) | `dropAfter` (required) — drop chunks older than this interval |
| `@timescale.compression` | model (also a hypertable) | `after` (required) — compress chunks older than this; `segmentBy`, `orderBy` (optional) — columnstore tuning (Prisma field names) |
| `@timescale.continuousAggregate` | view | `source` (a hypertable **or another cagg**), `bucket`, `timeColumn` (required); `refresh: { startOffset, endOffset, scheduleInterval }`, `materializedOnly` (optional) |
| `@timescale.bucket` | view field | — (exactly one per aggregate) |
| `@timescale.groupBy` | view field | — |
| `@timescale.aggregate` | view field | `fn` (`avg`\|`sum`\|`min`\|`max`\|`count`), `column` |

See: [Hypertables](Hypertables), [Continuous aggregates](Continuous-Aggregates), [Retention & compression](Retention-and-Compression).

## Intervals

Intervals are `"<amount> <unit>"` where unit is any PostgreSQL interval input unit — `microsecond(s)`, `millisecond(s)`, `second(s)`, `minute(s)`, `hour(s)`, `day(s)`, `week(s)`, `month(s)`, `year(s)`, `decade(s)`, or `centur(y|ies)` — validated at compile time *and* runtime (`"1 hour"`, `"7 days"`, `"2 years"`).

> `quarter` is not an interval unit in PostgreSQL; combined forms like `"1 year 2 months"` aren't supported by this single-unit type.

The `Interval` type is a typo guard and the runtime validator is the authority: a negative or zero amount, or an amount larger than the Postgres interval type holds, compiles but is rejected by `prisma generate` and by the `$timescale` methods.

## What the generator rejects

Each of these used to pass `prisma generate` and fail inside a migration at `migrate deploy`; they now stop at generate time with the model or view named:

- an annotation declared twice on one model or field, or an argument key given twice (`column: "a", column: "time"`);
- a `@@map`, `@map` or `@@schema` name that is not a plain identifier (letters, digits and underscores, starting with a letter or underscore);
- a column in both `segmentBy` and `orderBy`, or twice in either;
- a refresh window whose `startOffset` is not further back than `endOffset`, or that spans under two buckets;
- a `bucket` that is a fractional number of months, or a view named like its source.

## Generator options

```prisma
generator timescaledb {
  provider      = "prisma-extension-timescaledb"
  output        = "./timescale"
  migrationsDir = "./migrations"   // optional, relative to the schema file
  defaultSchema = "public"         // optional; the schema an unqualified relation lives in
}
```

`defaultSchema` matters only when you turn `multiSchema` on or off: see [Without the generator](Without-the-Generator#multiple-schemas-schema).

## Space partitioning

Add `partitionColumn` + `partitions` to `@timescale.hypertable` for a hash space dimension (`add_dimension(..., by_hash(column, partitions))`) on top of the time dimension:

```prisma
/// @timescale.hypertable(column: "time", chunkInterval: "1 day", partitionColumn: "deviceId", partitions: 4)
model SensorReading {
  time     DateTime
  deviceId Int

  @@id([deviceId, time]) // a partitioning column must be part of the table's PK / unique key
}
```

`partitionColumn` takes a Prisma field name (mapped to its `@map` column); `partitions` is a positive integer. It's transparent to `timeBucket` queries and survives `prisma migrate reset`. More in [Hypertables](Hypertables#space-partitioning).

## Chunk skipping

Add `chunkSkipping` (a Prisma field name, or several comma-separated) to `@timescale.hypertable` to record per-chunk min/max range stats on a secondary column so the planner can exclude non-matching **compressed** chunks. Remember to turn `timescaledb.enable_chunk_skipping` on at query time — see [Hypertables → Chunk skipping](Hypertables#chunk-skipping) for the full story and caveats.
