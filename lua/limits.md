# Limits

Every fixed limit of the Lua system, on one page. The limits exist so that one wrong script cannot fill the memory, the disk or the log of the GameServer.

Reaching a limit is **not** a script error, unless noted: the function returns `0` (or `nil`), and a warning with the script and line goes to the log.

The three limits you can change are keys of `GameServerInfo - Lua.dat`: `LuaMemoryLimitMB`, `LuaMaxExecMs` and `LuaMaxErrorsPerScript`. See [GameServerInfo - Lua](../muserver/gameserver/lua.md). Everything else on this page is fixed.

## Scripts and events

| Item | Limit |
|---|---|
| Handlers per event | 64. See [BridgeFunctionAttach](events.md#bridgefunctionattach). |
| Handler name in `BridgeFunctionAttach` | A plain global name: letters, digits and `_`, up to 64 characters. To attach a local function or a function inside a table, pass the function itself. |
| Time of one call | `LuaMaxExecMs` (default 2000 ms). The call is stopped at the limit and logged as an error. |
| Slow call | A call that finishes but takes more than half of `LuaMaxExecMs` is logged as slow and **counts as an error**. |
| Time waiting for the database in a synchronous query | Not counted against `LuaMaxExecMs`, up to 30 seconds per call. For the slow-call rule only the first second is forgiven, so a handler that waits several seconds for `SQLQuery` counts as an error. Use `SQLAsyncQuery`. |
| `os.date` format | 256 characters. |
| Errors per script | `LuaMaxErrorsPerScript` (default 5). After that the script is disabled until the next reload. |
| Memory of all scripts | `LuaMemoryLimitMB` (default 256 MB). |
| Log output | 200 lines per second for all scripts together. The rest of that second is dropped, with one warning. |
| `LogPrint`, `LogColor` | 511 characters per line. |
| Warnings about wrong arguments in the [extras](morpheus-extras.md) | 40 per script load. |
| Queue of `OnBattlePassLevelUp`, `OnLimitBreak`, `OnCosmeticPurchase`, `OnShopPurchase` | 2000 events waiting. New ones are dropped, with a warning. See [Delivery of these four events](events.md#delivery-of-these-four-events). |

## Messages and commands

Longer text is cut, never refused, except where noted.

| Item | Limit |
|---|---|
| `NoticeSend`, `NoticeSendToAll`, `NoticeType` | 249 characters. |
| `NoticeGlobalSend`, `NoticeLangGlobalSend` | 127 characters. |
| `MessageSend`, `MessageSendToAll`, `ChatTargetSend` | 159 characters. |
| `PostSend` | Name 10 characters, text 99. |
| `SendFriendMemo` | Names 1 to 10 characters, subject 1 to 31, text 1 to 995. Outside that the letter is **refused**. |
| `SendTimeLimit` | 0 to 65535 seconds. The client shows the time only up to 10:59. |
| `CommandSend` | 179 characters. `/reload` commands are refused. A chain of commands calling scripts is cut at the second level. |
| `CommandGetArgString` | 255 characters per word. |
| `SetObjectSkillBlockTime` | 24 hours per block, 32 blocked skills per player. |

## Configuration files

| Item | Limit |
|---|---|
| Group and key names | 1 to 64 characters. |
| Value | 1024 characters. |
| `ConfigSaveString`, file size | Refused when the file is already over 1 MB. |
| `ConfigSaveString`, new files | 200 new files per script load. The count starts again on each load or reload. |
| Paths | `..` in the middle, absolute paths, drive letters, `:`, `~`, wildcards, device names, junctions and symbolic links are refused. See [What is refused](functions-messages.md#what-is-refused). |

## Timers

| Item | Limit |
|---|---|
| Timers alive at the same time | 512. |
| Interval | 100 ms to 24 hours. A value outside is brought to the nearest limit. |
| Precision | 100 ms. |
| Timer functions run per 100 ms check | 64. The others run on the next check. |
| Function name | A plain global name, up to 64 characters. |

See [Timers](morpheus-extras.md#timers).

## Storage

| Item | Limit |
|---|---|
| Key | 1 to 64 characters: letters, digits, `_`, `.` and `-`. |
| Value | 4096 bytes. |
| One scope | 2000 keys and 2 MB. |
| The `Storage` folder | 20000 scope files and 512 MB in total. |
| In memory | 500 scopes and 64 MB. Saved scopes leave the memory and are read again when needed. |
| Saving | About every 5 seconds, and on `/reload lua` and shutdown. |
| Shared folder | A change saved by another GameServer is seen within about 2 seconds. |

Several GameServers can share the folder: different keys of the same scope never overwrite each other, and the same key keeps the last write. A counter that two servers read, add to and write back must go to the database. See [Several GameServers](morpheus-extras.md#several-gameservers).

## JSON

| Item | Limit |
|---|---|
| Text size, in `JsonEncode` and `JsonDecode` | 1 MB. |
| Nesting | 32 levels. |

In `JsonEncode` going past a limit **is a script error**. In `JsonDecode` it returns `nil` and a message. See [JSON](morpheus-extras.md#json).

## Database (SQL)

| Item | Limit |
|---|---|
| `SQLQuery` text | 4096 characters. A longer query is refused whole, never cut. |
| `SQLAsyncQuery` text | 2048 characters, refused whole when longer. |
| `SQLAsyncQuery` label and param | 256 and 4096 characters. |
| `SQLConnect` arguments | 32 characters each. |
| One field | 8000 bytes. |
| Columns per result | 128. |
| One asynchronous result | 5000 rows or 4 MB. The rest is dropped, with a warning. |
| Asynchronous queries waiting to run | 1000. Beyond that `SQLAsyncQuery` returns `0`. |
| Asynchronous results waiting for delivery | 256 results or 64 MB. The background queries wait, and near 64 MB `SQLAsyncQuery` returns `0` until there is room. |
| Timeouts | `LuaSQLLoginTimeout`, `LuaSQLQueryTimeout`, `LuaSQLAsyncQueryTimeout`. |

The text of a query is sent to the database in the Windows-1252 code page. See [Limits and timeouts](sql.md#limits-and-timeouts).
