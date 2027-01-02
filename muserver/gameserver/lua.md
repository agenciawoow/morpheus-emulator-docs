# GameServerInfo - Lua

## What it does

The limits and switches of the [Morpheus Lua System](../../lua/README.md): how much memory and time scripts may use, the database connection used by scripts, and one switch per script event.

This file does **not** turn Lua on. The master switch is `MorpheusLuaSystem` in [GameServerInfo - Common](common.md#morpheus-lua-system). While that key is `0`, this file is not read at all.

## Where it lives

- `GameServer/Data/GameServerInfo - Lua.dat`
- `GameServerCS/Data/GameServerInfo - Lua.dat` (separate copy, if the Castle Siege server also runs scripts)

INI format, one section `[GameServerInfo]`. Each GameServer has its own copy. Updates never overwrite this file.

If the file or a key is missing, the default of the tables below is used.

## Reload

`/reload lua` re-reads this file and loads every script again. So does **Reload > Reload Lua** in the GameServer window, and a GameServer restart.

---

## Script limits

These protect the GameServer from a script that is wrong or badly written. See [When a script has an error](../../lua/README.md#when-a-script-has-an-error).

| Key | Default | Values | Description |
|---|---|---|---|
| `LuaMemoryLimitMB` | 256 | 8 to 1024 | Maximum memory of all scripts together, in MB. A script that goes past it gets a normal script error (`not enough memory`); the server is not affected. |
| `LuaMaxExecMs` | 2000 | 50 to 60000 | Maximum time of **one** script call, in milliseconds. An endless loop is stopped at this limit and logged as an error. Time spent waiting for a synchronous SQL query is not counted, up to 30 seconds per call. A call that takes more than half of this limit is logged as slow and counts as an error. |
| `LuaMaxErrorsPerScript` | 5 | 1 or more | Number of run-time errors after which a script is **disabled**. It comes back on the next `/reload lua`. |

## Database (SQL)

Connection used by `SQLConnect()` with no arguments, and by `SQLQuery` / `SQLAsyncQuery` when the script did not connect first. Filling these keys keeps the password out of the script files. Page: [Database (SQL)](../../lua/sql.md).

| Key | Default | Values | Description |
|---|---|---|---|
| `LuaSQLOdbc` | (empty) | text, up to 32 | Name of the ODBC data source. |
| `LuaSQLUser` | (empty) | text, up to 32 | Database login. |
| `LuaSQLPass` | (empty) | text, up to 32 | Database password. Scripts cannot read this key, nor the two above. |
| `LuaSQLAllowSystemCommands` | 0 | 0, 1 | `0` = commands that leave the database are refused (`xp_cmdshell`, `BACKUP`, `OPENROWSET`, `EXEC` of text built at run time and similar). `1` = any SQL passes. |
| `LuaSQLLoginTimeout` | 5 | 1 to 30 | Seconds to wait for the connection. |
| `LuaSQLQueryTimeout` | 15 | 1 to 120 | Seconds a synchronous query may take. |
| `LuaSQLAsyncQueryTimeout` | 60 | 1 to 600 | Seconds an asynchronous query may take. |

{% hint style="warning" %}
Use a SQL Server login **without the `sysadmin` role** for scripts, with access only to the game database. The login is the real protection; `LuaSQLAllowSystemCommands = 0` is the second barrier.
{% endhint %}

## Turning events off, one by one

`0` = the scripts attached to that event are called. `1` = they are not called.

Turning an event off does not change any rule of the game. It only stops the scripts from being called for that event. Use it to switch off one behavior of a ready-made script without editing it, or to rule out an event when looking for a problem. Page: [Events](../../lua/events.md).

### Standard events

| Key | Default | Values | Description |
|---|---|---|---|
| `DisableOnReadScript` | 0 | 0, 1 | After the scripts are loaded. |
| `DisableOnShutScript` | 0 | 0, 1 | Before the scripts are closed. |
| `DisableOnTimerThread` | 0 | 0, 1 | Every second. |
| `DisableOnCommandManager` | 0 | 0, 1 | A command of `Command.txt` was typed. |
| `DisableOnCommandDone` | 0 | 0, 1 | A command finished. |
| `DisableOnCommandManagerDirect` | 0 | 0, 1 | Any `/command` was typed. Turning this off disables the commands created by scripts. |
| `DisableOnCharacterEntry` | 0 | 0, 1 | A player entered the game. |
| `DisableOnCharacterClose` | 0 | 0, 1 | A player left the game. |
| `DisableOnNpcTalk` | 0 | 0, 1 | A player clicked an NPC. |
| `DisableOnMonsterDie` | 0 | 0, 1 | A monster was killed. |
| `DisableOnMonsterDieGiveItem` | 0 | 0, 1 | A monster is about to drop an item or zen. |
| `DisableOnUserDie` | 0 | 0, 1 | A player died. |
| `DisableOnUserRespawn` | 0 | 0, 1 | A player is about to respawn. |
| `DisableOnCheckUserTarget` | 0 | 0, 1 | A player attacks another player. |
| `DisableOnCheckUserKiller` | 0 | 0, 1 | PK status is about to be given. |
| `DisableOnUserItemPick` | 0 | 0, 1 | A player picks an item up. |
| `DisableOnUserItemDrop` | 0 | 0, 1 | A player drops an item. |
| `DisableOnUserItemMove` | 0 | 0, 1 | A player moves an item. |
| `DisableOnUserMove` | 0 | 0, 1 | A player uses the move window or `/move`. |
| `DisableOnUserWalk` | 0 | 0, 1 | A player walks. |
| `DisableOnPacketRecv` | 0 | 0, 1 | Text from a client-side script. Not available yet: this event never fires. |
| `DisableOnUserLevelUp` | 0 | 0, 1 | A player gained a level. |
| `DisableOnUserDamage` | 0 | 0, 1 | A player deals damage. |
| `DisableOnUserExperience` | 0 | 0, 1 | A player gains experience. |
| `DisableOnSQLAsyncResult` | 0 | 0, 1 | Answer of an asynchronous query. With `1` the answers are discarded. |
| `DisableOnPotionInfinite` | 0 | 0, 1 | A potion is about to be consumed. |
| `DisableOnReloadMonster` | 0 | 0, 1 | The monsters were reloaded. |
| `DisableOnChaosMixResult` | 0 | 0, 1 | A Chaos Machine mix succeeded. |
| `DisableOnCheckItemUse` | 0 | 0, 1 | A player uses an item. |
| `DisableOnCheckItemSell` | 0 | 0, 1 | A player sells an item to an NPC. |
| `DisableOnResetCommand` | 0 | 0, 1 | A reset was completed. |
| `DisableOnMasterResetCommand` | 0 | 0, 1 | A master reset was completed. |

### Morpheus events

| Key | Default | Values | Description |
|---|---|---|---|
| `DisableOnUserChat` | 0 | 0, 1 | A player sent a chat message. |
| `DisableOnTradeComplete` | 0 | 0, 1 | A trade finished. |
| `DisableOnPartyCreate` | 0 | 0, 1 | A party was created. |
| `DisableOnPartyJoin` | 0 | 0, 1 | A player joined a party. |
| `DisableOnPartyLeave` | 0 | 0, 1 | A player left a party. |
| `DisableOnGuildCreate` | 0 | 0, 1 | A guild was created. |
| `DisableOnGuildJoin` | 0 | 0, 1 | A player joined a guild. |
| `DisableOnGuildLeave` | 0 | 0, 1 | A member left a guild. |
| `DisableOnGuildDestroy` | 0 | 0, 1 | A guild was disbanded. |
| `DisableOnMonsterSpawn` | 0 | 0, 1 | A monster was created or respawned. |
| `DisableOnMinuteTick` | 0 | 0, 1 | Every minute. |
| `DisableOnUserItemUse` | 0 | 0, 1 | A player asked to use an item. |
| `DisableOnBattlePassLevelUp` | 0 | 0, 1 | The Battle Pass level of a player went up. |
| `DisableOnLimitBreak` | 0 | 0, 1 | A player activated the Limit Breaker. |
| `DisableOnCosmeticPurchase` | 0 | 0, 1 | A player bought a skin or rune in the Cosmetic Shop. |
| `DisableOnShopPurchase` | 0 | 0, 1 | A purchase in the Morpheus Shop was charged. |

---

## Example

A server that reads a ranking with scripts, with a dedicated database login, a tighter time limit and the walk event switched off:

```ini
[GameServerInfo]
LuaMemoryLimitMB = 256
LuaMaxExecMs = 500
LuaMaxErrorsPerScript = 5

LuaSQLOdbc = MuOnline
LuaSQLUser = lua_scripts
LuaSQLPass = choose-a-strong-password
LuaSQLAllowSystemCommands = 0
LuaSQLLoginTimeout = 5
LuaSQLQueryTimeout = 5
LuaSQLAsyncQueryTimeout = 60

DisableOnUserWalk = 1
```

## Rules and pitfalls

- This file is read only when `MorpheusLuaSystem = 1`, and again on every `/reload lua`.
- Scripts cannot write to this file and cannot read its `LuaSQL*` keys.
- `LuaMaxExecMs` is per call, not per script. A lower value makes the server react faster to a stuck script, but a script that really needs a long loop (for example when loading) will be stopped too.
- A disabled script (after `LuaMaxErrorsPerScript` errors) loses its events and its timers until the next `/reload lua`. Fix the file first; the log names the script, the line and the error.
- Errors are shown in red in the GameServer window and kept in full in `GameServer/LOGS/LUA/YYYY-MM-DD.txt`. Script output is limited to 200 lines per second.
- The limits that are not keys of this file (handlers per event, timers, storage, JSON, SQL results) are fixed. They are listed in [Limits](../../lua/limits.md).
