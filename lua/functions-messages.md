# Messages, commands and configuration

Talking to players, reading what they typed, and reading or saving settings. Read [Conventions](functions.md#conventions) first.

Text sent to players is converted to the client encoding automatically. Every text has a maximum size; longer text is cut.

## Messages and notices

### Notices

| Function | Returns | Description |
|---|---|---|
| `NoticeSend(aIndex, type, text)` | 1 / 0 | Notice to one player. `type`: see [Notice types](#notice-types). Up to 249 characters. |
| `NoticeSendToAll(type, text)` | 1 / 0 | The same types, for every player on **this GameServer**. Up to 249 characters. |
| `NoticeGlobalSend(type, text)` | 1 / 0 | The same types, for every player on **every GameServer of the group**. Up to 127 characters. |
| `NoticeType(aIndex, type, R, G, B, opacity, speed, text)` | 1 / 0 | **Partial.** Notice with a color, an opacity and a speed. They only apply to the sliding types (10 to 15). See [NoticeType](#noticetype). |
| `NoticeLangGlobalSend(type, engText, porText, spnText)` | 1 / 0 | **Partial.** Each player gets the text of their language (English, Portuguese or Spanish; the other languages get the English text). Reaches the players of **this GameServer** only. Up to 127 characters each. |
| `NoticeSendToAllLang(type, texts, ...)` | 1 / 0 | Notice to everyone, in each player's language, with up to 5 values filled in. See below. |

```lua
NoticeSend(aIndex, 1, "Only you see this line.")
NoticeSendToAll(0, "The event starts in 5 minutes!")
```

### Notice types

The `type` of every notice function. The values were checked against the game client.

| `type` | Shown as |
|---|---|
| 0 | Golden text in the middle of the screen. |
| 1 | A system line in the chat. |
| 10 to 15 | A sliding banner: white, one pass, default speed. It only shows while the player is in game and has the sliding help option enabled in the client. |
| 2 | The guild notice format: middle of the screen, and it is also written in the guild panel of the player. **Avoid it.** |
| anything else | A system line in the chat. |

### NoticeType

`NoticeType(aIndex, type, R, G, B, opacity, speed, text)` accepts `type` 0 to 15. Each of the five numbers is kept between 0 and 255.

* `R`, `G`, `B`, `opacity` and `speed` only apply to the sliding types, 10 to 15. Types 10 to 12 use the help banner and 13 to 15 the notice banner, in the same place of the screen.
* `opacity`: `0` = invisible, `255` = solid.
* `speed`: the client divides the value by 10. `25` is the default speed, and `0` also means the default.
* With types 0, 1 and 2 the client uses a fixed color and ignores the five numbers.

```lua
-- a yellow banner sliding at the default speed
NoticeType(aIndex, 10, 255, 220, 0, 255, 0, "Double drop until 22:00!")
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
| `MessageSend(aIndex, type, color, text)` | 1 / 0 | **Partial.** Message to one player, up to 159 characters. See [MessageSend and MessageSendToAll](#messagesend-and-messagesendtoall). |
| `MessageSendToAll(type, color, text)` | 1 / 0 | **Partial.** The same, for every player on this GameServer. Its `color` values are different, see below. |
| `MessageGet(index, language)` | text | Text number `index` of the server language files (`Data/Lang`). `language`: `0` Eng, `1` Por, `2` Spn, up to `6`. Left out or out of range = the default language of the server. |
| `ChatTargetSend(npcIndex, aIndex, text)` | 1 / 0 | Speech bubble over the head of the NPC, monster or player `npcIndex`, seen **only by the player `aIndex`**. Up to 159 characters. See [ChatTargetSend](#chattargetsend). |
| `PostSend(type, messageIndex, name, text)` | 1 / 0 | **Partial.** Sends a line in the style of the post command. See [PostSend](#postsend). |
| `SendFriendMemo(fromName, toName, subject, text)` | 1 / 0 | **Partial.** Sends an in-game mail. See [SendFriendMemo](#sendfriendmemo). |
| `SendTimeLimit(aIndex, seconds, text)` | 1 / 0 | **Partial.** Shows a `MM:SS` time at the bottom of the screen. The client does not count down by itself. See [SendTimeLimit](#sendtimelimit). |

### MessageSend and MessageSendToAll

The client picks the chat color from the chat channel, not from a color code, and it has no generic message box. So each `color` is mapped to the closest existing channel. Lines sent this way show no sender name.

| `type` | `color` in `MessageSend` | Shown as |
|---|---|---|
| 0 | any | Golden text in the middle of the screen |
| 1 | 0, 1 | Normal chat line |
| 1 | 2 | Whisper. A player who blocked whispers does not see it. |
| 1 | 5 | Party chat |
| 1 | 6 | Guild chat |
| 1 | 9 | Gens chat |
| 1 | 3, 4, 7 | System line in the chat |
| 1 | 8 | Golden text in the middle of the screen |
| 1 | anything else | System line in the chat |

`MessageSendToAll` uses its own numbers:

| `color` in `MessageSendToAll` | Shown as |
|---|---|
| 0 | Normal chat line |
| 1 | Whisper |
| 2 | System line in the chat |
| 3 | Party chat |
| 4 | Guild chat |
| 5 | Alliance chat |
| 6 | Golden text in the middle of the screen |
| anything else | System line in the chat |

A text that starts with `~`, `@`, `$` or `#` gets one space in front of it. Without it the client would read the first character as a channel prefix and show the line in another channel.

### ChatTargetSend

`ChatTargetSend(npcIndex, aIndex, text)` shows a speech bubble over the head of `npcIndex`, which can be an NPC, a monster or a player.

* Only the player `aIndex` sees the bubble, and only if `npcIndex` is on that player's screen.
* The line does not go to the chat history.
* Above about 20 characters the client breaks the text in two lines.

### PostSend

`PostSend(type, messageIndex, name, text)` reaches the players of this GameServer only. `name` has up to 10 characters and `text` up to 99.

| `type` | Style |
|---|---|
| 1 | Whisper color (orange), with the name. On the mobile client it shows as a global message. On PC, a player who blocked whispers does not see it. |
| 2 | Party chat color |
| 3 | Guild chat color |
| 4 | Gens chat color |
| anything else | The same as 1 |

`messageIndex` is a text of the language file used as a template (the `/post` command uses text 69, `[Post]: %s`). It is only used when it has exactly one `%s`; otherwise `text` is sent as it is.

### SendFriendMemo

`SendFriendMemo(fromName, toName, subject, text)` sends a letter through the in-game mail. No zen is charged.

| Item | Rule |
|---|---|
| `fromName`, `toName` | 1 to 10 characters. Not allowed: space, quotes, `;`, `%`, `?`, braces, backslash and backtick. |
| `subject` | 1 to 31 characters. |
| `text` | 1 to 995 characters. |

* Outside these rules nothing is sent, an error is logged and the function returns `0`.
* The sender does not need to exist. The letter shows a character with no equipment.
* The recipient must exist, be level 6 or higher and have fewer than 50 letters. If not, **the letter is dropped and the script is not told**: the function returns `1` as soon as the request was sent.

### SendTimeLimit

`SendTimeLimit(aIndex, seconds, text)` shows a time as `MM:SS`, in red, at the bottom of the player's screen.

* `seconds` goes from 0 to 65535, but the client only shows values up to 10:59 (659 seconds). `0` clears the time.
* **The client does not count down by itself.** The time stays at the last value sent, so the script sends the new value every second.
* The time has no text of its own. When `text` is not empty it is sent as a system line in the chat on every call, so pass `""` while counting.

```lua
-- a 60 second countdown for everyone on this GameServer
local left = 60

function Round_Tick(timerId)
    left = left - 1
    for index = GetMinUserIndex(), GetMaxUserIndex() do
        if GetObjectConnected(index) == 3 then
            SendTimeLimit(index, left, "")      -- 0 clears it
        end
    end
    if left <= 0 then
        TimerCancel(timerId)
    end
end

TimerCreate(1000, "Round_Tick", 1)
```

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
| `ConfigSaveString(group, key, value, file)` | 1 / 0 | Saves a value. Only inside `Data/Script`, and only in `.ini`, `.txt`, `.dat` or `.log` files. Returns `0`, with a warning in the log, when the file is already over 1 MB, or when the scripts already created 200 new files since the last load or reload. |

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

* `..` in the middle of a path, absolute paths, drive letters, `:` and `~` anywhere in the path, wildcards and device names.
* A name that ends with a dot or a space, and any character other than letters, digits, space and `_ - . ( )`.
* A junction or a symbolic link anywhere in the path. The path is checked on the disk too, and when the file exists the two lists below are applied again to its real long name.
* Any file or folder with `morpheus`, `licen`, `serial` or `key` in its name.
* Files ending in `.exe .dll .bat .cmd .ps1 .vbs .js .lua .pak .emu .bak .sql .mdf .ldf .com .scr .msi .lnk .sys .pif .hta .wsf .jar .py`.
* Writing to `GameServerInfo - Lua.dat`, and reading its `LuaSQL*` keys.

Also:

* A key with `passw`, `pwd`, `senha`, `serial`, `licen`, `secret`, `token`, `customer`, `hardwareid`, `key`, `seed`, `encdec`, `identity`, `cert` or `LuaSQL` in its name, or ending in `pass`, returns an empty value, in any file.
* Group and key names cannot start or end with a space.
* Group and key names have 1 to 64 characters. A value has up to 1024; line breaks in it become spaces.
