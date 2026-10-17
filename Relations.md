# Relations

Relations connect entities. One side of a relation owns it and stores it: the side with the foreign key column, or with the join table
of a ManyToMany relation. The other side, the inverse side, names the owning field with `mappedBy` and is only filled when loading.

| Kind | Field holds | Stored in |
|---|---|---|
| ManyToOne | one entity | a foreign key column on this table |
| OneToMany | a `Collection` | the foreign key of the ManyToOne on the target, named by `mappedBy` |
| OneToOne | one entity | a unique foreign key on the owning side, `mappedBy` on the inverse side |
| ManyToMany | a `Collection` | a join table, `mappedBy` on the inverse side |

## ManyToOne and OneToMany

**Nebra**

```nebra
@Entity
export class GuildModel
  @Id
  @Column(type = "integer")
  guildID: number? = nil

  @OneToMany(mappedBy = "guild", orderBy = "level DESC, name")
  members: Collection<MemberModel> = new Collection()
end

@Entity
export class MemberModel
  @Id
  @Column(type = "integer")
  memberID: number? = nil

  @ManyToOne(onDelete = "SET NULL")
  guild: GuildModel? = nil
end
```

The target is taken from the field type: the class of a to-one field, or `T` of a `Collection<T>` field. A nullable field type makes the
foreign key nullable. `import type` lets two entity files reference each other.

**Lua**

```lua
local Guild = NanosORM.entity("Guild")
    :column("guildID", "integer"):id()
    :oneToMany("members", "Member", "guild"):orderBy("level DESC", "name")
    :build()

local Member = NanosORM.entity("Member")
    :column("memberID", "integer"):id()
    :manyToOne("guild", "Guild"):nullable():onDelete("SET NULL")
    :build()
```

Targets are given by class name, so the order in which classes are built does not matter.

## OneToOne

**Nebra**

```nebra
@OneToOne(cascade = "persist", orphanRemoval = true)
profile: ProfileModel? = nil

@OneToOne(mappedBy = "profile")
player: PlayerModel? = nil
```

**Lua**

```lua
:oneToOne("profile", "Profile"):nullable():cascade("persist"):orphanRemoval()
:oneToOne("player", "Player", "profile")
```

## ManyToMany

**Nebra**

```nebra
@ManyToMany(joinTable = "player_badge")
badges: Collection<BadgeModel> = new Collection()

@ManyToMany(mappedBy = "badges")
players: Collection<PlayerModel> = new Collection()
```

**Lua**

```lua
:manyToMany("badges", "Badge"):joinTable("player_badge")
:manyToMany("players", "Player", "badges")
```

Without `joinTable` the table is named after the owning table and the field, like `player_badges`. Adding and removing items is written
as single join table rows, even if the collection was never loaded.

## Relation options

| Annotation parameter | Builder method | Meaning |
|---|---|---|
| `target` | second argument | the target class name, if it cannot be taken from the field type |
| `mappedBy` | third argument | the owning field on the target, makes this the inverse side |
| `inversedBy` | `:inversedBy(field)` | the inverse field on the target, only needed when it cannot be found |
| `joinColumn` | `:joinColumn(name)` | the foreign key column name |
| `nullable` | `:nullable()` | whether the foreign key accepts NULL |
| `onDelete` | `:onDelete(action)` | `CASCADE`, `SET NULL`, `RESTRICT` or `NO ACTION` for the foreign key |
| `joinTable`, `inverseJoinColumn` | `:joinTable(table, column, inverseColumn)` | the join table of a ManyToMany relation |
| `cascade` | `:cascade(operations)` | `"persist"`, `"remove"`, `"persist, remove"` or `"all"` |
| `orphanRemoval` | `:orphanRemoval()` | deletes entities removed from the relation |
| `orderBy` | `:orderBy(...)` | the order of loaded collection items |
| `fetch` | `:fetch("eager")` | loads the relation with every query |

## Collections

A `Collection` is a list of entities. Its items are on integer keys, so `#`, `[]` and `ipairs` work, and it can be looped directly.

```lua
guild.members:add(member)
guild.members:remove(member)

for index, member in guild.members do
    print(index, member.name)
end

local officers = guild.members:filter(function(member) return member.rank == "Officer" end)
```

Changes keep both sides in sync: adding a member to `guild.members` sets `member.guild`, and adding a badge to `player.badges` also adds
the player to `badge.players` if that collection is loaded. Other methods: `size`, `isEmpty`, `get`, `first`, `last`, `contains`,
`indexOf`, `clear`, `toArray`, `forEach`, `map`, `find`.

## Loading relations

Relations are not loaded by default: a to-one field holds a reference that only knows its id, and the collections of loaded entities
start unloaded. Methods like `get` or `size` raise an error on an unloaded collection. Note that `ipairs` and `#` cannot do that and
see an unloaded collection as empty.

Load relations together with a query using the `with` option, or later with `em:load`. Both take paths, and every relation and level costs
one query for all entities together, no matter how many entities were loaded.

**Nebra**

```nebra
local guilds = await em:getRepository(GuildModel):query(nil, { with = { "members", "members.badges" } })

local member = await em:find(MemberModel, 5)
await em:load(member, { "guild" })
```

**Lua**

```lua
em:getRepository(Guild):query(nil, { with = { "members", "members.badges" } }, function(guilds) end)

em:find(Member, 5, function(member)
    em:load(member, { "guild" }, function(ok, err) end)
end)
```

To-one relations in `with` are joined into the same query.

### Eager relations

A relation with `fetch = "eager"` is loaded by every query of its entity, as if it was always part of `with`. Eager relations pointing
back to a relation that is being loaded are skipped, so two eager sides of the same relation do not load in circles. The query option
`eager = false` skips them for one query.

```nebra
@ManyToOne(fetch = "eager")
job: JobModel? = nil
```

## Cascade

Without cascade every new entity has to be persisted itself. `cascade = "persist"` persists the new entities of a relation with their
owner, `cascade = "remove"` removes the loaded related entities with it.

```lua
:oneToMany("characters", "Character", "account"):cascade("persist, remove")
```

Removal by the database is set with `onDelete`, which also works for rows that were never loaded. Loaded entities follow it: entities
deleted by `CASCADE` are detached, foreign keys set by `SET NULL` become nil.

## Orphan removal

With `orphanRemoval`, an entity removed from a OneToMany collection, or replaced in an owning OneToOne relation, is deleted on the next
flush. An entity moved into the collection of another owner is kept.

```lua
:oneToMany("inventory", "Item", "owner"):orphanRemoval()

character.inventory:remove(item)
em:flush()
```
