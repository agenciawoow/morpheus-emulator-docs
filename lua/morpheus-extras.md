# Morpheus extras

Functions that only Morpheus has: timers, a storage that needs no SQL, JSON, and access to the Battle Pass, VIP, Cosmetic Shop and Limit Breaker systems. There is also a file that gives your editor autocomplete for every function.

These follow the same rule as the rest of the API: an invalid index, scope or key, or a limit reached, is **not** a script error. The function returns `0`, `""` or `nil`, and when the mistake is in the script a warning with the file and line goes to the log (at most 40 such warnings per load).

| Group | Functions |
|---|---|
| [Timers](#timers) | `TimerCreate`, `TimerCancel`, `ScheduleDaily` |
| [Storage](#storage) | `StorageGet`, `StorageSet`, `StorageDel` |
| [JSON](#json) | `JsonEncode`, `JsonDecode` |
| [Battle Pass](#battle-pass) | `BattlePassIsActive`, `BattlePassGetSeason`, `BattlePassGetMaxLevel`, `BattlePassGetLevel`, `BattlePassGetXp`, `BattlePassGetXpNeeded`, `BattlePassGetTotalXp`, `BattlePassGetXpToday`, `BattlePassGetPlan`, `BattlePassAddXp` |
| [VIP](#vip) | `VipGetLevel`, `VipGetExpireDate`, `VipSet` |
| [Cosmetics](#cosmetics) | `CosmeticIsLoaded`, `CosmeticHas`, `CosmeticGetBonus`, `CosmeticGive`, `CosmeticGetEquipped` |
| [Limit Breaker](#limit-breaker) | `LimitBreakGetLevel`, `LimitBreakIsActive`, `LimitBreakGetEnergy`, `LimitBreakGetState` |

These systems also have their own events: `OnBattlePassLevelUp`, `OnLimitBreak`, `OnCosmeticPurchase` and `OnShopPurchase`. See [Events](events.md#morpheus-events).

## Timers

Run one of your functions later, every N milliseconds, or once a day at a fixed time.

| Function | Returns | Description |
|---|---|---|
| `TimerCreate(ms, functionName, repeat)` | timer id, or `0` | Calls the function after `ms` milliseconds. `repeat`: `1` or `true` = again every `ms`; `0`, `false` or left out = once. |
| `ScheduleDaily("HH:MM", functionName)` | timer id, or `0` | Calls the function once a day at that time, in the local time of the server machine. |
| `TimerCancel(id)` | 1 / 0 | Cancels a timer. `1` when it existed. It can be called from inside the timer's own function. |

The function receives the timer id as its only argument.

```lua
function Event_Warn(timerId)
    NoticeSendToAll(0, "The event starts in 1 minute!")
end

function Event_Tick(timerId)
    NoticeSendToAll(1, "Do not forget to vote for the server.")
end

function Event_Nightly(timerId)
    NoticeSendToAll(0, "Happy hour: double drop until 22:00!")
end

TimerCreate(60 * 1000, "Event_Warn", 0)            -- once, in 1 minute
TimerCreate(15 * 60 * 1000, "Event_Tick", 1)       -- every 15 minutes
ScheduleDaily("20:00", "Event_Nightly")            -- every day at 20:00
```

Rules:

* `functionName` is the **name of a global function**, as text: letters, digits and `_`, up to 64 characters. A `local function` cannot be used. An invalid name returns `0`.
* `ms` is kept between 100 and 86,400,000 (24 hours). Timers are checked every 100 ms, so that is the precision.
* At most 512 timers can be alive at the same time. Beyond that, `0` is returned.
* At most 64 timer functions run in one 100 ms check. The others run on the next check, 100 ms later.
* **Every timer is removed by `/reload lua`**, by a shutdown, and when the script that created it is disabled by errors. Create your timers when the script loads (or in `OnReadScript`) and they come back after each reload.
* An error inside the function is logged with file and line and counts towards `LuaMaxErrorsPerScript` of the script that created the timer.
* A repeating timer does not "catch up": if the server was stuck for 10 seconds, the function runs once, not many times.
* `ScheduleDaily` created during or after its minute of today runs for the first time **tomorrow**, so a `/reload lua` does not repeat today's run. If the server was busy and missed the minute, the function runs late on the same day instead of being skipped.

## Storage

A small key and value store, saved to disk, for data that must survive a restart: counters, flags, "already received the reward". No SQL needed.

| Function | Returns | Description |
|---|---|---|
| `StorageGet(scope, key)` | text, or `nil` | The stored value. `nil` when the key does not exist. A number comes back as text: use `tonumber`. |
| `StorageSet(scope, key, value)` | 1 / 0 | Saves a text or a number. `nil` as the value deletes the key. Any other type is a script error. |
| `StorageDel(scope, key)` | 1 / 0 | Deletes a key. `1` when it existed. |

### Scopes

The scope says who the data belongs to.

| Scope | Data of | File |
|---|---|---|
| `"global"` | the whole server | `Storage/global.dat` |
| `"account:<login>"` | one account | `Storage/conta_<login>.dat` |
| `"char:<name>"` | one character | `Storage/char_<name>.dat` |

`"conta:<login>"` is accepted as another way to write the account scope.

```lua
-- one reward per account, ever
function Gift_OnEntry(aIndex)
    local scope = "account:" .. GetObjectAccount(aIndex)

    if StorageGet(scope, "welcome_gift") == nil then
        if ItemGiveEx(aIndex, 14 * 512 + 13, 0, 0, 0, 0, 0, 0) == 1 then
            StorageSet(scope, "welcome_gift", os.time())
            NoticeSend(aIndex, 1, "Welcome gift delivered!")
        end
    end
end

BridgeFunctionAttach("OnCharacterEntry", "Gift_OnEntry")
```

```lua
-- a server-wide counter
local total = tonumber(StorageGet("global", "boss_kills")) or 0
StorageSet("global", "boss_kills", total + 1)
```

### Rules and limits

| Item | Rule |
|---|---|
| Login or character name | 1 to 10 characters: letters, digits and `_`. Upper and lower case are the same scope (`char:Hero` = `char:hero`). A name with any other symbol is refused. |
| Key | 1 to 64 characters: letters, digits, `_`, `.` and `-`. Upper and lower case are different keys. |
| Value | Text or number, up to 4096 bytes. |
| Per scope | 2000 keys and 2 MB. |
| In memory | 500 scopes and 64 MB. Older scopes that are already saved leave the memory and are read again from disk when needed. |
| The `Storage` folder | 20000 scope files and 512 MB in total. |

When a limit is reached, `StorageSet` returns `0` and a warning with the reason goes to the log.

### Where the files go

`Data/Script/Storage/`, one text file per scope, one `key=value` line per key. The folder is created on the first save. A scope that becomes empty has its file removed.

* Changes are written to disk about every 5 seconds, and on `/reload lua` and shutdown. If the GameServer process is killed, at most the last 5 seconds are lost.
* The write is safe: a new file is written completely and then swapped in. A power cut never leaves half a file.
* While a save is happening the folder may briefly hold `*.lock` and `*.tmp` files. They belong to the server: leave them alone.
* If a file exists but cannot be read, that scope is unavailable (`StorageGet` returns `nil`, `StorageSet` returns `0`) and the file is never overwritten. The server tries to read it again about every 2 seconds, so the scope comes back by itself when the file can be read.
* Do not edit the files while the server is running.

### Several GameServers

Several GameServers can share the same `Data/Script/Storage` folder. Each one keeps its own copy in memory and merges with the disk when it saves and reads:

| Case | What happens |
|---|---|
| Two servers change **different keys** of the same scope | Both are kept. One server never overwrites the keys of another. |
| Two servers change **the same key** | The last write wins. |
| A server reads a key changed by another server | It sees the new value within about 2 seconds after the other server saved it (saving happens about every 5 seconds). |

{% hint style="warning" %}
The storage is not a transaction. A counter that two servers read, add to and write back loses part of the additions, because each server adds on top of the value it read. A value counted by more than one GameServer must go to the database: see [SQL](sql.md).
{% endhint %}

## JSON

| Function | Returns | Description |
|---|---|---|
| `JsonEncode(value)` | text | Turns a value (nil, boolean, number, text or table) into JSON text. |
| `JsonDecode(text)` | value, or `nil` + message | Turns JSON text into a value. Invalid text does not raise an error: it returns `nil` and a message with the position. |

JSON is a good way to keep a whole table in one Storage key:

```lua
local function SaveProgress(name, progress)
    StorageSet("char:" .. name, "quest", JsonEncode(progress))
end

local function LoadProgress(name)
    local text = StorageGet("char:" .. name, "quest")
    if text == nil then
        return { step = 1, kills = 0 }
    end

    local progress, err = JsonDecode(text)
    if progress == nil then
        LogColor(1, "[Quest] bad data for " .. name .. ": " .. err)
        return { step = 1, kills = 0 }
    end
    return progress
end
```

`JsonEncode`:

* A table with keys 1 to n becomes a list (`[1,2,3]`). Any other table becomes an object, and number keys become text (`{"10":1}`). An empty table becomes `[]`.
* Not-a-number and infinite values become `null`.
* It raises a **script error** for a table that contains itself, more than 32 levels, a result over 1 MB, a function inside the value, or a key that is a boolean or a table.

`JsonDecode`:

* Strict: no comments, no trailing commas, no single quotes.
* `null` becomes `nil`, so that field is simply absent from the table.
* Whole numbers stay whole numbers.
* Limits: 1 MB and 32 levels.

Text is handled as bytes. For JSON to be valid UTF-8, save the `.lua` file as UTF-8.

## Battle Pass

Read and reward the [Battle Pass](../muserver/customs/battle-pass.md).

| Function | Returns | Description |
|---|---|---|
| `BattlePassIsActive()` | 1 / 0 | `1` when the Battle Pass is on and a season is running. |
| `BattlePassGetSeason()` | number | Id of the current season. `0` with the Battle Pass off. |
| `BattlePassGetMaxLevel()` | number | Highest level of the season. |
| `BattlePassGetLevel(aIndex)` | number | Battle Pass level of the player. `0` when the player is not in game or the data has not arrived yet. |
| `BattlePassGetXp(aIndex)` | number | XP inside the current level. |
| `BattlePassGetXpNeeded(aIndex)` | number | XP needed to leave the current level. `0` at the highest level. |
| `BattlePassGetTotalXp(aIndex)` | number | Total XP of the season. |
| `BattlePassGetXpToday(aIndex)` | number | XP already counted against today's daily cap. |
| `BattlePassGetPlan(aIndex)` | number | Id of the premium plan of the account. `0` = free track only. |
| `BattlePassAddXp(aIndex, xp, planBonus)` | number | Gives XP and returns the amount **really credited**. |

`BattlePassAddXp`:

* It goes through the same **daily cap** as mission rewards. A script cannot give more than the cap you configured; the return value tells how much was accepted.
* It only works while a season is running.
* `xp` is limited to 1,000,000 per call.
* `planBonus = 1` applies the XP bonus of the player's premium plan first. `0` or left out = the exact amount.

```lua
-- 50 Battle Pass XP for each boss kill (monster class 275)
function BossXp_OnMonsterDie(aIndex, bIndex)
    if GetObjectClass(aIndex) ~= 275 or GetObjectType(bIndex) ~= 1 then
        return
    end

    local given = BattlePassAddXp(bIndex, 50, 1)
    if given > 0 then
        NoticeSend(bIndex, 1, "+" .. given .. " Battle Pass XP")
    end
end

BridgeFunctionAttach("OnMonsterDie", "BossXp_OnMonsterDie")
```

## VIP

The account level is the VIP level: `0` free, `1` to `3` VIP.

| Function | Returns | Description |
|---|---|---|
| `VipGetLevel(aIndex)` | number | Account level. Same value as `GetObjectAccountLevel`. |
| `VipGetExpireDate(aIndex)` | text | Date the level expires. Same value as `GetObjectAccountExpireDate`. |
| `VipSet(aIndex, level, days)` | 1 / 0 | Sets the account level (0 to 3) for a number of days (1 to 3650). |

`VipSet` uses the same path as the VIP item: the JoinServer saves the change and answers with the new level. So the new level appears in `VipGetLevel` **a moment later**, not on the next line of the script. Every call is written to the GameServer log.

```lua
if VipSet(aIndex, 1, 7) == 1 then
    NoticeSend(aIndex, 1, "You received 7 days of VIP 1!")
end
```

## Cosmetics

Read and grant items of the [Cosmetic Shop](../muserver/customs/cosmetic-shop.md). Ownership is per account.

| Function | Returns | Description |
|---|---|---|
| `CosmeticIsLoaded(aIndex)` | 1 / 0 | `1` when the player's cosmetic data has arrived from the DataServer. |
| `CosmeticHas(aIndex, kind, id)` | 1 / 0 | `1` when the account owns it. `kind`: `1` skin, `2` rune. `id`: 1 to 64. |
| `CosmeticGetBonus(aIndex, bonusType)` | number | Percent given by the active skin plus the active rune, for one bonus type. |
| `CosmeticGive(aIndex, kind, id)` | 1 / 0 | Grants a skin or rune for free. `1` = already owned, or the request was sent. |
| `CosmeticGetEquipped(aIndex)` | table | The skin and the rune the character has equipped: `{ Skin = id, Rune = id }`. |

Bonus types: `1` experience, `2` drop, `3` zen, `4` PvE damage, `5` PvE defense, `6` PvP damage, `7` PvP defense, `8` maximum HP, `9` attack speed.

`CosmeticGive` sends the request to the DataServer. The ownership appears in `CosmeticHas` when the DataServer answers. A cosmetic granted this way does not fire `OnCosmeticPurchase`.

`CosmeticGetEquipped` always returns the table. A field is `0` when nothing is equipped, the Cosmetic Shop is off, the player is not in game or the data has not arrived yet.

```lua
local equipped = CosmeticGetEquipped(aIndex)
if equipped.Skin == 3 then
    NoticeSend(aIndex, 1, "Nice skin!")
end
```

```lua
-- give skin 3 to whoever completes the event, once
function GiveEventSkin(aIndex)
    if CosmeticIsLoaded(aIndex) == 0 then
        return false                -- try again in a moment
    end
    if CosmeticHas(aIndex, 1, 3) == 1 then
        return true
    end
    return CosmeticGive(aIndex, 1, 3) == 1
end
```

## Limit Breaker

Read the state of the [Limit Breaker](../muserver/customs/limit-breaker.md) of a player. These functions only read: a script cannot give energy, activate or end the Limit Breaker.

| Function | Returns | Description |
|---|---|---|
| `LimitBreakGetLevel(aIndex)` | number | Mastery level of the character. `0` when the system is off, the player is not in game or the data has not arrived yet. |
| `LimitBreakIsActive(aIndex)` | 1 / 0, seconds | `1` while the Limit Breaker is active, `0` otherwise. Second value: seconds left of the activation (`0` when not active). |
| `LimitBreakGetEnergy(aIndex)` | energy, maximum | Energy in percent, as a whole number rounded down. Second value: the maximum, in percent (`EnergyMax` of `LimitBreakConfig.txt`). |
| `LimitBreakGetState(aIndex)` | number | State of the character, see below. |

| State | Meaning |
|---|---|
| 0 | No state |
| 1 | Locked (no item that unlocks it) |
| 2 | Charging |
| 3 | Ready |
| 4 | Active |
| 5 | Cooldown |

```lua
local active, secondsLeft = LimitBreakIsActive(aIndex)
if active == 1 then
    NoticeSend(aIndex, 1, "Limit Breaker: " .. secondsLeft .. " second(s) left.")
else
    local energy, max = LimitBreakGetEnergy(aIndex)
    NoticeSend(aIndex, 1, "Energy: " .. energy .. "% of " .. max .. "%")
end
```

To react at the moment a player activates it, use the [`OnLimitBreak`](events.md#onlimitbreak) event.

## Editor autocomplete

`Data/Script/System/Morpheus.d.lua` describes every function of this documentation for your code editor: the 250 standard functions, the 30 extras, `BridgeFunctionAttach` and the 48 events, with their arguments. The server never loads this file.

With it, the editor completes function names as you type, shows the arguments, and underlines a misspelled function before you send the script to the server.

### Visual Studio Code

1. Install the extension named **Lua** (the Lua Language Server).
2. Open the folder `MuServer/Data/Script` with **File > Open Folder**. The file inside `System/` is found by itself.

If you write your scripts in another folder, copy `Morpheus.d.lua` next to them, or point the extension at it in the settings of your workspace (`.vscode/settings.json`):

```json
{
    "Lua.runtime.version": "Lua 5.4",
    "Lua.workspace.library": [
        "C:/MuServer/Data/Script/System"
    ]
}
```

{% hint style="info" %}
Do not `require` this file from a script. It only holds descriptions, and it stops with an error if a script tries to load it. It is replaced on every update, like the rest of the `System/` folder.
{% endhint %}
