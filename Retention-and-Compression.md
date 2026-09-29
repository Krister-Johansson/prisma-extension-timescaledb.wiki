# Retention & compression

Both are reset-safe policies you attach to a hypertable model, and both can also be managed at runtime via [`$timescale`](Management) (the path to use with the [manual config](Without-the-Generator)).

## Data retention (`@timescale.retention`)

Drop old chunks automatically. The generator emits a reset-safe `add_retention_policy(...)`:

```prisma
/// @timescale.hypertable(column: "time", chunkInterval: "1 day")
/// @timescale.retention(dropAfter: "30 days")
model SensorReading {
  time        DateTime
  deviceId    Int
  temperature Float

  @@id([deviceId, time])
}
```

`dropAfter` is an [interval](Annotation-Reference): chunks whose data is older than it are dropped on TimescaleDB's schedule.

```ts
await prisma.$timescale.addRetentionPolicy("SensorReading", { dropAfter: "30 days" });
await prisma.$timescale.removeRetentionPolicy("SensorReading");
```

> **Changing `dropAfter`:** TimescaleDB does not update an existing policy whose interval differs (`add_retention_policy(... if_not_exists => TRUE)` keeps the old one and warns), so the generator's next objects migration removes the old policy before re-adding it, and the new window lands on `migrate deploy`. At runtime, call `removeRetentionPolicy(...)` before `addRetentionPolicy(...)`.

## Data compression (`@timescale.compression`)

Compress old chunks with TimescaleDB's **columnstore** (hypercore). Requires **TimescaleDB ≥ 2.18**.

```prisma
/// @timescale.hypertable(column: "time", chunkInterval: "1 day")
/// @timescale.compression(after: "7 days", segmentBy: "deviceId", orderBy: "time DESC")
model SensorReading {
  time        DateTime
  deviceId    Int
  temperature Float

  @@id([deviceId, time])
}
```

- `after` (required) — chunks older than this [interval](Annotation-Reference) are converted to the columnstore on schedule.
- `segmentBy` (optional) — the column(s) the columnstore groups rows by; the **main tuning knob** (queries that filter/group by these stay fast, and ratios improve). One Prisma field name, or several comma-separated.
- `orderBy` (optional) — ordering *within* each segment, e.g. `"time DESC"` (comma-separate for several, each `field [ASC|DESC] [NULLS FIRST|LAST]`).

`segmentBy` / `orderBy` take **Prisma field names** and are mapped to the underlying `@map` columns. Under the hood the generator emits the two statements TimescaleDB needs — enable the columnstore, then add the policy (`add_columnstore_policy` is a procedure, hence `CALL`):

```sql
ALTER TABLE "SensorReading" SET (
  timescaledb.enable_columnstore = true,
  timescaledb.segmentby = '"deviceId"',
  timescaledb.orderby = '"time" DESC'
);
CALL add_columnstore_policy('"SensorReading"', after => INTERVAL '7 days', if_not_exists => TRUE);
```

```ts
await prisma.$timescale.addCompressionPolicy("SensorReading", {
  after: "7 days",
  segmentBy: "deviceId",            // or ["deviceId", "siteId"]
  orderBy: "time DESC",             // or [{ column: "time", direction: "desc" }]
});
await prisma.$timescale.removeCompressionPolicy("SensorReading");
```

> **Changing `segmentBy` / `orderBy` / `after`:** like retention, TimescaleDB does not update an existing policy in place, and changed segment/order settings apply only to **future** compressions. The generator's next objects migration removes the old policy, resets a `segmentBy` or `orderBy` you dropped, and re-adds the policy with the current settings. At runtime, call `removeCompressionPolicy(...)` before `addCompressionPolicy(...)`. `removeCompressionPolicy` stops the policy but leaves the columnstore enabled, since disabling it fails once chunks are compressed.
>
> A column cannot be in both `segmentBy` and `orderBy`, and neither list may name a column twice; the generator and `addCompressionPolicy` reject both, which TimescaleDB would otherwise refuse at `ALTER TABLE`.

Compression pairs with [chunk skipping](Hypertables#chunk-skipping) (range stats only exist on compressed chunks) and with on-demand [`compressChunk` / `decompressChunk`](Management).
