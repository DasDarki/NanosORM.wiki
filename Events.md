# Events

Events let you react to entities being saved, changed, removed or loaded, for example to keep timestamps up to date, to validate or to
write a log.

| Event | When | Extra argument |
|---|---|---|
| `prePersist` | when `persist` is called | |
| `postPersist` | after the entity was inserted and committed | |
| `preUpdate` | before changes of the entity are written | the changes, field name to `{ old, new }` |
| `postUpdate` | after the changes were written and committed | the changes |
| `preRemove` | when `remove` is called | |
| `postRemove` | after the entity was deleted and committed | |
| `postLoad` | after the entity was loaded from the database | |
| `preFlush` | at the start of a flush | |
| `postFlush` | after a successful flush | |

Pre events run before anything is written, so they may still change the entity, and an error raised in them aborts the flush.
`postPersist`, `postUpdate` and `postRemove` run after the commit, inside a transaction after the commit of the outermost transaction.
Their errors are logged and do not undo anything. An error in `postLoad` fails the query that loaded the entity.

## Methods on the entity

An entity can implement methods named after the events.

**Nebra**

```nebra
@Entity
export class BanModel
  @Id
  @Column(type = "integer")
  banID: number? = nil

  @Column(length = 128)
  reason: string = ""

  function onPrePersist(): void
    if self.reason == "" then
      error("a ban needs a reason")
    end
  end

  function onPostLoad(): void
    print("loaded ban " .. tostring(self.banID))
  end
end
```

`Model` uses `onPrePersist` and `onPreUpdate` for its timestamps, so call the parent method when you override them in a class extending
`Model`:

**Nebra**

```nebra
@Entity
export class PlayerModel extends Model
  @Column(length = 32)
  name: string = ""

  override function onPrePersist(): void
    super:onPrePersist()
    local trimmed = string.gsub(self.name, "^%s+", "")
    self.name = trimmed
  end
end
```

**Lua**

```lua
function Player:onPreUpdate()
    NanosORM.Model.onPreUpdate(self)
    if self.level > 100 then
        error("level cannot exceed 100")
    end
end
```

Available methods: `onPrePersist`, `onPostPersist`, `onPreUpdate`, `onPostUpdate`, `onPreRemove`, `onPostRemove`, `onPostLoad`.

## Listeners

`em:on(event, listener, class)` registers a listener for one `EntityManager`. Entity events call it with the entity, the
`EntityManager` and the extra argument, and the class limits it to entities of that class and its subclasses. Flush events call it with
the `EntityManager` only. `on` returns a function that removes the listener again.

**Nebra**

```nebra
local unsubscribe = em:on("postUpdate", function(account: AccountModel, em: EntityManager, changes: any): void
  if changes.bank ~= nil then
    print(account.name .. ": " .. changes.bank.old:format() .. " -> " .. changes.bank.new:format())
  end
end, AccountModel)
```

**Lua**

```lua
local unsubscribe = em:on("postUpdate", function(account, em, changes)
    if changes.bank ~= nil then
        print(account.name .. ": " .. changes.bank.old:format() .. " -> " .. changes.bank.new:format())
    end
end, Account)

em:on("postFlush", function(em)
    print("flushed")
end)

unsubscribe()
```
