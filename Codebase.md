# Codebase Overview

This page covers HomeManager's:
- internal architecture,
- database schema
- operational details.

It's aimed at contributors, developers extending the plugin, and server administrators who need to inspect or manipulate data directly.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Package and Class Reference](#package-and-class-reference)
- [Database Schema](#database-schema)
- [Architecture Notes](#architecture-notes)

## Architecture Overview

The plugin is organised into 4 layers of responsibility. Understanding these layers is useful, as individual classes may be renamed or split but the structure itself is stable.

- **Plugin bootstrap** - wires everything together. Reads configuration, selects and initialises the correct database backend, constructs the connection pool, and registers commands. If initialisation fails at any point, the plugin disables itself before registering any commands.

- **Command layer** - handles player input and produces feedback. It holds no storage state of its own; it calls into the storage interface and translates the results into chat messages. Teleportation is the only place it touches the Bukkit scheduler, and it does so through a small runtime check for Folia compatibility.

- **Storage layer** - consists of a shared interface (`DataHandler`), two backend implementations (**SQLite** and **PostgreSQL**), and the connection pool that both share. The interface is the only thing the command layer depends on; the two implementations are interchangeable from the outside. All database work runs on virtual threads managed by the pool (`QueryRunner`).

- **Import/export layer** - responsible for reading and writing homes in formats used by other plugins. Each supported format is an independent implementation behind a common interface. The importer and exporter hold references to the storage interface so they can upsert or read homes without knowing which backend is active.

The domain model (`Home`, `PaginatedResult`, `DatabaseError`) sits outside all layers and is shared freely between them.

## Package and Class Reference

**DISCLAIMER**: This section may change over time, so the documentation may become outdated, but it will largely remain the same.

### `HomeManagerPlugin`

Main plugin class extending `JavaPlugin`. Responsible for:

- Loading CommandAPI on `onLoad()`
- Reading `config.yml` and determining the database backend
- Constructing the `DataSource`, `QueryRunner`, and the appropriate `DataHandler` implementation
- Registering commands via `CommandHandler`
- Shutting down the connection pool on `onDisable()`

### `DataHandler`

Interface defining the full contract for home storage. Both `SQLiteHandler` and `PostgresHandler` implement it. The default method `getHomesPaginated` is implemented here and delegates to `getHomes`.

| Method | Returns | Description |
|---|---|---|
| `createHome(Player, String, Location)` | `Optional<Boolean>` | `true` = created, `false` = already exists, `empty` = error |
| `updateHome(Player, String, Location)` | `Result<Void, DatabaseError>` | Updates an existing home's location |
| `deleteHome(Player, String)` | `Result<Void, DatabaseError>` | Deletes by player object |
| `deleteHomeByUuid(UUID, String)` | `Result<Void, DatabaseError>` | Deletes by UUID (used for offline players) |
| `getHomeLocation(Player, String)` | `Optional<Location>` | Empty if not found or world unloaded |
| `getHomes(Player)` | `List<String>` | All home names for a player |
| `getHomesPaginated(Player, int, int)` | `PaginatedResult` | Default implementation, slices `getHomes()` |
| `getAllHomes()` | `List<Home>` | Every home across all players |
| `getPlayerHomes(UUID)` | `List<Home>` | All homes for one player UUID |
| `homeExists(UUID, String)` | `boolean` | Existence check without loading the location |
| `importHome(Home)` | `Result<Void, DatabaseError>` | Upserts a single home |
| `importHomes(List<Home>)` | `Result<Void, DatabaseError>` | Upserts a list, fails fast on first error |

`Result<Ok, Err>` comes from the [`JResult`](https://github.com/walker84837/JResult) library. Callers use functions like `.match(ok -> ..., err -> ...)` or `.isOk()` / `.isErr()` to handle errors.

### `Home`

A Java record representing one stored home. Fields:

| Field | Type | Notes |
|---|---|---|
| `playerUuid` | `UUID` | Owner |
| `homeName` | `String` | User-facing name |
| `worldName` | `String` | World at time of saving |
| `x`, `y`, `z` | `double` | Coordinates |
| `yaw` | `Float` (nullable) | Horizontal facing; `null` stored as SQL NULL |
| `pitch` | `Float` (nullable) | Vertical facing; `null` stored as SQL NULL |

Helper methods: `toLocation()` (returns `null` if the world isn't loaded), `fromLocation(UUID, String, Location)`, `withName(String)`, `withPlayerUuid(UUID)`.

### `DatabaseError`

Enum used as the error side of `Result` returns. Carry a human-readable message accessible via `getMessage()`.

| Value | Meaning |
|---|---|
| `CONNECTION_FAILURE` | Could not establish a connection |
| `SQL_EXCEPTION` | A general JDBC error occurred |
| `HOME_ALREADY_EXISTS` | Duplicate key on insert |
| `HOME_NOT_FOUND` | UPDATE or DELETE matched zero rows |
| `WORLD_NOT_LOADED` | World referenced by a home is not currently loaded |

### `QueryRunner`

Manages a fixed-size blocking connection pool and executes work on virtual threads (`Executors.newVirtualThreadPerTaskExecutor()`).

Two execution methods:

- **`execute(SQLConsumer<Connection>)`** — fire-and-forget, submitted to the virtual thread executor; exceptions are logged but not propagated.
- **`executeQuery(SQLFunction<Connection, R>)`** — synchronous from the caller's perspective; returns a value or throws `SQLException`. Used when the calling code needs to return a result directly (e.g. command handlers that need a `Result<>` to return immediately).

On `shutdown()`, the executor is given 10 seconds to drain, then forcibly terminated. All pooled connections are then closed.

> [!NOTE]
> Connections are validated with `isValid(1)` before use. Stale connections are discarded and replaced with a fresh one from the `DataSource`.
>
> If the pool runs out of connections (all in use), `getConnection()` blocks until one is returned.


### `CommandHandler`

Registers all `/home` subcommands using the CommandAPI. Tab-completion for home name arguments queries `getHomes(player)` live.

| Subcommand | Permission | Description |
|---|---|---|
| `/home create <name>` | — | Creates a home at current location |
| `/home list [page]` | — | Lists homes, paginated |
| `/home delete <home-name>` | — | Deletes a home |
| `/home update <home-name>` | — | Moves an existing home to current location |
| `/home teleport <home-name>` | — | Teleports to a home |
| `/home import <format>` | `homemanager.import` | Imports from a supported plugin format |
| `/home export <format>` | `homemanager.export` | Exports to a supported plugin format |

Teleportation uses `player.teleportAsync()` on Folia and `Scheduler.runTask()` on standard Paper, detected at runtime via class presence of `io.papermc.paper.threadedregions.RegionizedServer`.

### `PaginatedResult`

A record with two components:

- `homes` — `List<String>` of home names on the requested page
- `totalPages` — total number of pages given the configured `page-size`

### Import/Export

`HomeImporter` and `HomeExporter` delegate to `HomeFormat` implementations selected by `ImportExportFormat`.

**Supported formats:**

| Format key | Display name | Import source path |
|---|---|---|
| `essentialsx` | EssentialsX | `plugins/Essentials/userdata/<uuid>.yml` |
| `ultimatehomes` | UltimateHomes | `plugins/UltimateHomes/playerdata/<uuid>.yml` |
| `sethome` | SetHome | `plugins/SetHome/homes.yml` |
| `yaml` | YAML (Universal) | Plugin data folder |

On import, duplicate home names are resolved by appending `_imported` (or `_imported2`, `_imported3`, etc.) rather than overwriting.

On export, files are written to `plugins/HomeManager/exports/<format>/`. The YAML format adds a timestamp to the filename; other formats may overwrite (`SetHome` creates a timestamped backup before overwriting).

> [!NOTE]
> UltimateHomes stores coordinates as integers (block positions). Precision is lost when importing from or exporting to that format.

## Database Schema

Both backends use the same logical schema. The plugin auto-migrates older databases that are missing `yaw` or `pitch` columns on startup.

### SQLite

```sql
CREATE TABLE IF NOT EXISTS homes (
    player_uuid TEXT     NOT NULL,
    home_name   TEXT     NOT NULL,
    world_name  TEXT,
    x           REAL,
    y           REAL,
    z           REAL,
    yaw         REAL,
    pitch       REAL,
    PRIMARY KEY (player_uuid, home_name)
);
```

### PostgreSQL

```sql
CREATE TABLE IF NOT EXISTS homes (
    player_uuid VARCHAR(36)      NOT NULL,
    home_name   VARCHAR(255)     NOT NULL,
    world_name  VARCHAR(255),
    x           DOUBLE PRECISION,
    y           DOUBLE PRECISION,
    z           DOUBLE PRECISION,
    yaw         DOUBLE PRECISION,
    pitch       DOUBLE PRECISION,
    PRIMARY KEY (player_uuid, home_name)
);
```

### Column Reference

| Column | SQLite type | PostgreSQL type | Description |
|---|---|---|---|
| `player_uuid` | `TEXT` | `VARCHAR(36)` | UUID as a string, e.g. `550e8400-e29b-41d4-a716-446655440000` |
| `home_name` | `TEXT` | `VARCHAR(255)` | Home name as set by the player |
| `world_name` | `TEXT` | `VARCHAR(255)` | Bukkit world name at time of saving |
| `x`, `y`, `z` | `REAL` | `DOUBLE PRECISION` | Exact floating-point coordinates |
| `yaw` | `REAL` | `DOUBLE PRECISION` | Horizontal facing angle, nullable |
| `pitch` | `REAL` | `DOUBLE PRECISION` | Vertical facing angle, nullable |

`yaw` and `pitch` are stored as `NULL` when both are exactly `0.0` at creation time. When reading back, `NULL` is treated as `0.0`. When updating an existing home, the current values are always written (including `0.0`).

### Direct DB access

For `sqlite3` and Python scripts, the UUID and home name together form the primary key. There is no numeric surrogate key.

**Useful queries:**

```sql
-- List all homes for a player
SELECT home_name, world_name, x, y, z FROM homes
WHERE player_uuid = '550e8400-e29b-41d4-a716-446655440000';

-- Delete a specific home
DELETE FROM homes
WHERE player_uuid = '550e8400-e29b-41d4-a716-446655440000'
  AND home_name = 'base';

-- Rename a home
UPDATE homes SET home_name = 'newname'
WHERE player_uuid = '550e8400-e29b-41d4-a716-446655440000'
  AND home_name = 'oldname';

-- Count homes per player
SELECT player_uuid, COUNT(*) AS home_count
FROM homes
GROUP BY player_uuid
ORDER BY home_count DESC;
```

> [!WARNING]
> Always shut the server down before writing to `homes.db` directly. SQLite does not support concurrent writers, and the plugin holds connections open for the lifetime of the pool.

## Architecture Notes

- **Async execution model** - All database writes go through `QueryRunner.execute()` and run on virtual threads, so they never block the main server thread. Reads that need to return a value use `executeQuery()`, which is called from the command handler — command handlers themselves are not on the main thread when using CommandAPI, so this is safe.

- **No ORM** - SQL is written by hand in each handler method. There are no query builders or reflection-based mappers. If you add a column, you need to update the `CREATE TABLE` statement, the `migrateSchema` method, every `INSERT`, `UPDATE`, and `SELECT` that touches that column, and the `readHomeFromResultSet` helper.

- **Schema migration** - `migrateSchema` runs on every startup and checks for missing columns via JDBC metadata. It is append-only: columns are never dropped or renamed automatically. If you need a more invasive migration, do it manually and update the `CREATE TABLE` statement.

- **Duplicate key handling** - The two backends handle insert conflicts differently: PostgreSQL checks for SQLSTATE `23505`; SQLite checks for error code `19` (`SQLITE_CONSTRAINT`). The `importHome` methods use `INSERT OR REPLACE` (SQLite) and `INSERT ... ON CONFLICT DO UPDATE` (PostgreSQL) for upsert semantics.

- **Folia compatibility** - The plugin detects Folia [at runtime](https://docs.papermc.io/paper/dev/folia-support/#checking-for-folia). Only teleportation differs between Folia and Paper; everything else is server-thread-agnostic.
