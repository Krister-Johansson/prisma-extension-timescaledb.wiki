# Troubleshooting

| Symptom | Cause & fix |
| --- | --- |
| `function create_hypertable(regclass, name) does not exist` | A `::regclass` / `::name` cast leaked into the SQL. This package never emits casts — if you hand-wrote SQL, pass the relation as a quoted string literal (`'"SensorReading"'`) and use `by_range(...)`. |
| `extension "timescaledb" has already been loaded with another version` | Shadow-DB version clash. Ensure the shadow DB is on the **same** TimescaleDB image and don't pin a `VERSION` in `CREATE EXTENSION`. |
| `could not open extension control file` | You're on a non-TimescaleDB Postgres image. Use a `timescale/timescaledb*` image. |
| `function percentile_agg(...) does not exist` (or `candlestick_agg`, `counter_agg`, `time_weight`) | The `timescaledb_toolkit` extension isn't installed. Use the `timescale/timescaledb-ha` image or Tiger Cloud — see [Aggregates & hyperfunctions](Aggregates-and-Hyperfunctions). |
| Shadow-DB name rejected (managed/Tiger Cloud) | Set an explicit `shadowDatabaseUrl` to a dedicated TimescaleDB-capable database. |
| `Views cannot have primary keys` | Prisma 7 disallows `@@id` on views — use `@@unique([...])` on the continuous-aggregate view. |
| `relation "sensorhourly" does not exist` when refreshing | A mixed-case cagg name was passed unquoted and case-folded. `$timescale.refreshContinuousAggregate` already quotes it; if calling raw SQL, pass `'"SensorHourly"'`. |
| Chunk skipping has no effect | The `timescaledb.enable_chunk_skipping` GUC must be on **at query time**, and range stats only exist on **compressed** chunks — see [Hypertables → Chunk skipping](Hypertables#chunk-skipping). |
| `cannot create continuous aggregate with incompatible bucket width` | A [hierarchical cagg](Continuous-Aggregates#hierarchical-continuous-aggregates)'s outer `bucket` must be a whole multiple of the inner's. |
| `prisma-extension-timescaledb: command not found` from `prisma generate` | A globally installed `prisma` cannot see `node_modules/.bin`. Run `npx prisma generate`, or point the provider at the file: see [Setup](Setup#a-globally-installed-prisma). |
| `prisma X is installed, but this release of the generator supports Prisma 7.x only` | The generator reads an internal Prisma API and refuses another major. On Prisma 6, upgrade `prisma` and `@prisma/client` to 7.x. On a newer major, install a release that supports it or pin `prisma` to 7.x; the client extension keeps working from a [manual config](Without-the-Generator). |
| `99999999999999_timescaledb_objects_v000N is missing from ...` (warning) | You deleted the newest objects migration; the generator rebuilds it under the next version number. If it had already been applied somewhere, its changed continuous aggregates are dropped and recreated a second time there. |
| `... is missing and the state file does not record the state before it` | The state file predates the field that makes a rebuild possible. Restore the folder from version control, or delete the state file to re-assert the full state as a new version. |
| `state file was written by a newer prisma-extension-timescaledb` | Another developer generated with a newer release. Upgrade the package; the file is never rewritten in an older format. |
| `the time column changed` / `the space partition column changed` / `the space dimension ... was removed` | TimescaleDB cannot apply that to a live hypertable. Revert, or declare the new layout on a new model, copy the data across, and drop the old model: see [Hypertables](Hypertables#changing-a-hypertable-later). |
| `timeBucket` windows or `nextStart` land hours off | The session time zone is not UTC. `@prisma/adapter-pg` assumes UTC; pin it: see [Setup](Setup#keep-the-database-session-in-utc). |
| A `stats` field (`stddev`, `skewness`, `kurtosis`) is `NaN` | A bucket with one sample has no spread. The `stats` and `candlestick` fields come back as the number `NaN`, never the string `"NaN"`. |

## Limitations

- **Relation filters** — the models you traverse must be visible to the generator (or supplied via the [manual config](Without-the-Generator)); a relation to a model the generator can't see isn't available for filtering.
- **`timeBucket` numeric precision**: aggregates **default** to JS `number` (`count` → `int`, `sum`/`avg` → `double precision`), so a default `sum` beyond 2^53 is float64-rounded. For exact results, opt an aggregate into [`as: "bigint"` / `as: "string"`](Aggregates-and-Hyperfunctions#exact-output-as-bigint--string): `as: "string"` keeps a `Decimal` source exact, `as: "bigint"` a `BigInt` source. `min`/`max` are not cast and come back in the column's own type. (Continuous-aggregate columns use the type you declare on the `view` model.)
- **Session time zone**: the runtime binds its `Date` values as exact instants, but `@prisma/adapter-pg` assumes a UTC session for everything it reads and writes. Keep the session in UTC: see [Setup](Setup#keep-the-database-session-in-utc).
- **Continuous aggregates** must use `@@unique` (not `@@id`) — a **Prisma constraint** (Prisma 7: *"Views cannot have primary keys"*), not a limitation of this package.
- **Out of scope (for now):** vector search (pgvector / pgvectorscale) and BM25 / full-text search.
