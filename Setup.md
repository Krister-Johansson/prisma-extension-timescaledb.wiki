# Setup

## Requirements

- **Prisma 7** (`prisma` and `@prisma/client` `>=7.0.0 <8`). This release targets Prisma 7 only; the generator reads the installed `prisma` version and stops with a message naming both versions under any other major (when it can find the installed `prisma` package; otherwise it warns). Pin the major when you install, as the commands below do: npm's `latest` tag for `prisma` can point at a Prisma 8 build, and Prisma 8 has no schema generators and no `$extends`, so this package does not run on it. If you keep Prisma 7 beside Prisma 8 through the `@prisma/prisma7` package, run the generator with `npx prisma7 generate`; the generator then checks the version of that package. npm refuses to install this package beside a root `prisma` 8 (`ERESOLVE` on the peer range), so that layout needs `--legacy-peer-deps` or an `overrides` entry. Prisma 7 in turn needs **Node 20.19, 22.12 or 24 and newer**, and the package's types need **TypeScript 5.4 or newer**.
- The quick start uses the `prisma-client` generator. The runtime imports only `@prisma/client/extension`, so it also loads under the deprecated `prisma-client-js` generator, but only `prisma-client` is tested.
- **TimescaleDB-capable PostgreSQL** for both your database and the Prisma **shadow database** (see [Shadow database](#shadow-database) below). Locally, the [`timescale/timescaledb`](https://hub.docker.com/r/timescale/timescaledb) image works. [Compression](Retention-and-Compression) additionally needs **TimescaleDB ≥ 2.18** (the columnstore API), and the [Toolkit hyperfunctions](Aggregates-and-Hyperfunctions) need the `timescaledb_toolkit` extension (the `timescale/timescaledb-ha` image, or Tiger Cloud).
- A Prisma **driver adapter** at runtime (e.g. `@prisma/adapter-pg`).

## Install

```bash
npm install prisma-extension-timescaledb
npm install -D prisma@7 @prisma/client@7
npm install @prisma/adapter-pg            # or your preferred driver adapter
```

## 1. Connection settings (`prisma.config.ts`)

Prisma 7 moves connection settings out of `schema.prisma` into `prisma.config.ts`:

```ts
import "dotenv/config";
import { defineConfig } from "prisma/config";

export default defineConfig({
  schema: "schema.prisma",
  migrations: { path: "migrations" },
  datasource: {
    url: process.env["DATABASE_URL"],
    // Must point at a TimescaleDB-capable database — see "Shadow database".
    shadowDatabaseUrl: process.env["SHADOW_DATABASE_URL"],
  },
});
```

```dotenv
# .env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/app?schema=public"
SHADOW_DATABASE_URL="postgresql://postgres:postgres@localhost:5432/shadow?schema=public"
```

## 2. Generate, then migrate

The order matters — **run `prisma generate` before applying migrations** so the emitted SQL reflects your current annotations:

```bash
npx prisma migrate dev --create-only --name init   # 1. Prisma's own CREATE TABLE migration
npx prisma generate                                # 2. our generator writes the timescale migrations + registry
npx prisma migrate deploy                          # 3. apply all migrations
```

The generator writes migrations whose names bracket your own, so ordering and idempotency are guaranteed:

| Migration | Sorts | Contents |
| --- | --- | --- |
| `00000000000000_timescaledb_extension/` | **first** | `CREATE EXTENSION IF NOT EXISTS timescaledb`, before any table DDL |
| `99999999999999_timescaledb_objects_v0001/`, `_v0002/`, ... | **last** | `create_hypertable(...)`, policies and continuous aggregates, after Prisma's `CREATE TABLE`s |

The objects migrations are append-only. When the annotated objects change, `prisma generate` writes the next version instead of rewriting an applied one; each version re-asserts the full state with idempotent, existence-guarded SQL and removes what disappeared, so a full `prisma migrate reset` replay converges on the current schema. Regenerating an unchanged schema writes nothing. The generator keeps its state in `migrations/.prisma-extension-timescaledb.json`; commit that file with your migrations. Delete the newest objects migration before deploying it and the next `generate` rebuilds it under the next version number. A state file written by a newer release of the package stops the generator with a message to upgrade rather than being rewritten. The file format is version 2 from the release that records the layout of hypertables whose annotation was removed; a version 1 file is read as is and rewritten as version 2 on the next change, after which release 1.0.5 stops with that upgrade message, and releases before 1.0.5 treat the file as unreadable and re-assert the full state as a new migration.

### Where the registry goes

The generator emits the typed registry as one `index.ts` file in `output`, which Prisma resolves relative to the schema file. That directory must be part of the TypeScript program that compiles your app (inside `rootDir` and matched by `include`): with `prisma/schema.prisma` and `rootDir: "src"`, write `output = "../src/timescale"`. Under `moduleResolution: NodeNext` the `./timescale/index.js` import resolves to that `.ts` file; there is no `.js` on disk, so running it with plain `node` (no compile step and no TypeScript loader such as tsx) fails with a not-found error.

### A globally installed `prisma`

Prisma spawns the provider as a shell command. `npx prisma generate` and npm scripts find `prisma-extension-timescaledb` through `node_modules/.bin`; a global `prisma` does not and fails with "command not found". Point the provider at the file instead, and run `prisma generate` from the project root, since the path is resolved from the working directory:

```prisma
generator timescaledb {
  provider = "node node_modules/prisma-extension-timescaledb/dist/generator/index.js"
  output   = "./timescale"
}
```

### Keep the database session in UTC

`@prisma/adapter-pg` assumes the session time zone is UTC: it sends a `DateTime` as a zone-less UTC wall clock and rewrites the offset of every `timestamptz` it reads to `+00:00`. Under another session zone Prisma stores shifted instants and shifts them back on read. This package binds its own `Date` values (`range`, `where` filters, `nextStart`) with an explicit `+00` offset, so its windows and schedules are the instants you gave, which then no longer line up with rows Prisma wrote shifted. Check with `SHOW timezone` and pin it:

```sql
ALTER DATABASE mydb SET timezone TO 'UTC';
```

## Adding data

A hypertable is an ordinary Prisma model, so you insert with the normal Prisma API — no special calls needed. TimescaleDB routes rows into the right time chunks automatically.

```ts
await prisma.sensorReading.create({ data: { time: new Date(), deviceId: 1, temperature: 21.5 } });

await prisma.sensorReading.createMany({
  data: [
    { time: new Date("2026-06-15T10:05:00Z"), deviceId: 1, temperature: 20 },
    { time: new Date("2026-06-15T10:25:00Z"), deviceId: 1, temperature: 22 },
  ],
});
```

## Shadow database

`prisma migrate dev` / `migrate reset` validate migrations against a temporary **shadow database**. Because the first migration runs `CREATE EXTENSION timescaledb`, the shadow database must live on a **TimescaleDB-capable server** — set `shadowDatabaseUrl` to a dedicated database on the same image.

> **Tiger Cloud caveat (honest limitation):** Tiger Cloud rejects Prisma's auto-created shadow-database name, so a dedicated `shadowDatabaseUrl` is **mandatory** there. This package can't fully paper over that restriction.

A ready-made local setup (`docker-compose.yml` + an init script that creates the `shadow` database) ships in the repo.

### Turn TimescaleDB telemetry off on the shadow database

Do this once, after you create the shadow database. `shadow` is the database name from your `shadowDatabaseUrl`; the repo's `docker/init-shadow-db.sql` already does it for the local setup:

```sql
ALTER DATABASE shadow SET timescaledb.telemetry_level = 'off';
```

In CI you can set it for the whole server instead by starting the container with `-c timescaledb.telemetry_level=off`.

Without it, `migrate dev` can fail intermittently when the schema declares a continuous aggregate:

```
Error: P3016
The fallback method for database resets failed, meaning Migrate could not clean up the database entirely. Original error:
ERROR: cannot drop continuous aggregate using DROP VIEW
```

What happens: Prisma resets a user-provided shadow database with `DROP SCHEMA "public" CASCADE` before each of the three shadow uses inside one `migrate dev`. When the extension lives in `public` (the default on the TimescaleDB images) that also drops the extension and stops the shadow's TimescaleDB scheduler. The first migration re-creates the extension, the scheduler restarts, and its first act is the telemetry job, which builds its report in one transaction while holding locks on the extension catalog. A reset that arrives in that window deadlocks. Prisma discards the deadlock error and falls back to dropping every view one by one with `DROP VIEW`, and TimescaleDB rejects that on a continuous aggregate. With telemetry off the job takes no locks, so the deadlock cannot form.

Dropping the aggregates from the shadow yourself before `migrate dev` does not cover this. It only removes what the previous command left behind; the migrations re-create the aggregate inside the command, and the later resets of that same command still see it.
