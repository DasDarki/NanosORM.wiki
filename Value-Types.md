# Value Types

NanosORM converts column values between Lua and the database. Besides the primitive types it ships value types for the data game
servers need. All of them are immutable: methods like `plus` or `addDays` return a new value, so assign the result back to the field.

## Column types

| Type name | Lua value | Stored as |
|---|---|---|
| `string` | string | `VARCHAR(length)`, 255 by default |
| `text` | string | `TEXT` |
| `number` | number | double precision |
| `integer`, `bigint` | integer | `INTEGER` / `BIGINT` |
| `boolean` | boolean | boolean or integer, depending on the database |
| `DateTime` | `DateTime` | timestamp in UTC |
| `date` | `DateTime` without time | date |
| `Duration` | `Duration` | milliseconds as `BIGINT` |
| `Decimal` | `Decimal` | `DECIMAL(precision, scale)` |
| `Money` | `Money` | the amount in minor units like cents, as `BIGINT` |
| `Uuid` | `Uuid` | `UUID` on PostgreSQL, text elsewhere |
| `SteamId` | `SteamId` | the 64 bit id as `VARCHAR(20)` |
| `Json` | `Json` | `JSONB` on PostgreSQL, `JSON` on MySQL, `TEXT` on SQLite |
| `Vector`, `Rotator` | nanos world structs | text like `[1,2,3]` |
| `Color` | nanos world `Color` | text like `#FF8000FF` |
| enum table | enum member | the member name, so reordering the enum is safe |

In Nebra the type is inferred from the field type, in Lua you pass the type name, the class or the enum table to `column`.

## DateTime and Duration

`DateTime` knows time zones, daylight saving time and dates without time. `Duration` is a length of time.

**Nebra**

```nebra
import { DateTime, Duration } from "nanos-orm"

player.lastLogin = DateTime.now()
player.bannedUntil = DateTime.now():plus(Duration.ofDays(3))

local bannedUntil = player.bannedUntil
if bannedUntil ~= nil and bannedUntil:isFuture() then
  print("banned until " .. bannedUntil:toString())
end
```

**Lua**

```lua
local DateTime, Duration = NanosORM.DateTime, NanosORM.Duration

player.lastLogin = DateTime.now()
player.bannedUntil = DateTime.now():plus(Duration.ofDays(3))
```

Useful methods: `DateTime.of(year, month, day, hour, minute, second)`, `DateTime.parse(text)`, `today`, `plus(duration)`, `addDays`,
`addHours`, `startOfDay`, `isBefore`, `isAfter`, `isFuture`, `diff`, `toISOString`, `withZone`. `Duration.ofSeconds`, `ofMinutes`, `ofHours`, `ofDays`, `plus`,
`toSeconds`, `toClockString`.

## Decimal and Money

`Decimal` calculates exactly, without the rounding errors of floating point numbers. `Money` is an amount with a `Currency`. A `Money`
column with a currency only accepts amounts in that currency, so set the default currency of your server once:

**Nebra**

```nebra
import { Money, Currency } from "nanos-orm"

Currency.setDefault(Currency.of("EUR")!)

account.bank = account.bank:plus(Money.of(100))
if account.bank:compareTo(Money.of(500)) >= 0 then
  print(account.bank:format())
end
```

**Lua**

```lua
local Money, Currency = NanosORM.Money, NanosORM.Currency
Currency.setDefault(Currency.of("EUR"))

account.bank = account.bank:plus(Money.of(100))
print(account.bank:format())
```

## Uuid and SteamId

```lua
local id = NanosORM.Uuid.v7()
local same = NanosORM.Uuid.parse(id:toString())

local steamId = NanosORM.SteamId.fromPlayer(player)
local fromText = NanosORM.SteamId.fromSteam64("76561198000000001")
```

`Uuid.v7()` creates time ordered ids, which keep indexes compact. Both types compare with `==` and can be used in criteria.

## Json

`Json` stores a Lua table, for example settings or an inventory. Changes inside the table cannot be observed directly, so NanosORM
compares the content with the last saved version on flush.

**Nebra**

```nebra
@Column
settings: Json<any> = new Json({ volume = 0.5 })

player.settings:get().volume = 0.8
await em:flush()
```

**Lua**

```lua
:column("settings", "Json")

player.settings = NanosORM.Json.new({ volume = 0.5 })
player.settings:get().volume = 0.8
em:flush()
```

## Enums

Nebra enums and plain Lua tables mapping names to values are stored by the member name.

**Nebra**

```nebra
export enum Rank
  Member = 1
  Officer = 2
  Leader = 3
end

@Column
rank: Rank = Rank.Member
```

**Lua**

```lua
local Rank = { Member = 1, Officer = 2, Leader = 3 }

NanosORM.entity("Member"):column("rank", Rank)
```

## Custom types

A column type converts values to the database and back. Register it by name, and optionally by the class of its values so fields of
that class find it automatically.

**Nebra**

```nebra
import { registerType, ColumnType, ColumnMetadata, Platform } from "nanos-orm"

class PointColumn implements ColumnType<Point>
  function getSqlType(platform: Platform): string
    return "VARCHAR(64)"
  end

  function toDatabase(value: Point, platform: Platform): any
    return value.x .. "," .. value.y
  end

  function fromDatabase(raw: any, platform: Platform): Point?
    local x, y = string.match(tostring(raw), "^(.-),(.-)$")
    if x == nil then
      return nil
    end

    return new Point(tonumber(x)!, tonumber(y)!)
  end
end

registerType("Point", function(column: ColumnMetadata): ColumnType<any>
  return new PointColumn()
end, Point)
```

**Lua**

```lua
NanosORM.registerType("Point", function(column)
    return {
        getSqlType = function(self, platform) return "VARCHAR(64)" end,
        toDatabase = function(self, value, platform) return value.x .. "," .. value.y end,
        fromDatabase = function(self, raw, platform)
            local x, y = string.match(tostring(raw), "^(.-),(.-)$")
            return x and Point.new(tonumber(x), tonumber(y)) or nil
        end
    }
end, Point)
```
