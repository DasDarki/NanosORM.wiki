# Transactions

Every `flush` already runs in a transaction. For several flushes, queries and checks that have to succeed or fail together, use a
transaction around them. Transactions work like in Doctrine: they run on the `EntityManager` you already have, so all your loaded
entities stay valid.

## transactional

`transactional` runs a function in a transaction and commits it when the function finishes, after flushing. Returning `false` or an
error text, or raising an error, rolls it back.

**Nebra**

```nebra
local ok, err = await em:transactional(async function(em: EntityManager): any
  local from = await em:find(AccountModel, fromId)
  local to = await em:find(AccountModel, toId)
  if from.bank:compareTo(amount) < 0 then
    return "not enough money"
  end

  from.bank = from.bank:minus(amount)
  to.bank = to.bank:plus(amount)
  return true
end)
```

**Lua**

```lua
em:transactional(function(em, done)
    em:find(Account, fromId, function(from)
        if from.bank:compareTo(amount) < 0 then
            return done("not enough money")
        end

        from.bank = from.bank:minus(amount)
        done(true)
    end)
end, function(ok, err, result)
    print(ok, err)
end)
```

In Lua the function receives a `done` callback, which ends it with its result.

## beginTransaction, commit and rollback

`beginTransaction` passes a `Transaction`. End it with `commit` or `rollback`. Rolling back a transaction that has already ended does
nothing, so the rollback can be deferred right after the start: it only takes effect if the commit was not reached.

**Nebra**

```nebra
local async function transfer(from: AccountModel, to: AccountModel, amount: Money): boolean
  local transaction = await em:beginTransaction()
  defer transaction!:rollback()
  if from.bank:compareTo(amount) < 0 then
    return false
  end

  from.bank = from.bank:minus(amount)
  to.bank = to.bank:plus(amount)
  return await transaction!:commit()
end
```

**Lua**

```lua
em:beginTransaction(function(transaction, err)
    from.bank = from.bank:minus(amount)
    to.bank = to.bank:plus(amount)
    transaction:commit(function(ok, commitErr)
        if not ok then
            print("transfer failed: " .. commitErr)
        end
    end)
end)
```

`commit` flushes first. If the flush or the commit fails, the transaction is rolled back and the callback receives the error.
`em:commit()` and `em:rollback()` end the innermost transaction as well.

## Nesting

Transactions can be nested, also `transactional` inside `transactional`. Only the outermost commit commits to the database. A nested
rollback marks the outer transaction, whose commit then fails. `em:getTransactionNestingLevel()` and `em:isRollbackOnly()` show the
state.

## What a rollback does to loaded entities

After a rollback, entities that flushes inside the transaction wrote no longer match the database. They are detached: entities
inserted, updated or deleted inside the transaction and the entities their foreign keys point to. Load them again to work with them.
All other entities stay managed.

## Timeouts

A transaction that is not ended within 30 seconds is rolled back, so an error in a callback can not leave the connection locked forever.
Pass `{ timeout = seconds }` to change it, `0` disables it.

```lua
em:beginTransaction({ timeout = 5 }, function(transaction) end)
em:transactional(work, { timeout = 5 }, callback)
```

## Concurrency

A transaction belongs to the connection of its `EntityManager`. Everything that uses this `EntityManager` while the transaction runs is
part of it, also code of another event handler. Keep transactions short, and use a second `EntityManager` from `connect` for work that
has to stay independent.

## Optimistic locking

A version column protects against lost updates when two `EntityManager`s change the same row. Every update increments the version and
only succeeds while the row still has the version the entity was loaded with.

**Nebra**

```nebra
@Version
version: number? = nil
```

**Lua**

```lua
:column("version", "integer"):version()
```

If someone else changed the row in the meantime, the flush fails with an error and writes nothing. Reload the entity with
`em:refresh(entity)` and apply your change again.
