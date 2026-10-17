# NanosORM

NanosORM is an object-relational mapper for nanos world servers, inspired by Doctrine. You describe how your classes map to tables, and
NanosORM loads them as objects, tracks every change you make and writes the changes in one transaction when you flush.

It is written in Nebra and can be used from **Nebra** with annotations and from **plain Lua** with a builder API. Every page of this
wiki shows both.

## Pages

1. [Getting Started](Getting-Started): install the package, connect to a database, map the first entity
2. [Entities and Columns](Entities-and-Columns): ids, column options, indexes, `Model` and mapped superclasses
3. [Value Types](Value-Types): `DateTime`, `Money`, `Uuid`, `SteamId`, `Json`, enums and custom types
4. [Working with Entities](Working-with-Entities): persist, flush, find, remove, change tracking and the identity map
5. [Relations](Relations): ManyToOne, OneToMany, OneToOne, ManyToMany, cascade, orphan removal and loading
6. [Querying](Querying): repositories, criteria, the query builder, aggregates and native SQL
7. [Transactions](Transactions): `transactional`, `beginTransaction` with `defer`, nesting, timeouts and optimistic locking
8. [Soft Delete](Soft-Delete): keeping removed rows and filtering them automatically
9. [Embeddables](Embeddables): value objects stored in the columns of an entity
10. [Inheritance](Inheritance): single table inheritance
11. [Events](Events): lifecycle callbacks and listeners
12. [Schema and Migrations](Schema-and-Migrations): creating tables, `autoMigrate` and versioned migrations
13. [Multiple Packages](Multiple-Packages): several packages using NanosORM on one server

## Nebra and Lua at a glance

Results are passed to callbacks as `(result, error)`. In Nebra these functions can be awaited inside an async function, in Lua you pass
the callback yourself.

**Nebra**

```nebra
local async function promote(steamId: SteamId): void
  local player = await em:getRepository(PlayerModel):findOneBy({ steamId = steamId })
  player.level = player.level + 1
  local ok, err = await em:flush()
end
```

**Lua**

```lua
local function promote(steamId)
    em:getRepository(Player):findOneBy({ steamId = steamId }, function(player, err)
        player.level = player.level + 1
        em:flush(function(ok, flushErr) end)
    end)
end
```

## Supported databases

NanosORM uses the `Database` class of nanos world. SQLite and PostgreSQL are tested on a real server. MySQL is implemented but not
tested yet.
