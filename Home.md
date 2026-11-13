# prisma-extension-timescaledb

Type-safe **[TimescaleDB](https://www.tigerdata.com/) / TigerData** time-series support for Prisma — **reset-safe migrations**, hypertables, continuous aggregates, and typed query helpers.

Prisma can't model TimescaleDB features in its schema language, and the naive setup **breaks on `prisma migrate reset` / `migrate dev`**. This package fixes that with:

- 🧱 **Hypertables & continuous aggregates** from `///` schema annotations
- 🧹 **Retention policies** — drop old chunks automatically
- 🗜️ **Columnstore compression** — compress old chunks automatically (TimescaleDB hypercore)
- ♻️ **Reset-safe migrations** — survive `prisma migrate reset` (proven on real TimescaleDB)
- 🔎 **Typed `timeBucket(...)` queries** with result-row inference, compile-time column checks, gap-filling, and Toolkit hyperfunctions (percentiles, counters, OHLC, …)
- 🛟 **Generator-optional** — the client extension works from a manual config too

> **Scope:** hypertables, continuous aggregates, retention & compression, reset-safe migrations, typed query helpers. Vector / BM25 are out of scope for now.

## Documentation

| Page | What's there |
| --- | --- |
| [Setup](Setup) | Requirements, `prisma.config.ts`, the generate → migrate flow, shadow database |
| [Hypertables](Hypertables) | `@timescale.hypertable`, chunk interval, space partitioning, chunk skipping |
| [Continuous aggregates](Continuous-Aggregates) | `@timescale.continuousAggregate`, refresh, real-time & hierarchical caggs |
| [Retention & compression](Retention-and-Compression) | `@timescale.retention` / `@timescale.compression` + runtime policies |
| [timeBucket queries](timeBucket-Queries) | `where`, relation filters, `groupBy`, `orderBy`/`limit`, gap-filling, `first`/`last`, time zones |
| [Aggregates & hyperfunctions](Aggregates-and-Hyperfunctions) | Every aggregate function, exact output (`as`), and the Toolkit hyperfunctions |
| [`$timescale` management](Management) | Refresh, chunk inspect/compress/drop, resize, background jobs |
| [Annotation reference](Annotation-Reference) | Every `@timescale.*` annotation + interval grammar |
| [Without the generator](Without-the-Generator) | Manual config, `@@map`/`@map`, multiple schemas |
| [Troubleshooting](Troubleshooting) | Common errors and current limitations |

## Requirements

- **Prisma 7** (`prisma` and `@prisma/client` `>=7.0.0 <8`), on **Node 20.19, 22.12 or 24 and newer** (the range Prisma 7 supports) and **TypeScript 5.4 or newer** if you use TypeScript. The generator stops with a clear message under any other Prisma major it can detect, and warns when it cannot find the installed `prisma` package. Pin the major when you install: npm's `latest` tag for `prisma` can point at a Prisma 8 build, and Prisma 8 has no schema generators and no `$extends`, so this package does not run on it.
- **TimescaleDB-capable PostgreSQL** for both your database and the Prisma **shadow database** (see [Setup](Setup)). Locally, the [`timescale/timescaledb`](https://hub.docker.com/r/timescale/timescaledb) image works. Compression needs **TimescaleDB ≥ 2.18**; the [Toolkit hyperfunctions](Aggregates-and-Hyperfunctions) need the `timescaledb_toolkit` extension (the `timescale/timescaledb-ha` image, or Tiger Cloud).
- A Prisma **driver adapter** at runtime (e.g. `@prisma/adapter-pg`).

## Install

```bash
npm install prisma-extension-timescaledb
npm install -D prisma@7 @prisma/client@7
npm install @prisma/adapter-pg            # or your preferred driver adapter
```

## Quick start

```prisma
// schema.prisma
generator client {
  provider        = "prisma-client"
  output          = "./client"
  previewFeatures = ["views"]
}

generator timescaledb {
  provider = "prisma-extension-timescaledb"   // emits reset-safe migrations + a typed registry
  output   = "./timescale"                     // keep it inside the source tree you compile
}

datasource db {
  provider = "postgresql"
}

/// @timescale.hypertable(column: "time", chunkInterval: "1 day")
model SensorReading {
  time        DateTime
  deviceId    Int
  temperature Float

  @@id([deviceId, time])
  @@index([deviceId, time])
}

/// @timescale.continuousAggregate(source: "SensorReading", bucket: "1 hour", timeColumn: "time", refresh: { startOffset: "1 month", endOffset: "1 hour", scheduleInterval: "1 hour" })
view SensorHourly {
  bucket   DateTime /// @timescale.bucket
  deviceId Int      /// @timescale.groupBy
  avgTemp  Float    /// @timescale.aggregate(fn: "avg", column: "temperature")

  @@unique([deviceId, bucket])   // Prisma 7 disallows @@id on views
}
```

```bash
npx prisma migrate dev --create-only --name init   # your normal CREATE TABLE
npx prisma generate                                # emits the timescale migrations + registry
npx prisma migrate deploy                          # applies everything, in the right order
```

```ts
import { PrismaClient } from "./client/client.js";
import { PrismaPg } from "@prisma/adapter-pg";
import { timescaledb } from "prisma-extension-timescaledb";
import { registry } from "./timescale/index.js";

const prisma = new PrismaClient({
  adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL }),
}).$extends(timescaledb(registry));

const rows = await prisma.sensorReading.timeBucket({
  bucket: "1 hour",
  range: { start, end },
  groupBy: ["deviceId"],
  aggregate: { avgTemp: { avg: "temperature" } },
});
// rows: Array<{ bucket: Date; deviceId: number; avgTemp: number }>
```

Next: [Setup](Setup) for the full install/migration flow, or jump to [timeBucket queries](timeBucket-Queries).

## Examples

- **NestJS** — a runnable app wiring hypertables, continuous aggregates and `timeBucket` queries end to end: [prisma-extension-timescaledb-nestjs-example](https://github.com/Krister-Johansson/prisma-extension-timescaledb-nestjs-example).

---

MIT © Krister Johansson
