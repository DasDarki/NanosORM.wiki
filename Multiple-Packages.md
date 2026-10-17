# Multiple Packages

Several packages on one server can use NanosORM at the same time, for example a game mode and a few script packages. Each package keeps
its own entities.

## How packages are told apart

NanosORM remembers which package mapped an entity and which package created an `EntityManager`. It reads this from the call stack, whose
file names start with the folder of the package, like `my-gamemode/Server/Index.lua`.

- Class names are looked up in the own package first. Two packages can both have an entity called `Item`, and relations find the one of
  their own package.
- `createSchema`, `dropSchema`, `autoMigrate` and the migrator of an `EntityManager` only manage the tables of the entities of its own
  package.
- Queries are not limited: an `EntityManager` can query any entity it is given.

## Sharing entities between packages

Pass the other packages to `connect` to manage their tables as well, or `"*"` for all packages:

**Nebra**

```nebra
local em = connect(DatabaseEngine.SQLite, "db=server.db", 1, { packages = { "my-shared-entities" } })
```

**Lua**

```lua
local em = NanosORM.connect(DatabaseEngine.SQLite, "db=server.db", 1, { packages = "*" })
```

A relation to an entity of another package works when the own package has no class with that name and only one other package has.

## Tail calls

The package is read from the call stack, and a Lua tail call removes the calling function from it. If you write
`return NanosORM.connect(...)` or `return NanosORM.entity(...):build()` as the last statement of a function, NanosORM cannot see your
package. The `EntityManager` then manages the entities of all packages, and the entity counts as shared. Assign the result to a local
first to avoid this:

```lua
local function createEntityManager()
    local em = NanosORM.connect(DatabaseEngine.SQLite, "db=server.db")
    return em
end
```
