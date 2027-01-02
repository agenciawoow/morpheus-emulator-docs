# Lua scripting

Morpheus Lua System lets you add your own rules to the GameServer with `.lua` scripts: custom commands, rewards, events, timers, NPC behavior and more, without touching the server executable.

The function and event names follow the ones used by Matrix-style Lua scripts (`BridgeFunctionAttach`, `OnCharacterEntry`, `GetObjectName`, `ItemGiveEx`, `SQLQuery`...), so most ready-made scripts run with no change. On top of that Morpheus adds timers, a simple storage, JSON, extra events and functions for its own systems.

{% hint style="info" %}
Lua is **off by default**. Nothing is loaded, read or created until you turn the switch on.
{% endhint %}

## Turn it on

In `GameServer/Data/GameServerInfo - Common.dat`:

```ini
; Morpheus Lua System: 0 = off (nothing is created or read) | 1 = on
MorpheusLuaSystem = 1
```

Then restart the GameServer, or type `/reload common` followed by `/reload lua` in game with a GM account. Do the same in every GameServer that should run scripts (GameServerCS included).

With `MorpheusLuaSystem = 0` the server does not create the Lua engine, does not read the `Script` folder or `GameServerInfo - Lua.dat`, and every script hook returns immediately.

## Where scripts live

```
MuServer/
  Data/
    Script/
      System/              <- shipped by Morpheus, replaced on every update
        ScriptCore.lua
        ScriptDefines.lua
        Morpheus.d.lua     <- autocomplete for your editor, not loaded by the server
      Examples/            <- samples, NOT loaded
      Storage/             <- created by StorageSet, one file per scope
      MyScript.lua         <- your scripts: every *.lua here is loaded
```

* Every `.lua` file directly inside `Data/Script` is loaded, in alphabetical order.
* Subfolders are not loaded on their own. Use `require` to load a file from a subfolder: `require "MyFolder\\Utils"`.
* Updates only replace `System/` and `Examples/`. Your scripts and your `GameServerInfo - Lua.dat` are never overwritten.

## Your first script

Create `Data/Script/Welcome.lua`:

```lua
require "System\\ScriptCore"

function Welcome_OnEntry(aIndex)
    NoticeSend(aIndex, 1, "Welcome, " .. GetObjectName(aIndex) .. "!")
end

BridgeFunctionAttach("OnCharacterEntry", "Welcome_OnEntry")
```

Type `/reload lua` in game. The GameServer log shows:

```
[Lua] carregado: Welcome.lua
[Lua] 1 script(s) carregado(s), 0 com erro
```

`BridgeFunctionAttach(event, functionName)` connects one of your functions to a server event. Several scripts can listen to the same event. See [Events](events.md) for the full list and [Functions](functions.md) for everything a script can call.

## Reloading

| How | What it does |
|---|---|
| `/reload lua` (or `/reload script`) | Calls `OnShutScript`, closes every script, loads everything again, calls `OnReadScript`. |
| **Reload > Reload Lua** in the GameServer window | Same as `/reload lua`. |
| `/reload all` | Includes the Lua reload. |
| GameServer restart | Same as a reload. |

A reload removes everything scripts created: monsters spawned with `MonsterCreate`, timers, open SQL connections. Players stay online.

## When a script has an error

A broken script never stops the GameServer. Only that script is affected.

| Situation | What happens |
|---|---|
| Syntax error, or error while loading | The file is **not loaded**. The log shows the file, the line and the message. The other scripts load normally. |
| Error while running (inside an event) | The error is logged with file, line and call stack. The game continues as if the script had returned nothing. |
| The same script fails `LuaMaxErrorsPerScript` times | The script is **disabled** until the next `/reload lua`. |
| Endless loop | The call is aborted after `LuaMaxExecMs` milliseconds and logged as an error. This also covers heavy `string.find` / `gsub` patterns. |
| Slow call | A call that finishes but takes more than half of `LuaMaxExecMs` is logged as `LENTO` and counts as an error. |
| Script uses too much memory | The allocation fails with `not enough memory`, as a normal script error. |

Errors appear in red in the GameServer window and, in full, in `GameServer/LOGS/LUA/YYYY-MM-DD.txt`:

```
[Lua] ERRO em Rewards.lua (script NAO carregado): Rewards.lua:12: unexpected symbol near '='
[Lua] ERRO em Events.lua: Events.lua:40: attempt to index a nil value (local 'player')
[Lua]   stack traceback:
[Lua]   Events.lua:40: in function 'Events_OnDie'
```

Fix the file and type `/reload lua`.

The log accepts up to 200 lines per second from scripts. Beyond that, the rest of that second is dropped and one warning is written, so a `print` inside a loop cannot fill the disk.

## Security

Scripts run in a sandbox. A script can only use the functions listed in this documentation.

| Blocked | Why |
|---|---|
| `io`, `os.execute`, `os.remove`, `os.rename`, `os.getenv`, `os.exit` | No access to files or programs outside the allowed folders. |
| `dofile`, `loadfile`, `package.loadlib`, `debug` | No loading of files from other places, no native libraries. |
| `__gc` in a metatable | `setmetatable` refuses it. A finalizer could run outside the time limit. |
| Compiled scripts (bytecode) | Only plain text `.lua` is accepted. |
| `require` outside `Data/Script` | `..`, drive letters and absolute paths are refused. |
| Network, memory and process functions | They do not exist. A script cannot send files anywhere. |
| License and key files, executables | `ConfigRead*` / `ConfigSaveString` refuse them. |
| Account passwords | `GetObjectPassword` always returns an empty text. |

Every blocked attempt is logged with the script name and the line:

```
[Lua] BLOQUEADO: 'io.open' chamado em Suspicious.lua:3
```

What is still available from the standard library: `string`, `table`, `math`, `utf8`, `coroutine`, and from `os` only `time`, `date`, `clock` and `difftime`.

{% hint style="warning" %}
SQL is open to scripts, as in Matrix-style servers: a script can read and change any game table. Only install scripts you trust. Commands that leave the database (`xp_cmdshell`, `BACKUP`, `OPENROWSET` and similar) are refused unless you set `LuaSQLAllowSystemCommands = 1`. See [Database (SQL)](sql.md).
{% endhint %}

## Limits and switches

The memory and time limits and the switches are in `GameServer/Data/GameServerInfo - Lua.dat`, read only when the system is on. See [GameServerInfo - Lua](../muserver/gameserver/lua.md).

Every fixed limit of the system (handlers, timers, storage, JSON, SQL, text sizes) is listed on one page: [Limits](limits.md).

## Language version

Lua 5.4, with the usual helpers of older versions kept for compatibility: `unpack`, `loadstring` (text only), `table.getn`, `table.foreach`, `math.pow`, `math.mod`, `string.gfind`.

Script files can be saved as UTF-8 or ANSI. Text sent to players is converted to the client encoding automatically, so accents work either way.
