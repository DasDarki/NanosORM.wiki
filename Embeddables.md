# Embeddables

An embeddable is a small class without a table of its own, like an address, a position or a price range. An entity embeds it in a
field, and its columns are stored in the table of the entity with a prefix.

## Mapping

**Nebra**

```nebra
@Embeddable
export class Location
  @Column
  x: number = 0

  @Column
  y: number = 0

  @Column
  z: number = 0
end

@Entity
export class HouseModel
  @Id
  @Column(type = "integer")
  houseID: number? = nil

  @Embedded
  door: Location = new Location()

  @Embedded(prefix = "garage_")
  garage: Location? = nil
end
```

**Lua**

```lua
local Location = NanosORM.embeddable("Location")
    :column("x", "number")
    :column("y", "number")
    :column("z", "number")
    :build()

local House = NanosORM.entity("House")
    :column("houseID", "integer"):id()
    :embedded("door", Location)
    :embedded("garage", Location, "garage_"):nullable()
    :build()
```

This creates the columns `door_x`, `door_y`, `door_z` and `garage_x`, `garage_y`, `garage_z` on the `house` table. The prefix defaults
to the field name in snake case and an underscore, `""` removes it. Embeddables only have columns, no id, relations or indexes.

## Using embedded objects

A field that is not nullable always holds an object: an empty one is created if it is nil, so you can set its fields right away. A
nullable field may be nil, which stores NULL in all of its columns.

```lua
local house = House.new()
house.door.x = 120
house.door.y = 40
em:persist(house)
em:flush()
```

Changing a field of the embedded object is noticed on flush, and only the changed columns are written:

```lua
house.door.z = 5
em:flush()
```

## Queries

Fields of embedded objects are reached with paths in criteria, order and indexes:

**Nebra**

```nebra
local houses = await repository:query({ ["door.x"] = Expr.gt(100) }, { orderBy = { "door.y" } })
```

**Lua**

```lua
repository:query({ ["door.x"] = Expr.gt(100) }, { orderBy = { "door.y" } }, callback)

NanosORM.entity("House"):index({ "door.x", "door.y" })
```
