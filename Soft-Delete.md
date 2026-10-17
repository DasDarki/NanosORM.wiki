# Soft Delete

Soft deleted entities keep their row: removing them only sets a deletion time, and queries skip them from then on. This keeps the
history of a server, for example of banned accounts or sold houses, and makes a removal reversible.

## Mapping

The simplest way is extending `SoftDeleteModel`, which adds `createdAt`, `updatedAt` and `deletedAt`.

**Nebra**

```nebra
import { SoftDeleteModel } from "nanos-orm"

@Entity
export class HouseModel extends SoftDeleteModel
  @Id
  @Column(type = "integer")
  houseID: number? = nil
end
```

**Lua**

```lua
local House = NanosORM.entity("House"):extends(NanosORM.SoftDeleteModel)
    :column("houseID", "integer"):id()
    :build()
```

Any nullable `DateTime` column can be the deletion time instead: `:column("removedAt", "DateTime", true):softDelete()` in Lua.

## Removing

**Nebra**

```nebra
em:remove(house)
await em:flush()
print(house:isDeleted())
```

**Lua**

```lua
em:remove(house)
em:flush(function()
    print(house:isDeleted())
end)
```

The flush runs an UPDATE setting `deleted_at` instead of a DELETE. Pass `true` as second argument of `remove` to delete the row for real.

## What is filtered

Soft deleted entities are skipped by `find`, `findAll`, `findBy`, `query`, `count`, the query builder and aggregates, by loaded to-many
relations and by relation paths in criteria like `{ ["houses.address"] = "..." }`.

Not filtered are to-one relations pointing to a soft deleted entity, so an existing reference does not suddenly become nil, and native
SQL.

## Including deleted entities

**Nebra**

```nebra
local all = await repository:query(nil, { withDeleted = true })
local count = await repository:createQueryBuilder():withDeleted():count()
```

**Lua**

```lua
repository:query(nil, { withDeleted = true }, function(all) end)
```

## Restoring

Set the deletion time back to nil and flush:

```lua
repository:query({ houseID = 3 }, { withDeleted = true }, function(houses)
    houses[1].deletedAt = nil
    em:flush()
end)
```
