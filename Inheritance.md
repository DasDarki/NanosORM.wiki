# Inheritance

With single table inheritance, a class hierarchy is stored in one table. A discriminator column holds the class of every row, and
queries return objects of the right class.

## Mapping

The root of the hierarchy gets `@Inheritance`. The classes extending it are entities as well and are stored in the table of the root.

**Nebra**

```nebra
@Entity
@Inheritance(column = "kind")
export abstract class ItemModel
  @Id
  @Column(type = "integer")
  itemID: number? = nil

  @Column
  label: string = ""
end

@Entity
export class WeaponItem extends ItemModel
  @Column(type = "integer")
  ammo: number = 0
end

@Entity
@DiscriminatorValue("food")
export class FoodItem extends ItemModel
  @Column(type = "integer")
  calories: number = 0
end
```

**Lua**

```lua
local Item = NanosORM.entity("Item")
    :inheritance("single", "kind")
    :abstract()
    :column("itemID", "integer"):id()
    :column("label", "string")
    :build()

local Weapon = NanosORM.entity("Weapon"):extends(Item)
    :column("ammo", "integer")
    :build()

local Food = NanosORM.entity("Food"):extends(Item):discriminatorValue("food")
    :column("calories", "integer")
    :build()
```

| Option | Default |
|---|---|
| discriminator column | `type`, 32 characters |
| discriminator value | the class name in snake case without `Model` suffix, like `weapon_item` for `WeaponItem` |

The `item` table gets the columns of all classes. Columns of subclasses are nullable in the database, since rows of other classes have
no value for them. A subclass can extend another subclass.

An abstract root has no discriminator value and cannot be persisted, only its subclasses. A root that is not abstract can be persisted
itself.

## Queries

Queries of the root return objects of the right subclasses. Queries of a subclass only return that class and the classes extending it.
This applies to `find`, all repository methods, the query builder, counts and aggregates.

**Nebra**

```nebra
local items = await em:getRepository(ItemModel):findAll()
for _, item in ipairs(items!) do
  if item instanceof WeaponItem then
    print(item.label .. " has " .. item.ammo .. " ammo")
  end
end

local weapons = await em:getRepository(WeaponItem):count(nil)
```

**Lua**

```lua
em:getRepository(Item):findAll(function(items)
    for _, item in ipairs(items) do
        if getmetatable(item).__name == "Weapon" then
            print(item.label .. " has " .. item.ammo .. " ammo")
        end
    end
end)

em:getRepository(Weapon):findBy({ ammo = NanosORM.Expr.gt(0) }, callback)
```

Relations may target the root or a subclass. A reference to the root becomes an object of the right subclass when it is loaded.
