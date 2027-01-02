# Running ready-made scripts

Morpheus uses the same function and event names as Matrix-style Lua scripts. Most scripts written for those servers load and run with no change. This page tells you what to expect, what behaves differently, and how to find what a script needs that this server does not have.

## Quick start

1. Turn the system on: `MorpheusLuaSystem = 1` (see [Lua scripting](README.md#turn-it-on)).
2. Copy the `.lua` files to `MuServer/Data/Script`. Files the script loads with `require` keep their subfolders.
3. Type `/reload lua` in game.
4. Read the GameServer log, or `GameServer/LOGS/LUA/YYYY-MM-DD.txt`. Every problem is listed with the file and the line.

{% hint style="warning" %}
A script has full access to your game database. Read a script before installing it, and only use scripts from people you trust.
{% endhint %}

## What works unchanged

| What | Details |
|---|---|
| Attaching events | `BridgeFunctionAttach("OnCharacterEntry", "MyFunction")`, with the 32 standard event names. |
| The usual first lines | `require "System\\ScriptCore"` and `require "System\\ScriptDefines"` work, even though nothing needs to be loaded. |
| The 250 standard functions | All of them exist, with the same names and the same order of arguments. A few behave differently or do nothing: see below. |
| Folder layout | Scripts in `Data/Script`, settings in `GameServerInfo - Lua.dat`, `DisableOn<Event>` keys. |
| SQL | `SQLConnect`, `SQLQuery`, `SQLFetch`, `SQLGet...`, `SQLAsyncQuery` and `OnSQLAsyncResult`. |
| Old Lua helpers | `unpack`, `loadstring`, `table.getn`, `table.foreach`, `table.foreachi`, `math.pow`, `math.mod`, `string.gfind`. |

## Differences worth knowing

Most scripts never notice these. Check the ones that match what your script does.

### Players

| Function | On this server |
|---|---|
| `SetObjectMap`, `SetObjectMapX`, `SetObjectMapY` | Each call **teleports the player at once**. A script that calls the three in a row moves the player three times: replace them with one `MoveUserEx(aIndex, map, x, y)`. Players only. |
| `SetObjectLife` | Keeps the life between 1 and the maximum. It cannot set 0; use `KillPlayer`. |
| `SetObjectAddLife`, `SetObjectMaxLife`, and the shield and BP versions | On a player the value lasts until the next attribute recalculation. |
| `SetObjectChatLimitTime` | The mute is counted in minutes: seconds are rounded up. |
| `SetUserReset`, `SetUserMasterReset` | Saved to the database at once. The day, week and month reset counters of the character go back to zero. |
| `MasterSkillTreeRebuild` | Only group `0` (the whole tree). |
| `PermissionRemove` (1 to 12) | The server records the permission but does not block the action by itself. Check `PermissionCheck` in the matching event. See [Permissions](functions-player.md#permissions). |
| `SetObjectSkillBlockTime` | The time is in **milliseconds**, up to 24 hours. A time of 0 or less, or left out, removes the block. The skill is the skill index of the server. See [PK, chat and account](functions-player.md#pk-chat-and-account). |
| `GetObjectIndexByName` | Upper and lower case must match. |
| `GetObjectPassword`, `GetObjectPersonalCode` | Always `""`. |
| `GetSpecialCode` | Always `0`. |
| `GetCustomerName` | Returns the server name. |
| `GetEventEntryLimit` | Always `"Unlimited"` for a valid player. |
| `GetGameServerVersion`, `GetGameServerProtocol` | `603` and `1`. |

### Items, money and monsters

| Function | On this server |
|---|---|
| `MonsterCreate` | Returns **`-1`** when it fails, not `0`. Here `0` is a valid index. Change `if index == 0` to `if index == -1`. The monster does not respawn; delete it with `MonsterDelete`. |
| `ItemGiveEx` | Checks the inventory space first and returns `0` when the item does not fit. The item appears a moment later. |
| `ItemGive` | Gives one full opening of the item bag; what does not fit falls at the player's feet. |
| `ItemDropEx` | `aIndex` must be a player in game. |
| `InventoryDelItemIndex` | Does not delete personal shop slots. |
| `ItemSetSpecialOption` | Refuses slot 0 of an item that has a skill. |
| `GetItemLevelName` | Returns the base name of the item. |
| `MoneyDrop` | The fifth argument is ignored. |
| `ObjectGetCoin` | The fourth value is always `0`. |
| `ObjectSubCoin` | Checks the balance first: if any coin is short, nothing is removed. |
| `MonsterSummonCreate` | The summon stays until the player leaves. |

### Messages

| Function | On this server |
|---|---|
| `NoticeSend`, `NoticeSendToAll`, `NoticeGlobalSend` | Type `0` = golden text in the middle of the screen, `1` = system line in the chat, `10` to `15` = sliding banner. Avoid type `2` (guild notice format). Text up to 249 characters (127 for the global one). See [Notice types](functions-messages.md#notice-types). |
| `NoticeType` | Color, opacity and speed only apply to the sliding types, 10 to 15. The speed is divided by 10; `0` = default speed. |
| `NoticeLangGlobalSend` | Reaches the players of this GameServer only. |
| `MessageSend`, `MessageSendToAll` | Colors are mapped to the chat channels the client has, with no sender name. The two functions use different color numbers. See [the tables](functions-messages.md#messagesend-and-messagesendtoall). |
| `ChatTargetSend` | Only the target player sees the bubble, and only if the speaker is on that player's screen. |
| `SendTimeLimit` | The time is in seconds and shows as `MM:SS` only up to 10:59. **The client does not count down by itself**: send the new value every second. The text is sent as a system line, so pass `""` while counting. |
| `PostSend` | Four post styles (types 1 to 4); reaches this GameServer only. Text up to 99 characters. |
| `SendFriendMemo` | Text up to 995 characters. The letter is dropped without notice when the recipient does not exist, is below level 6 or already has 50 letters. |
| `Send`, `SendAll` | Do nothing yet (client-side Lua is planned). |

### Guild, party and world

| Function | On this server |
|---|---|
| `ObjectGuildAddMember`, `ObjectGuildDelMember`, `SetObjectGuildStatus` | The change is requested and happens a moment later. Refused during the siege. The guild master cannot be removed or changed. |
| `SetObjectGuildNotice` | Saved to the database and sent to the members. |
| `PartyDelMember` | With 2 members, removing one ends the party. |
| `GetCastleSiegeState` | Returns the state as a number, `-1` to `9`. |
| `Instance...` functions, `CreateCloneByName`, `DeleteCloneByName` | Not available. See [Not supported](functions.md#not-supported). |

### Events

| Event | On this server |
|---|---|
| `OnUserRespawn` | `KillerType` as scripts expect: `0` monster or environment, `1` player, `2` guild war, `3` duel. A death with no registered killer (poison, reflected damage) repeats the value of the previous death. |
| `OnMonsterDieGiveItem` | Covers the common monster drop (item or zen) and the drops of `ItemDrop.txt`. Event item bags, quest drops and the drops of events and invasions do not pass here. |
| `OnResetCommand`, `OnMasterResetCommand` | Fire for the command, the automatic reset and a reset asked through an NPC. |
| `OnUserDamage` | Only damage dealt by players. Elemental, reflected, poison and summon damage do not pass here. |
| `OnUserExperience` | The number shown on screen is the one from before the script; the character receives the value the script returned. |
| `OnPotionInfinite` | Antidote is not covered. |
| `OnCommandManager` | Commands created this way share one delay counter. |
| `OnChaosMixResult` | Only successful mixes. Built-in mixes outside the list of 14 arrive as `1000 + N`. |
| `OnPacketRecv` | Never fires yet. |

### Sandbox

| In the script | On this server |
|---|---|
| `io.open`, `os.execute`, `os.remove`, `os.rename`, `os.getenv`, `os.exit`, `dofile`, `loadfile`, `debug`, `package.loadlib` | Blocked. The call raises a script error and is logged as `BLOQUEADO`. See [Security](README.md#security). |
| `require` | Only files inside `Data/Script`. |
| Compiled scripts | Not accepted. Use the plain text `.lua`. |
| `ConfigReadNumber`, `ConfigReadString`, `ConfigSaveString` | Limited to the server data folders. `ConfigSaveString` refuses a file over 1 MB and more than 200 new files per script load. See [Configuration files](functions-messages.md#configuration-files). |
| `BridgeFunctionAttach` | Up to 64 handlers per event. A handler given by name must be a plain global name, up to 64 characters (`MyTable.Function` is not accepted: pass the function itself). |
| `CommandSend` | Refuses `/reload` commands. |
| Slow handlers | A call that takes more than half of `LuaMaxExecMs` is logged as slow and counts as an error. A script that is slow many times is disabled like one with errors. |
| SQL | `SQLQuery` accepts up to 4096 characters and `SQLAsyncQuery` up to 2048. Commands that leave the database are refused by default. See [Database](sql.md). |

A script that writes its own log or data file with `io.open` needs a small change: use `LogPrint` for logs, and [Storage](morpheus-extras.md#storage) or `ConfigSaveString` for data.

All the fixed limits are on one page: [Limits](limits.md).

## Reading the log

After `/reload lua`, look for these lines.

**A function that does nothing here.** Shown once per function, with the script and line of the first call:

```
[Lua] MyScript.lua:48: a funcao InstanceCreate nao e' suportada neste servidor (devolve o valor padrao)
```

The script keeps running and the function returns its failure value. If the feature matters to the script (for example a dungeon that depends on instances), that part of the script will not work.

**An event this server does not have.** The attach line is ignored:

```
[Lua] MyScript.lua:12: evento 'OnSomethingElse' nao existe neste servidor (ignorado)
```

**Something blocked by the sandbox:**

```
[Lua] BLOQUEADO: 'io.open' chamado em MyScript.lua:3
```

**A script that did not load**, with the reason:

```
[Lua] ERRO em MyScript.lua (script NAO carregado): MyScript.lua:12: unexpected symbol near '='
```

**An error while running**, with the call stack. After `LuaMaxErrorsPerScript` errors the script is disabled until the next `/reload lua`:

```
[Lua] ERRO em MyScript.lua: MyScript.lua:40: attempt to index a nil value (local 'player')
[Lua] MyScript.lua DESATIVADO apos 5 erros. Corrija o arquivo e use /reload lua.
```

## Lua 5.4 notes

Morpheus runs Lua 5.4. Many ready-made scripts were written for Lua 5.1. The language is almost the same; these are the differences that show up in practice.

### Whole numbers and decimals

Lua 5.4 has two kinds of number: whole numbers (`5`) and numbers with decimals (`5.0`). The `/` division always gives a number with decimals.

```lua
print(10 / 2)       --> 5.0   (Lua 5.1 printed 5)
print(10 // 2)      --> 5     (whole division)
print(7 // 2)       --> 3
```

This matters when the result is shown to a player or put in a query:

```lua
local minutes = seconds / 60
NoticeSend(aIndex, 1, "Time: " .. minutes)               -- "Time: 5.0"

local minutes = seconds // 60
NoticeSend(aIndex, 1, "Time: " .. minutes)               -- "Time: 5"
```

Use `//`, or `math.floor(x)`, wherever a whole number is expected.

`string.format("%d", x)` raises an error when `x` has a fraction (`2.5`). In Lua 5.1 it was cut without warning. Use `math.floor(x)` first.

Passing a number with decimals to a server function is fine: the server cuts it (`MoveUserEx(aIndex, 0, 125.7, 130.2)` uses 125 and 130).

### What was kept for old scripts

These do not exist in plain Lua 5.4, but Morpheus provides them:

| Old name | Same as |
|---|---|
| `unpack(t)` | `table.unpack(t)` |
| `loadstring(text)` | `load(text)` (text only) |
| `table.getn(t)` | `#t` |
| `table.foreach(t, f)`, `table.foreachi(t, f)` | a `for` loop with `pairs` / `ipairs` |
| `math.pow(a, b)` | `a ^ b` |
| `math.mod(a, b)` | `math.fmod(a, b)` |
| `string.gfind` | `string.gmatch` |

### What does not exist

| Old name | What to do |
|---|---|
| `setfenv`, `getfenv`, `module` | Rare in game scripts. Rewrite that part with local tables. |
| `table.maxn` | Use `#t`. |
| `bit32` or a `bit` library | Lua 5.4 has bit operators built into the language, see below. |
| `string.dump` | Removed: compiled code is not accepted. |

### Other small things

* Bit operations are written with operators: `a & b` (and), `a ~ b` (exclusive or), `a << n`, `a >> n` and `~a` (not). The "or" operator is the vertical bar.
* `math.random(a, b)` needs whole numbers. `math.random(1, 2.5)` is an error.
* `goto` is a reserved word in Lua 5.4. A variable named `goto` must be renamed.
* From the `os` library only `os.time`, `os.date`, `os.clock` and `os.difftime` exist.

## If a script still does not work

1. Read the first error of the log, not the last. Later errors are often a consequence of the first.
2. Search this documentation for the function named in the error. The [Functions](functions.md) pages say what each one returns here.
3. Turn off one event at a time with `DisableOn<Event> = 1` to find which part of the script causes the problem.
4. Test on a test server before the live one. `/reload lua` makes each try take seconds.
