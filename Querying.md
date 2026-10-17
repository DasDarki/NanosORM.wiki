# Querying

## Repositories

`em:getRepository(Class)` returns the repository of an entity class.

| Method | Result |
|---|---|
| `find(id, cb)` | the entity with the id, or nil |
| `findAll(cb)` | all entities |
| `findBy(criteria, cb)` | the entities matching the criteria |
| `findOneBy(criteria, cb)` | the first entity matching the criteria, or nil |
| `query(criteria, options, cb)` | the entities matching the criteria with the given options |
| `count(criteria, options?, cb)` | the number of matching entities |
| `aggregate(spec, cb)` | rows of aggregate functions, see below |
| `createQueryBuilder()` | a query builder, see below |

## Criteria

Criteria are tables from field name to value. All entries have to match.

**Nebra**

```nebra
import { Expr } from "nanos-orm"

local players = await repository:findBy({
  level = Expr.gte(10),
  guild = guild,
  name = Expr.startsWith("A"),
  bannedUntil = Expr.isNull()
})
```

**Lua**

```lua
local Expr = NanosORM.Expr

repository:findBy({
    level = Expr.gte(10),
    guild = guild,
    name = Expr.startsWith("A"),
    bannedUntil = Expr.isNull()
}, function(players) end)
```

| Condition | Meaning |
|---|---|
| a value | equal, entities compare by id, value types like `DateTime` or `Money` by their stored value |
| an array like `{ 1, 2, 3 }` | one of the values |
| `Expr.eq(v)`, `neq`, `gt`, `gte`, `lt`, `lte` | comparisons |
| `Expr.between(a, b)` | between both values, inclusive |
| `Expr.isIn(values)`, `Expr.notIn(values)` | one or none of the values |
| `Expr.isNull()`, `Expr.isNotNull()` | NULL checks |
| `Expr.like(pattern)`, `notLike`, `iLike` | SQL patterns with `%` and `_`, `iLike` ignores the case |
| `Expr.contains(text)`, `startsWith`, `endsWith` | text search, special characters are escaped |

### OR and NOT

Array entries of the criteria combine whole criteria tables:

```lua
repository:findBy({
    Expr.anyOf({ level = Expr.gte(50) }, { rank = "Leader" }),
    Expr.negate({ name = "Admin" })
}, callback)
```

`Expr.anyOf` matches if one of the tables matches, `Expr.allOf` if all match, `Expr.negate` if the table does not match.

### Relation paths

Fields of related entities are reached with paths. To-one relations are joined, to-many relations become an `EXISTS` condition:

```lua
memberRepository:findBy({ ["guild.name"] = "Knights" }, callback)
guildRepository:findBy({ ["members.level"] = Expr.gte(50) }, callback)
```

Fields of [embedded objects](Embeddables) use the same notation: `{ ["address.city"] = "Berlin" }`.

## Query options

| Option | Meaning |
|---|---|
| `orderBy` | an array like `{ "level DESC", "guild.name" }`, paths through to-one relations are allowed |
| `limit`, `offset` | paging |
| `with` | relation paths to load with the result, see [Relations](Relations#loading-relations) |
| `withDeleted` | includes soft deleted entities |
| `eager` | `false` skips the eager relations |

**Nebra**

```nebra
local top = await repository:query({ level = Expr.gte(10) }, { orderBy = { "level DESC" }, limit = 10, with = { "guild" } })
```

**Lua**

```lua
repository:query({ level = Expr.gte(10) }, { orderBy = { "level DESC" }, limit = 10, with = { "guild" } }, function(top) end)
```

## Query builder

The query builder collects criteria and options step by step. `where` adds criteria with AND, `orWhere` with OR.

**Nebra**

```nebra
local players = await em:getRepository(PlayerModel):createQueryBuilder()
  :where({ level = Expr.gte(10) })
  :orWhere({ ["guild.name"] = "Admins" })
  :with("guild")
  :orderBy("level DESC", "name")
  :limit(20)
  :getResult()
```

**Lua**

```lua
em:getRepository(Player):createQueryBuilder()
    :where({ level = Expr.gte(10) })
    :orWhere({ ["guild.name"] = "Admins" })
    :with("guild")
    :orderBy("level DESC", "name")
    :limit(20)
    :getResult(function(players) end)
```

Further methods: `offset(n)`, `withDeleted()`, `eager(false)`, and instead of `getResult`: `getOne(cb)`, `count(cb)` and
`aggregate(spec, cb)`.

## Aggregates

`aggregate` runs aggregate functions and returns one table per row, keyed by the aliases of `select`.

**Nebra**

```nebra
import { Agg, Expr } from "nanos-orm"

local rows = await em:getRepository(MemberModel):aggregate({
  select = { guild = "guild", guildName = "guild.name", members = Agg.count(), level = Agg.avg("level") },
  where = { level = Expr.gt(1) },
  having = { members = Expr.gte(5) },
  orderBy = { "members DESC" }
})

for _, row in ipairs(rows!) do
  print(row.guildName, row.members, row.level)
end
```

**Lua**

```lua
local Agg = NanosORM.Agg

em:getRepository(Member):aggregate({
    select = { guild = "guild", guildName = "guild.name", members = Agg.count(), level = Agg.avg("level") },
    having = { members = Expr.gte(5) },
    orderBy = { "members DESC" }
}, function(rows, err)
    for _, row in ipairs(rows) do
        print(row.guildName, row.members, row.level)
    end
end)
```

| Spec key | Meaning |
|---|---|
| `select` | alias to field path or aggregate function |
| `where` | criteria |
| `groupBy` | field paths or selected aliases, by default all selected fields |
| `having` | alias to value or `Expr` |
| `orderBy` | aliases or field paths with direction |
| `limit`, `offset`, `withDeleted` | as for queries |

Aggregate functions: `Agg.count()`, `Agg.count(field)`, `Agg.countDistinct(field)`, `Agg.sum(field)`, `Agg.avg(field)`, `Agg.min(field)`,
`Agg.max(field)`. Counts are integers, sums and averages numbers, `min` and `max` have the type of the field. A selected owning to-one
relation like `guild` is returned as entity.

## Native SQL

For everything else, `nativeQuery` and `nativeExecute` run SQL you write yourself. Values are passed with `?` placeholders, `??` stands for
a literal question mark.

**Nebra**

```nebra
local rows = await em:nativeQuery("SELECT guild_id, COUNT(*) AS members FROM member WHERE level > ? GROUP BY guild_id", { 10 })

local players = await em:nativeQuery("SELECT * FROM player WHERE player_id IN (?)", { ids }, { entity = PlayerModel, with = { "guild" } })

local changed = await em:nativeExecute("UPDATE player SET level = level + 1 WHERE guild_id = ?", { guild })
```

**Lua**

```lua
em:nativeQuery("SELECT guild_id, COUNT(*) AS members FROM member WHERE level > ? GROUP BY guild_id", { 10 }, function(rows, err) end)

em:nativeQuery("SELECT * FROM player WHERE player_id IN (?)", { ids }, { entity = Player }, function(players, err) end)

em:nativeExecute("UPDATE player SET level = level + 1 WHERE guild_id = ?", { guild }, function(changed, err) end)
```

Entities are passed as their id, value types as their stored value, and arrays become a list for `IN (?)`. With the `entity` option the
rows are read as entities, which needs all columns of the entity under their own names. `nativeExecute` passes the number of changed
rows. Loaded entities do not see changes made by native statements, use `em:refresh` or `em:clear` afterwards if needed.
