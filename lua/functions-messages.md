# Messages, commands and configuration

Talking to players, reading what they typed, and reading or saving settings. Read [Conventions](functions.md#conventions) first.

Text sent to players is converted to the client encoding automatically. Every text has a maximum size; longer text is cut.

## Messages and notices

### Notices

| Function | Returns | Description |
|---|---|---|
| `NoticeSend(aIndex, type, text)` | 1 / 0 | Notice to one player. `type`: `0` = big notice in the middle of the screen, `1` = system message. Up to 249 characters. |
| `NoticeSendToAll(type, text)` | 1 / 0 | Notice to every player on **this GameServer**. Up to 249 characters. |
| `NoticeGlobalSend(type, text)` | 1 / 0 | Notice to every player on **every GameServer of the group**. Up to 127 characters. |
| `NoticeType(aIndex, type, R, G, B, opacity, speed, text)` | 1 / 0 | Notice with a color. `type` 0 to 15; `R`, `G`, `B`, `opacity` and `speed` 0 to 255. `speed` is used by the sliding types. |
| `NoticeLangGlobalSend(type, engText, porText, spnText)` | 1 / 0 | **Partial.** Each player gets the text of their language (English, Portuguese or Spanish; the other languages get the English text). Reaches the players of **this GameServer** only. Up to 127 characters each. |
| `NoticeSendToAllLang(type, texts, ...)` | 1 / 0 | Notice to everyone, in each player's language, with up to 5 values filled in. See below. |

```lua
NoticeSend(aIndex, 1, "Only you see this line.")
NoticeSendToAll(0, "The event starts in 5 minutes!")
```

`NoticeSendToAllLang` takes either a table with three texts, `{english, portuguese, spanish}`, or one text. The extra arguments replace the `%d` and `%s` marks, with the rules of `string.format`:

```lua
local text = {
    "%s won the event with %d points!",
    "%s venceu o evento com %d pontos!",
    "%s gano el evento con %d puntos!",
}
NoticeSendToAllLang(0, text, "Hero", 120)
```

### Chat and other messages

| Function | Returns | Description |
|---|---|---|
| `MessageSend(aIndex, type, color, text)` | 1 / 0 | **Partial.** Message to one player, up to 159 characters. See the table below. |
| `MessageSendToAll(type, color, text)` | 1 / 0 | **Partial.** The same, for every player on this GameServer. Its `color` values are different, see below. |
| `MessageGet(index, language)` | text | Text number `index` of the server language files (`Data/Lang`). `language`: `0` Eng, `1` Por, `2` Spn, up to `6`. Left out or out of range = the default language of the server. |
| `ChatTargetSend(npcIndex, aIndex, text)` | 1 / 0 | Makes an NPC or monster "say" a line that only that player sees. Up to 159 characters. |
| `PostSend(type, messageIndex, name, text)` | 1 / 0 | **Partial.** Sends a line in the style of the post command. See below. |
| `SendFriendMemo(fromName, toName, subject, text)` | 1 / 0 | Sends an in-game mail. Names of 1 to 10 characters, with no quotes, `;` or `%`. Subject 1 to 31 characters, text 1 to 999. Outside that nothing is sent and an error is logged. No zen is charged. |
| `SendTimeLimit(aIndex, time, text)` | 1 / 0 | **Partial.** Starts the countdown of the client (0 to 65535). The countdown has no text of its own: `text` is sent as a system message. |

`MessageSend` and `MessageSendToAll`: the client has no free chat colors, so each color is mapped to the closest existing style.

| `type` | `color` in `MessageSend` | Shown as |
|---|---|---|
| 0 | any | Notice in the middle of the screen |
| 1 | 1 | Normal chat line |
| 1 | 2 | Whisper |
| 1 | 5 | Party chat |
| 1 | 6 | Guild chat |
| 1 | 9 | Gens chat |
| 1 | 3, 4, 7 | Blue system message |
| 1 | 8 | Notice in the middle of the screen |

| `color` in `MessageSendToAll` | Shown as |
|---|---|
| 0 | Normal chat line |
| 1 | Whisper |
| 2 | Blue system message |
| 3 | Party chat |
| 4 | Guild chat |
| 5 | Alliance chat |
| 6 | Notice in the middle of the screen |

`PostSend`: `type` 1 to 4 selects one of the four post styles of the server (any other value = 1). `messageIndex` is a text of the language file used as a template, and it is only used when it has exactly one `%s`; otherwise `text` is sent as it is. `name` up to 10 characters, `text` up to 99. It reaches the players of this GameServer only.

## Commands

Helpers for `OnCommandManagerDirect` and `OnCommandManager`.

| Function | Returns | Description |
|---|---|---|
| `CommandGetArgString(text, position)` | text | The word at that position, counting from 0. Words are separated by one space. Up to 255 characters. `""` when there is no such word. |
| `CommandGetArgNumber(text, position)` | number | The same word as a whole number. `0` when it is missing or not a number. |
| `CommandCheckGameMasterLevel(aIndex, level)` | 1 / 0 | `1` when the character is listed in `GameMaster.txt` with that level or higher. |
| `CommandSend(aIndex, command)` | 1 / 0 | Runs a command as if the player had typed it, with the player's own permissions. Up to 179 characters. `/reload` commands are refused (returns 0). |

With the text `/give Hero 7181 2`:

```lua
CommandGetArgString(text, 0)    --> "/give"
CommandGetArgString(text, 1)    --> "Hero"
CommandGetArgNumber(text, 2)    --> 7181
CommandGetArgNumber(text, 3)    --> 2
CommandGetArgNumber(text, 4)    --> 0   (missing)
```

In `OnCommandManagerDirect` the text includes the command itself, so position 0 is the command. In `OnCommandManager` the `arg` text starts after the command, so position 0 is the first parameter.

```lua
function GmHeal_OnCommand(aIndex, text)
    if CommandGetArgString(text, 0) ~= "/heal" then
        return 0
    end
    if CommandCheckGameMasterLevel(aIndex, 1) == 0 then
        return 0
    end

    local target = GetObjectIndexByName(CommandGetArgString(text, 1))
    if target == -1 then
        NoticeSend(aIndex, 1, "Player not found.")
    else
        SetObjectLife(target, GetObjectMaxLife(target))
    end
    return 1
end

BridgeFunctionAttach("OnCommandManagerDirect", "GmHeal_OnCommand")
```

{% hint style="info" %}
A command run by `CommandSend` can itself call a script, which could call `CommandSend` again. The chain is cut at the second level, so it cannot loop.
{% endhint %}

## Configuration files

Read and save values in INI-style files: `[Group]` sections with `Key = Value` lines.

| Function | Returns | Description |
|---|---|---|
| `ConfigReadNumber(group, key, file)` | number | The value of that key, as a number. |
| `ConfigReadString(group, key, file)` | text | The value of that key, up to 1024 characters. |
| `ConfigSaveString(group, key, value, file)` | 1 / 0 | Saves a value. Only inside `Data/Script`, and only in `.ini`, `.txt`, `.dat` or `.log` files. |

```lua
-- Data/Script/MyEvent.ini
--   [Event]
--   Map = 6
--   Prize = 5000000

local map   = ConfigReadNumber("Event", "Map", "MyEvent.ini")
local prize = ConfigReadNumber("Event", "Prize", "MyEvent.ini")

ConfigSaveString("Event", "LastWinner", "Hero", "MyEvent.ini")
```

### Which file is opened

| You write | File opened |
|---|---|
| `MyEvent.ini` | `Data/Script/MyEvent.ini` |
| `Data\Script\MyEvent.ini` | the same |
| `Data\X.dat` or `.\Data\X.dat` | the `Data` folder of this GameServer (read only) |
| `..\Data\X.txt` | the shared `MuServer/Data` folder (read only) |

### What is refused

These rules are part of the [script sandbox](README.md#security). A refused call is logged as `BLOQUEADO` with the script and line, and raises a script error.

* `..` in the middle of a path, absolute paths, drive letters, wildcards and device names.
* Any file or folder with `morpheus`, `licen`, `serial` or `key` in its name.
* Files ending in `.exe .dll .bat .cmd .ps1 .vbs .js .lua .pak .emu .bak .sql .mdf .ldf .com .scr .msi .lnk .sys .pif .hta .wsf .jar .py`.
* Writing to `GameServerInfo - Lua.dat`, and reading its `LuaSQL*` keys.

Also:

* A key with `passw`, `pwd`, `senha`, `serial`, `licen`, `secret`, `token`, `customer`, `hardwareid` or `LuaSQL` in its name, or ending in `pass`, returns an empty value, in any file.
* Group and key names cannot start or end with a space.
* Group and key names have 1 to 64 characters. A value has up to 1024; line breaks in it become spaces.
