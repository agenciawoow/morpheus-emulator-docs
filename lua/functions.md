# Functions

Everything a script can call. The 250 standard functions have the same names and arguments used by Matrix-style scripts. Morpheus adds 30 more (timers, storage, JSON, Battle Pass, VIP, cosmetics, Limit Breaker), listed in [Morpheus extras](morpheus-extras.md).

## Where each function is

| Page | Groups |
|---|---|
| This page | [Server info](#server-info), [Log and misc](#log-and-misc), [Not supported](#not-supported) |
| [Player functions](functions-player.md) | Player getters, Player setters and actions |
| [World functions](functions-world.md) | Inventory, Items, Money, Monsters, Movement and maps, Effects, Party, Guild, Invasions |
| [Messages, commands and configuration](functions-messages.md) | Messages and notices, Commands, Configuration files |
| [Database (SQL)](sql.md) | The 11 `SQL...` functions |
| [Morpheus extras](morpheus-extras.md) | Timers, Storage, JSON, Battle Pass, VIP, Cosmetics, Limit Breaker |
| [Limits](limits.md) | Every fixed limit of the system, on one page |

## Conventions

### Object indexes

Players, monsters and NPCs are all "objects", and each one has an index. Events give you indexes (`aIndex`, `bIndex`), and most functions take one as the first argument.

```lua
-- send a notice to every player in game
for index = GetMinUserIndex(), GetMaxUserIndex() do
    if GetObjectConnected(index) == 3 then
        NoticeSend(index, 1, "Server restart in 5 minutes.")
    end
end
```

An index is reused after the object leaves. Do not keep an index for later without checking who is there: store the character name with it and compare (`GetObjectName(index) == name`).

### Invalid index policy

**An invalid index is never a script error.** If the index is out of range, the slot is empty, or the player is not in game:

* a function that reads returns a neutral value: `0`, an empty text `""`, `-1` where noted, or an empty table;
* a function that acts does nothing and returns `0`.

The same goes for a map that is not loaded, a coordinate outside 0 to 255 or a value outside the accepted range. Your script keeps running, and loops over every index are safe.

A script error is raised only when the **type** of an argument is wrong, for example a text where a number is expected.

### Return values

* Functions that act return `1` when the action was applied and `0` when it was not.
* Numbers with decimals passed where a whole number is expected are cut (`2.7` becomes `2`).

### Status markers

Most functions behave as scripts expect. Two markers appear in the tables when they do not:

| Marker | Meaning |
|---|---|
| **Partial.** | The function works, with a difference or a limit described next to it. |
| **Not supported.** | The function exists so ready-made scripts do not break, but it does nothing and returns the value shown. The first call writes one warning in the log. |

### Item index

Where a function asks for an item index, the value is `group * 512 + number`, with the group and number of `Item.txt`. Jewel of Bless (14,13) is `14 * 512 + 13`.

```lua
local function ItemIndex(group, number)
    return group * 512 + number
end
```

### Text

Script files may be saved as UTF-8 or ANSI. Text a script **sends** to players (notices, chat, mail) is converted automatically, so accents work either way. Text a script **reads** (character names, guild names, chat, columns from the database) comes exactly as the server holds it.

Every text has a maximum size, shown in the tables. Longer text is cut, never refused, except SQL queries (see [Database](sql.md)).

---

## Server info

| Function | Returns | Description |
|---|---|---|
| `GetGameServerCode()` | number | Server code of this GameServer (`ServerCode`). |
| `GetGameServerVersion()` | number | Game version of the server: `603` (Season 6). |
| `GetGameServerProtocol()` | number | Protocol of the server: `1` (Eng). |
| `GetGameServerCurUser()` | number | Players connected to this GameServer now. |
| `GetGameServerMaxUser()` | number | Maximum players of this GameServer. |
| `GetCustomerName()` | text | **Partial.** Returns the name of this server (`ServerName`). |
| `GetMaxIndex()` | number | End of the object index range. |
| `GetMinUserIndex()` | number | First index used by players. |
| `GetMaxUserIndex()` | number | End of the player index range. |
| `GetMinMonsterIndex()` | number | First index used by monsters and NPCs. |
| `GetMaxMonsterIndex()` | number | End of the monster index range. |
| `GetCastleSiegeState()` | number | **Partial.** Current state of Castle Siege, as a number (see below). |
| `GetCastleSiegeOwner()` | text | Name of the guild that owns the castle, `""` when it has no owner. |

`GetCastleSiegeState` values:

| Value | State | Value | State |
|---|---|---|---|
| -1 | None | 5 | Notify |
| 0 | Idle 1 | 6 | Ready |
| 1 | Guild registration | 7 | Siege started |
| 2 | Idle 2 | 8 | Siege ended |
| 3 | Mark registration | 9 | End of cycle |
| 4 | Idle 3 | | |

On a normal GameServer the value is the state synchronized from the Castle Siege server.

## Log and misc

| Function | Returns | Description |
|---|---|---|
| `LogPrint(text)` | nothing | Writes a line in the GameServer window and log. Up to 511 characters. All script output together is limited to 200 lines per second; the rest of that second is dropped. |
| `LogColor(color, text)` | nothing | The same, with a color: `0` black, `1` red, `2` green, `3` blue. Other values from 4 to 8 select the other colors of the GameServer window; anything else is black. |
| `GetTickCount()` | number | Milliseconds since the server machine started. Good for measuring short intervals. |
| `RandomGetNumber(max)` | number | Random whole number from `0` to `max - 1`. Returns `0` when `max` is 0 or less. |

`print(...)` also works: it writes a blue `[Lua]` line in the GameServer window and in `LOGS/LUA`.

```lua
LogColor(2, "[MyEvent] started with " .. GetGameServerCurUser() .. " players")

-- 30% chance
if RandomGetNumber(100) < 30 then
    LogPrint("lucky")
end
```

{% hint style="info" %}
`GetTickCount()` goes back to zero after about 49 days of machine uptime. For dates and long waits use `os.time()`, which returns seconds.
{% endhint %}

## Not supported

These functions exist, so a ready-made script that calls them loads and runs, but they have no effect on this server. Each one writes one warning in the log the first time it is called, unless noted.

### Security

These never return the real value, by design. No warning is logged.

| Function | Returns | Description |
|---|---|---|
| `GetObjectPassword(aIndex)` | `""` | **Not supported.** Account passwords never leave the server through Lua. |
| `GetObjectPersonalCode(aIndex)` | `""` | **Not supported.** The personal code of the account is not given to scripts. |
| `GetSpecialCode()` | `0` | **Not supported.** License data is not given to scripts. |

### Instances

This server has no instanced copies of maps. Everybody is in the open world.

| Function | Returns | Description |
|---|---|---|
| `InstanceCreate(map)` | `-1` | **Not supported.** No instance is created. |
| `InstanceDestroy(instanceID)` | `0` | **Not supported.** |
| `InstanceDestroyAll(map)` | `0` | **Not supported.** |
| `InstanceIsValid(instanceID)` | `0` | **Not supported.** |
| `InstanceGetMap(instanceID)` | `-1` | **Not supported.** |
| `InstanceMovePlayer(aIndex, instanceID, gate)` | `0` | **Not supported.** The player is not moved. |
| `InstanceMovePlayerEx(aIndex, instanceID, map, x, y)` | `0` | **Not supported.** The player is not moved. |
| `InstanceRemovePlayer(aIndex, exitGate)` | `0` | **Not supported.** The player is not moved. |
| `InstanceGetPlayerInstance(aIndex)` | `-1` | **Not supported.** `-1` means open world. |
| `InstanceSetPlayerInstance(aIndex, instanceID)` | `0` | **Not supported.** |
| `InstanceClearPlayerInstance(aIndex)` | `0` | **Not supported.** |
| `InstanceSpawnMonster(instanceID, class, map, x, y, dir)` | `-1` | **Not supported.** No monster is created. |
| `InstanceRegisterMonster(instanceID, monsterIndex)` | `0` | **Not supported.** |
| `InstanceClearMonsters(instanceID)` | `0` | **Not supported.** |
| `InstanceGetMonsterInstance(monsterIndex)` | `-1` | **Not supported.** `-1` means open world. |
| `InstanceGetPlayers(instanceID)` | empty table | **Not supported.** |
| `InstanceSameLayer(aIndex, bIndex)` | `1` or `0` | **Partial.** With no instances everyone is in the same layer: returns `1` when both objects exist. |

### Clones and client messages

| Function | Returns | Description |
|---|---|---|
| `CreateCloneByName(name, map, x, y, dir)` | `0` | **Not supported.** No clone is created. |
| `DeleteCloneByName(name)` | `0` | **Not supported.** |
| `Send(aIndex, text)` | `0` | **Not supported.** Text channel to a script running in the game client. Client-side Lua is planned. |
| `SendAll(text)` | `0` | **Not supported.** The same, for all players. |

The warning looks like this, with the script and line of the first call:

```
[Lua] MyScript.lua:27: a funcao InstanceCreate nao e' suportada neste servidor (devolve o valor padrao)
```
