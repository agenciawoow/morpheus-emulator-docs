# Examples

Eight complete scripts you can copy and change. Where a function has a behavior of its own on this server (`MonsterCreate` returns `-1` on failure, `ItemGiveEx` checks the inventory space), the example shows the right way to use it.

The same files ship with the server, in `MuServer/Data/Script/Examples/`. That folder is **not loaded**: to use an example, copy the file to `MuServer/Data/Script/` and type `/reload lua` in game.

| Example | File | Shows |
|---|---|---|
| [Welcome notice](#welcome-notice) | `Welcome.lua` | `OnCharacterEntry`, `NoticeSend`, `GetObjectName`, `GetGameServerCurUser` |
| [Custom chat commands](#custom-chat-commands) | `CustomCommand.lua` | `OnCommandManagerDirect`, `CommandGetArgString`, `CommandGetArgNumber`, `RandomGetNumber`, `NoticeSendToAll` |
| [Reward on monster kill](#reward-on-monster-kill) | `KillReward.lua` | `OnMonsterDie`, `GetObjectClass`, `GetObjectType`, `InventoryCheckSpaceByItem`, `ItemGiveEx` |
| [Daily scheduled announcement](#daily-scheduled-announcement) | `DailyAnnouncement.lua` | `ScheduleDaily`, `NoticeSendToAll`, `LogColor` |
| [Per-character counter with Storage](#per-character-counter-with-storage) | `LoginCounter.lua` | `StorageGet`, `StorageSet`, `GetObjectMoney`, `SetObjectMoney` |
| [Ranking read with asynchronous SQL](#ranking-read-with-asynchronous-sql) | `AsyncRanking.lua` | `SQLAsyncQuery`, `OnSQLAsyncResult`, `GetObjectConnected` |
| [Blocking item drops in a map](#blocking-item-drops-in-a-map) | `BlockItemDrop.lua` | `OnUserItemDrop`, `GetObjectMap`, `InventoryGetItemIndex`, `GetItemName`, `GetMapName` |
| [A simple timed event](#a-simple-timed-event) | `TimedInvasion.lua` | `MonsterCreate`, `MonsterDelete`, `TimerCreate`, `TimerCancel`, `CommandCheckGameMasterLevel`, `OnMonsterDie`, `OnReloadMonster` |

{% hint style="info" %}
Item indexes are `group * 512 + number`, monster classes are the numbers of `Monster.txt` and map numbers are the ones of your server. The values in the examples are common defaults: check them against your own files.
{% endhint %}

## Welcome notice

Greets each player who enters the game and tells how many players are online.

File: `Examples/Welcome.lua`

```lua
-- Example 1: welcome notice.
-- To use it: copy this file to Data\Script and type /reload lua.
-- The Examples folder itself is NOT loaded by the server.
require "System\\ScriptCore"

function Welcome_OnEntry(aIndex)
    local name = GetObjectName(aIndex)

    -- Notice type 1 = system message. Only this player sees it.
    NoticeSend(aIndex, 1, "Welcome, " .. name .. "!")
    NoticeSend(aIndex, 1, "Players online: " .. GetGameServerCurUser())
end

BridgeFunctionAttach("OnCharacterEntry", "Welcome_OnEntry")
```

## Custom chat commands

Two commands made entirely by script: `/online` and `/dice [max]`. The dice has a cooldown per player so it cannot be used to flood the chat.

File: `Examples/CustomCommand.lua`

```lua
-- Example 2: two chat commands made by script.
--   /online        shows how many players are connected
--   /dice [max]    rolls a number from 1 to max (default 100) and tells everyone
-- To use it: copy this file to Data\Script and type /reload lua.
require "System\\ScriptCore"

local DICE_COOLDOWN = 10      -- seconds between two /dice of the same player
local lastDice = {}           -- [character name] = os.time() of the last roll

function Cmd_OnCommand(aIndex, text)
    -- "text" is everything the player typed, slash included: "/dice 50".
    -- Argument 0 is the command itself, argument 1 is the first parameter.
    local cmd = string.lower(CommandGetArgString(text, 0))

    if cmd == "/online" then
        NoticeSend(aIndex, 1, "Players online: " .. GetGameServerCurUser() .. " / " .. GetGameServerMaxUser())
        return 1              -- 1 = handled here, the server does not look for it in Command.txt
    end

    if cmd == "/dice" then
        local name = GetObjectName(aIndex)
        local now = os.time()

        if lastDice[name] ~= nil and (now - lastDice[name]) < DICE_COOLDOWN then
            NoticeSend(aIndex, 1, "Wait a few seconds before rolling again.")
            return 1
        end
        lastDice[name] = now

        -- A missing argument comes as 0.
        local max = CommandGetArgNumber(text, 1)
        if max < 2 or max > 1000 then
            max = 100
        end

        -- RandomGetNumber(max) returns 0 to max-1.
        local value = RandomGetNumber(max) + 1
        NoticeSendToAll(1, name .. " rolled " .. value .. " (1-" .. max .. ")")
        return 1
    end

    return 0                  -- not one of ours: the server continues normally
end

function Cmd_OnClose(aIndex)
    lastDice[GetObjectName(aIndex)] = nil
end

BridgeFunctionAttach("OnCommandManagerDirect", "Cmd_OnCommand")
BridgeFunctionAttach("OnCharacterClose", "Cmd_OnClose")
```

Returning `1` tells the server the command was handled. Returning `0` lets the server look for the command in `Command.txt` as usual.

## Reward on monster kill

Killing one monster class has a chance to give a Jewel of Bless. The script checks that the killer is a player in game and that the item fits before giving it.

File: `Examples/KillReward.lua`

```lua
-- Example 3: reward for killing a monster, with an inventory-space check.
-- Every kill of the monster class below has a chance to give one Jewel of Bless.
-- To use it: copy this file to Data\Script and type /reload lua.
require "System\\ScriptCore"

local MONSTER_CLASS = 7                 -- monster number in Monster.txt
local CHANCE        = 5                 -- percent
local ITEM          = 14 * 512 + 13     -- item index = group * 512 + number (14,13 = Jewel of Bless)

function KillReward_OnMonsterDie(aIndex, bIndex)
    -- aIndex = the monster, bIndex = who killed it (the owner, when a summon gave the last hit).
    if GetObjectClass(aIndex) ~= MONSTER_CLASS then
        return
    end

    -- Object type 1 = player. Connected 3 = in game.
    if GetObjectType(bIndex) ~= 1 or GetObjectConnected(bIndex) ~= 3 then
        return
    end

    if RandomGetNumber(100) >= CHANCE then
        return
    end

    if InventoryCheckSpaceByItem(bIndex, ITEM) == 0 then
        NoticeSend(bIndex, 1, "Your inventory is full: the reward was lost.")
        return
    end

    -- ItemGiveEx(aIndex, item, level, durability, skill, luck, option, excellent)
    -- Durability 0 = the default of the item. It returns 0 when nothing was created.
    if ItemGiveEx(bIndex, ITEM, 0, 0, 0, 0, 0, 0) == 1 then
        NoticeSend(bIndex, 1, "You received a " .. GetItemName(ITEM) .. "!")
    end
end

BridgeFunctionAttach("OnMonsterDie", "KillReward_OnMonsterDie")
```

`ItemGiveEx` already refuses to create an item that does not fit. The explicit check is there to tell the player why nothing arrived.

## Daily scheduled announcement

Two notices at fixed times of the day, in the local time of the server machine.

File: `Examples/DailyAnnouncement.lua`

```lua
-- Example 4: announcements at fixed times of the day.
-- The time is the local time of the server machine.
-- To use it: copy this file to Data\Script and type /reload lua.
require "System\\ScriptCore"

function Daily_EventReminder(timerId)
    -- Notice type 0 = big notice in the middle of the screen, for everyone on this GameServer.
    NoticeSendToAll(0, "The evening event starts in 30 minutes!")
end

function Daily_Maintenance(timerId)
    NoticeSendToAll(0, "Daily maintenance in 10 minutes. Please find a safe place.")
end

-- ScheduleDaily returns the timer id, or 0 when the time or the function name is not valid.
-- Timers are removed by /reload lua and created again when this file is loaded.
if ScheduleDaily("19:30", "Daily_EventReminder") == 0 then
    LogColor(1, "[DailyAnnouncement] could not schedule 19:30")
end

if ScheduleDaily("05:50", "Daily_Maintenance") == 0 then
    LogColor(1, "[DailyAnnouncement] could not schedule 05:50")
end
```

The schedule is created when the file loads, so it comes back by itself after every `/reload lua`. A reload during or after the scheduled minute does not repeat that day's notice.

## Per-character counter with Storage

Counts how many times each character entered the game, with no database table, and gives zen on every 10th login.

File: `Examples/LoginCounter.lua`

```lua
-- Example 5: a counter per character, kept with Storage (no SQL needed).
-- Counts how many times each character entered the game and gives 1,000,000 zen
-- on every 10th login.
-- To use it: copy this file to Data\Script and type /reload lua.
require "System\\ScriptCore"

local BONUS_EVERY = 10
local BONUS_ZEN   = 1000000
local MAX_ZEN     = 2000000000

function LoginCounter_OnEntry(aIndex)
    local scope = "char:" .. GetObjectName(aIndex)

    -- StorageGet returns text, or nil when the key does not exist yet.
    local logins = tonumber(StorageGet(scope, "logins")) or 0
    logins = logins + 1

    -- StorageSet returns 0 when it is refused (for example a character name with a symbol).
    if StorageSet(scope, "logins", logins) == 0 then
        return
    end

    NoticeSend(aIndex, 1, "This is your login number " .. logins .. ".")

    if logins % BONUS_EVERY == 0 then
        local zen = GetObjectMoney(aIndex) + BONUS_ZEN
        if zen > MAX_ZEN then
            zen = MAX_ZEN
        end
        -- SetObjectMoney changes the zen on the server and updates the client.
        SetObjectMoney(aIndex, zen)
        NoticeSend(aIndex, 1, "Login bonus: " .. BONUS_ZEN .. " zen!")
    end
end

BridgeFunctionAttach("OnCharacterEntry", "LoginCounter_OnEntry")
```

The counter is saved in `Data/Script/Storage/char_<name>.dat` and survives restarts.

## Ranking read with asynchronous SQL

`/toppoints` shows the 5 best rows of a table. The query runs in the background: the game does not wait for the database.

File: `Examples/AsyncRanking.lua`

```lua
-- Example 6: reading a ranking from the database without pausing the game.
--   /toppoints    shows the 5 best rows of the table MyEventRanking
--
-- The table and its columns are made up for this example:
--   CREATE TABLE MyEventRanking (Name varchar(10) NOT NULL, Points int NOT NULL)
--
-- Fill LuaSQLOdbc, LuaSQLUser and LuaSQLPass in "GameServerInfo - Lua.dat" first.
-- To use it: copy this file to Data\Script and type /reload lua.
require "System\\ScriptCore"

local LABEL = "AsyncRanking.Top"

function AsyncRanking_OnCommand(aIndex, text)
    if string.lower(CommandGetArgString(text, 0)) ~= "/toppoints" then
        return 0
    end

    -- The answer arrives later, in OnSQLAsyncResult. "param" travels with the query:
    -- here it carries who asked, so the answer goes to the right player.
    local param = aIndex .. ";" .. GetObjectName(aIndex)
    local query = "SELECT TOP 5 Name, Points FROM MyEventRanking ORDER BY Points DESC"

    if SQLAsyncQuery(LABEL, query, param) == 0 then
        NoticeSend(aIndex, 1, "The ranking is not available right now.")
    end
    return 1
end

function AsyncRanking_OnResult(result, label, param, ok)
    -- Every async query of every script arrives here: check the label first.
    if label ~= LABEL then
        return
    end

    local index, name = string.match(param, "^(%d+);(.*)$")
    local aIndex = tonumber(index)
    if aIndex == nil then
        return
    end

    -- The player may have left while the database was answering.
    if GetObjectConnected(aIndex) ~= 3 or GetObjectName(aIndex) ~= name then
        return
    end

    -- On failure ok is 0 and result is the number 0.
    if ok ~= 1 or type(result) ~= "table" then
        NoticeSend(aIndex, 1, "The ranking is not available right now.")
        return
    end

    if #result == 0 then
        NoticeSend(aIndex, 1, "The ranking is empty.")
        return
    end

    -- For a SELECT, result is a list of rows. Each row is a table indexed by column name.
    NoticeSend(aIndex, 1, "== Top points ==")
    for position, row in ipairs(result) do
        NoticeSend(aIndex, 1, position .. ". " .. row.Name .. " - " .. row.Points)
    end
end

BridgeFunctionAttach("OnCommandManagerDirect", "AsyncRanking_OnCommand")
BridgeFunctionAttach("OnSQLAsyncResult", "AsyncRanking_OnResult")
```

The table `MyEventRanking` is made up for the example. Create it, or change the query to one of your own tables. Fill the `LuaSQL*` keys first, see [Database (SQL)](sql.md#connecting).

## Blocking item drops in a map

Nobody can throw items on the ground in one map, and a list of jewels cannot be thrown on the ground anywhere.

File: `Examples/BlockItemDrop.lua`

```lua
-- Example 7: blocking item drops in one map.
-- Nobody can throw items on the ground in Lorencia, and the jewels in the list
-- cannot be thrown on the ground in any map.
-- To use it: copy this file to Data\Script and type /reload lua.
require "System\\ScriptCore"

local BLOCKED_MAP = 0                   -- map number (0 = Lorencia)

-- Item index = group * 512 + number.
local BLOCKED_ITEMS = {
    [14 * 512 + 13] = true,             -- Jewel of Bless
    [14 * 512 + 14] = true,             -- Jewel of Soul
    [12 * 512 + 15] = true,             -- Jewel of Chaos
}

function BlockDrop_OnItemDrop(aIndex, slot, x, y)
    -- Return 0 = the item stays in the inventory. Return nothing = normal game rule.
    if GetObjectMap(aIndex) == BLOCKED_MAP then
        NoticeSend(aIndex, 1, "You cannot drop items in " .. GetMapName(BLOCKED_MAP) .. ".")
        return 0
    end

    -- InventoryGetItemIndex returns -1 when the slot is empty.
    local item = InventoryGetItemIndex(aIndex, slot)
    if BLOCKED_ITEMS[item] then
        NoticeSend(aIndex, 1, GetItemName(item) .. " cannot be dropped.")
        return 0
    end
end

BridgeFunctionAttach("OnUserItemDrop", "BlockDrop_OnItemDrop")
```

In this event `0` blocks. Returning nothing keeps the normal rule of the game.

## A simple timed event

A GM types `/startinvasion`. Monsters appear around a point, players have 5 minutes to kill them, and whatever is left is removed when the time ends.

File: `Examples/TimedInvasion.lua`

```lua
-- Example 8: a simple timed event.
-- A GM types /startinvasion: monsters appear around a point, players have a few
-- minutes to kill them, and whatever is left is removed when the time ends.
-- To use it: copy this file to Data\Script and type /reload lua.
require "System\\ScriptCore"

local GM_LEVEL      = 1       -- minimum level in GameMaster.txt to start the event
local MONSTER_CLASS = 43      -- monster number in Monster.txt
local MONSTER_COUNT = 10
local MAP           = 0       -- map number (0 = Lorencia)
local CENTER_X      = 150     -- choose a walkable place of your map
local CENTER_Y      = 130
local SPREAD        = 6       -- monsters appear up to this many tiles from the center
local DURATION_MIN  = 5

local running  = false
local created  = {}           -- [object index] = true: every monster of this round, dead or alive
local living   = {}           -- [object index] = true: only the ones still alive
local alive    = 0
local endTimer = 0

-- A monster created by script does not respawn, but its slot stays taken until
-- MonsterDelete is called. So every index of the round is deleted, dead or alive.
local function DeleteAll()
    for index in pairs(created) do
        MonsterDelete(index)
    end
    created = {}
    living = {}
    alive = 0
end

local function StopTimer()
    if endTimer ~= 0 then
        TimerCancel(endTimer)
        endTimer = 0
    end
end

function Invasion_OnCommand(aIndex, text)
    if string.lower(CommandGetArgString(text, 0)) ~= "/startinvasion" then
        return 0
    end

    if CommandCheckGameMasterLevel(aIndex, GM_LEVEL) == 0 then
        return 0              -- not a GM: behave as if the command did not exist
    end

    if running then
        NoticeSend(aIndex, 1, "The invasion is already running.")
        return 1
    end

    DeleteAll()               -- bodies of a previous round, if any

    for i = 1, MONSTER_COUNT do
        local x = CENTER_X - SPREAD + RandomGetNumber(SPREAD * 2 + 1)
        local y = CENTER_Y - SPREAD + RandomGetNumber(SPREAD * 2 + 1)

        -- MonsterCreate(class, map, x, y, direction, walk range). Direction -1 = random.
        -- It returns -1 when the monster was not created (wall, map not loaded, no free slot).
        local index = MonsterCreate(MONSTER_CLASS, MAP, x, y, -1, 5)
        if index ~= -1 then
            created[index] = true
            living[index] = true
            alive = alive + 1
        end
    end

    if alive == 0 then
        NoticeSend(aIndex, 1, "No monster could be created. Check the map and the coordinates.")
        return 1
    end

    running = true

    -- TimerCreate(milliseconds, function name, repeat). 0 = run once.
    endTimer = TimerCreate(DURATION_MIN * 60 * 1000, "Invasion_OnTimeUp", 0)

    NoticeSendToAll(0, alive .. " " .. GetMonsterName(MONSTER_CLASS) .. " invaded " .. GetMapName(MAP) .. "! You have " .. DURATION_MIN .. " minutes.")
    return 1
end

function Invasion_OnMonsterDie(aIndex, bIndex)
    if not running or not living[aIndex] then
        return
    end

    living[aIndex] = nil
    alive = alive - 1

    if GetObjectType(bIndex) == 1 then
        NoticeSendToAll(1, GetObjectName(bIndex) .. " killed an invader. " .. alive .. " left.")
    end

    if alive <= 0 then
        running = false
        StopTimer()
        NoticeSendToAll(0, "All invaders were defeated. Well done!")

        -- The server is still handling the death of this monster (drop, experience).
        -- Remove the bodies a few seconds later instead of right now.
        TimerCreate(5000, "Invasion_Cleanup", 0)
    end
end

function Invasion_OnTimeUp(timerId)
    endTimer = 0              -- a run-once timer is already gone when its function runs
    if running then
        running = false
        DeleteAll()
        NoticeSendToAll(0, "The invasion is over. Some invaders escaped!")
    end
end

function Invasion_Cleanup(timerId)
    if not running then
        DeleteAll()
    end
end

function Invasion_OnReloadMonster()
    -- /reload monster already removed every monster created by script, and the server
    -- may give the same indexes to other monsters. Forget them WITHOUT deleting.
    running = false
    created = {}
    living = {}
    alive = 0
    StopTimer()
end

BridgeFunctionAttach("OnCommandManagerDirect", "Invasion_OnCommand")
BridgeFunctionAttach("OnMonsterDie", "Invasion_OnMonsterDie")
BridgeFunctionAttach("OnReloadMonster", "Invasion_OnReloadMonster")
```

Change `MAP`, `CENTER_X` and `CENTER_Y` to a walkable place of your server, and `MONSTER_CLASS` to a monster of your `Monster.txt`. The script keeps the index of every monster it created and deletes them itself, because a monster created by script does not respawn and keeps its slot until it is deleted.

## Next steps

* [Events](events.md): every moment a script can react to.
* [Functions](functions.md): everything a script can call.
* [Morpheus extras](morpheus-extras.md): timers, Storage, JSON, Battle Pass, VIP, cosmetics and Limit Breaker.
* [Database (SQL)](sql.md): reading and writing your own tables.
