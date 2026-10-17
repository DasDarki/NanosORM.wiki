# Getting Started

## Install the package

NanosORM runs as its own nanos world package. It must be called `nanos-orm`, because packages using it list it under that name, and it
exports the global `NanosORM`.

1. Clone the repository and build it with [Nebra](https://nebra-lang.github.io): `nebra build`.
2. Copy the `out` folder to `Packages/nanos-orm` of your server.
3. Add `nanos-orm` to the `packages_requirements` of every package that uses it, so it is loaded first:

```toml
[script]
    packages_requirements = [
        "nanos-orm",
    ]
```

### Nebra packages

A Nebra package also needs NanosORM as dependency, which brings the types and the annotations like `@Entity`. It is published in the
Nebra package registry:

```bash
nebra add @dasdarki/nanos-orm
```

Imports from `"nanos-orm"` are compiled to the global `NanosORM` exported by the package on the server, so nothing of the ORM is
bundled into your package.

```nebra
import { connect, Model, Collection, Money, Expr } from "nanos-orm"
```

### Lua packages

Lua packages use the global `NanosORM` directly. Everything the Nebra imports offer is a field of it, for example `NanosORM.connect`,
`NanosORM.Expr`, `NanosORM.Money` or `NanosORM.Model`.

## Connect to a database

`connect` opens a connection with the nanos world `Database` class and returns an `EntityManager`, which you use for everything else.

| Engine | Connection string |
|---|---|
| `DatabaseEngine.SQLite` | `db=my-server.db` (relative to the server folder) |
| `DatabaseEngine.PostgreSQL` | `host=127.0.0.1 port=5432 dbname=game user=game password=secret` |
| `DatabaseEngine.MySQL` | `db=game user=game password=secret host=127.0.0.1 port=3306` |

Keep the pool size at 1, its default. With one connection all statements of a flush and of a transaction run on the same connection,
so they can be committed or rolled back together.

**Nebra**

```nebra
import { connect, EntityManager } from "nanos-orm"

export local em: EntityManager = connect(DatabaseEngine.SQLite, "db=my-server.db")
```

**Lua**

```lua
local em = NanosORM.connect(DatabaseEngine.SQLite, "db=my-server.db")
```

## Map the first entity

**Nebra**

```nebra
import { Model, SteamId } from "nanos-orm"

@Entity
export class PlayerModel extends Model
  @Id
  @Column(type = "integer")
  playerID: number? = nil

  @Column(unique = true)
  steamId: SteamId? = nil

  @Column(length = 32)
  name: string = ""

  @Column(type = "integer")
  level: number = 1
end
```

`@Entity` generates the mapping when the file is loaded. The table is called `player`: the class name in snake case without `Model`
suffix. Extending `Model` adds the columns `created_at` and `updated_at`, which are set automatically.

**Lua**

```lua
local Player = NanosORM.entity("Player"):extends(NanosORM.Model)
    :column("playerID", "integer"):id()
    :column("steamId", "SteamId"):unique()
    :column("name", "string"):length(32)
    :column("level", "integer")
    :build()
```

`build` returns the class. `Player.new({ name = "Alice" })` creates an instance with the given fields.

## Create the tables

`autoMigrate` creates missing tables, columns, foreign keys and indexes and never drops anything, which makes it a good start. See
[Schema and Migrations](Schema-and-Migrations) for versioned migrations.

**Nebra**

```nebra
local async function start(): void
  local ok, err, warnings = await em:autoMigrate()
  if not ok then
    Console.Error("migration failed: " .. tostring(err))
  end
end
```

**Lua**

```lua
em:autoMigrate(function(ok, err, warnings)
    if not ok then
        Console.Error("migration failed: " .. tostring(err))
    end
end)
```

## Save and load

**Nebra**

```nebra
local async function onJoin(player: Player): void
  local steamId = SteamId.fromPlayer(player)
  local account = await em:getRepository(PlayerModel):findOneBy({ steamId = steamId })
  if account == nil then
    account = new PlayerModel()
    account.steamId = steamId
    account.name = player:GetAccountName()
    em:persist(account)
  end

  account.level = account.level + 1
  await em:flush()
end
```

**Lua**

```lua
local function onJoin(player)
    local steamId = NanosORM.SteamId.fromPlayer(player)
    em:getRepository(Player):findOneBy({ steamId = steamId }, function(account)
        if account == nil then
            account = Player.new({ steamId = steamId, name = player:GetAccountName() })
            em:persist(account)
        end

        account.level = account.level + 1
        em:flush()
    end)
end
```

You never write an UPDATE: NanosORM noticed that `level` changed and writes only that column on `flush`.

Next: [Entities and Columns](Entities-and-Columns).
