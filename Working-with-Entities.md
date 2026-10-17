# Working with Entities

The `EntityManager` returned by `connect` is the center of NanosORM. It keeps every loaded entity, tracks changes and writes them on
`flush`.

## Callbacks and await

Every method that talks to the database takes a callback as last argument, which receives the result and an error text. In Nebra, an
async function can `await` these methods instead.

**Nebra**

```nebra
local async function load(id: number): PlayerModel?
  local player, err = await em:find(PlayerModel, id)
  if err ~= nil then
    print("query failed: " .. err)
  end

  return player
end
```

**Lua**

```lua
em:find(Player, id, function(player, err)
    if err ~= nil then
        print("query failed: " .. err)
    end
end)
```

## Persist and flush

`persist` schedules a new entity, `flush` writes everything: new entities, changed columns, changed relations and removals, in one
transaction. Nothing is written before `flush`.

**Nebra**

```nebra
local player = new PlayerModel()
player.name = "Alice"
em:persist(player)

local ok, err = await em:flush()
print(player.playerID)
```

**Lua**

```lua
local player = Player.new({ name = "Alice" })
em:persist(player)

em:flush(function(ok, err)
    print(player.playerID)
end)
```

Generated integer ids are set during the flush, `Uuid` ids already on `persist`. New entities referencing each other are inserted in the
right order. New entities of one class whose ids are known before the insert, like `Uuid` ids, are inserted together with one
statement.

## Change tracking

Entities loaded or persisted by the `EntityManager` are tracked: assigning a field marks it changed, assigning the old value again
unmarks it. Only changed columns are written.

**Nebra**

```nebra
import { isDirty, getChanges } from "nanos-orm"

player.level = player.level + 1
print(isDirty(player), isDirty(player, "level"))
print(getChanges(player).level.old)
await em:flush()
```

**Lua**

```lua
player.level = player.level + 1
print(NanosORM.isDirty(player), NanosORM.isDirty(player, "level"))
for field, change in pairs(NanosORM.getChanges(player)) do
    print(field, change.old, change.new)
end
```

Value types are immutable, so a changed `DateTime` or `Money` is always a new value assigned to the field. `Json` and embedded objects
are compared with their last saved state instead.

## Finding entities

**Nebra**

```nebra
local player = await em:find(PlayerModel, 7)
local players = await em:getRepository(PlayerModel):findBy({ level = 10 })
```

**Lua**

```lua
em:find(Player, 7, function(player) end)
em:getRepository(Player):findBy({ level = 10 }, function(players) end)
```

`find` returns an entity that is already loaded without a query. More ways to query are on the [Querying](Querying) page.

## The identity map

Every entity exists once per `EntityManager`: loading the same row twice returns the same object, so changes made anywhere are seen
everywhere.

```lua
em:find(Player, 7, function(first)
    em:getRepository(Player):findOneBy({ playerID = 7 }, function(second)
        print(first == second)
    end)
end)
```

The identity map holds clean entities weakly, so the garbage collector frees entities you no longer reference. Entities with changes
that were not flushed are kept until the next flush.

## References

`getReference` returns the entity with an id without loading it. It is enough to assign a relation:

```lua
local guild = em:getReference(Guild, 3)
player.guild = guild
em:flush()
```

A reference only knows its id until it is loaded, for example by `em:load` or a query. `NanosORM.isInitialized(entity)` tells whether
it is loaded.

## Removing entities

**Nebra**

```nebra
em:remove(player)
await em:flush()
```

**Lua**

```lua
em:remove(player)
em:flush()
```

Entities with a soft delete column are only marked as deleted, see [Soft Delete](Soft-Delete). `em:remove(entity, true)` deletes them
anyway. Relations with cascade remove pass the removal on, see [Relations](Relations#cascade).

## Refresh, detach and clear

| Method | Effect |
|---|---|
| `em:refresh(entity, callback)` | reloads the columns of the entity from the database and drops its unflushed changes |
| `em:detach(entity)` | stops tracking the entity, later changes are not written |
| `em:clear()` | detaches all entities |
| `em:contains(entity)` | whether the entity is managed by this `EntityManager` |
