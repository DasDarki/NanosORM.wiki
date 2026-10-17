# Schema and Migrations

NanosORM creates and updates the tables of your entities. There are two ways: `autoMigrate`, which adds what is missing on every start,
and versioned migrations, which you generate, review and apply on purpose.

## Creating and dropping the schema

| Method | Effect |
|---|---|
| `em:createSchema(cb)` | creates all tables, foreign keys, indexes and join tables that do not exist |
| `em:dropSchema(cb)` | drops them |
| `em:autoMigrate(cb)` | adds missing tables, columns, foreign keys and indexes, never drops anything |

All of them only cover the entities of your package, see [Multiple Packages](Multiple-Packages).

## autoMigrate

`autoMigrate` compares the mapping with the database and adds what is missing. It is the easiest choice while developing and for small
servers. It never removes anything: a column you deleted from the mapping stays in the table, and a warning tells you about it. Columns
that are `NOT NULL` in the mapping are added as nullable, because existing rows have no value for them, which is reported as warning
too.

**Nebra**

```nebra
local ok, err, warnings = await em:autoMigrate()
for _, warning in ipairs(warnings ?? {}) do
  print(warning)
end
```

**Lua**

```lua
em:autoMigrate(function(ok, err, warnings)
    for _, warning in ipairs(warnings or {}) do
        print(warning)
    end
end)
```

## Versioned migrations

Migrations are reviewed steps with a version, an `up` and a `down` direction. NanosORM writes them as JSON files, since nanos world
only lets packages write data files, and stores the executed versions in the table `orm_migrations`. Every migration runs in its own
transaction where the database supports it.

Create the migrator with the directory of your package, so the files are shipped with it:

**Nebra**

```nebra
import { createMigrator } from "nanos-orm"

local migrator = createMigrator(em, { directory = "Packages/my-gamemode/Server/migrations" })
migrator:registerCommands("orm")
```

**Lua**

```lua
local migrator = NanosORM.createMigrator(em, { directory = "Packages/my-script/Server/migrations" })
migrator:registerCommands("orm")
```

### The console command

`registerCommands` adds a server console command:

| Command | Effect |
|---|---|
| `orm status` | lists executed and pending migrations |
| `orm diff` | shows the SQL that would bring the database in line with the mapping |
| `orm generate` | writes this difference as new migration file |
| `orm migrate` | runs all pending migrations |
| `orm up` | runs the next pending migration |
| `orm down` | reverts the last migration |
| `orm rollback 3` | reverts the last three migrations |
| `orm auto` | runs `autoMigrate` |

A typical change: edit the entity, run `orm generate`, look at the new file, then `orm migrate`. Commit the file with your package, so
other servers run `migrate` on start.

### Migration files

```json
{
  "version": "20261017143005",
  "up": [ "ALTER TABLE \"player\" ADD COLUMN \"level\" INTEGER" ],
  "down": [ "ALTER TABLE \"player\" DROP COLUMN \"level\"" ]
}
```

Files are named `Version<version>.json` and picked up from the directory automatically. You can edit them, for example to fill a new
column before making it required.

### Running migrations on start

**Nebra**

```nebra
local ok, err, versions = await migrator:migrate()
```

**Lua**

```lua
migrator:migrate(function(ok, err, versions)
    print("executed " .. #(versions or {}) .. " migration(s)")
end)
```

### Migrations in code

Migrations that need code, for example to move data, are registered with `register`. They run in version order together with the files.
`up` and `down` are either arrays of statements or functions receiving a context to add statements to.

```lua
migrator:register({
    version = "20261020090000",
    up = function(m)
        m:sql("UPDATE player SET level = 1 WHERE level IS NULL")
    end,
    down = {}
})
```

Other methods: `migrator:status(cb)`, `diff(cb)`, `generate(cb)`, `up(cb)`, `down(cb)`, `rollback(steps, cb)`.
