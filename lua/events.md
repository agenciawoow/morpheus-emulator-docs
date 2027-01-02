# Events

An event is a moment of the game at which the server calls your script: a player entered, a monster died, someone typed a command. You choose the events you care about and connect one of your functions to each of them.

```lua
require "System\\ScriptCore"

function MyScript_OnEntry(aIndex)
    NoticeSend(aIndex, 1, "Welcome, " .. GetObjectName(aIndex) .. "!")
end

BridgeFunctionAttach("OnCharacterEntry", "MyScript_OnEntry")
```

There are 48 events: 32 standard ones, with the same names and arguments used by Matrix-style scripts, and 16 added by Morpheus.

## BridgeFunctionAttach

```lua
BridgeFunctionAttach(eventName, handler)
```

| Argument | Meaning |
|---|---|
| `eventName` | Name of the event, exactly as written on this page (`"OnMonsterDie"`). |
| `handler` | The **name** of a global function (`"MyScript_OnDie"`) or the **function itself**. |

```lua
-- by name: the function is looked up every time the event fires
BridgeFunctionAttach("OnMonsterDie", "MyScript_OnDie")

-- by value: works with local and anonymous functions
BridgeFunctionAttach("OnMinuteTick", function()
    LogPrint("one more minute")
end)
```

Rules:

* **A function is only called if it was attached.** Naming a function `OnMonsterDie` is not enough.
* **Several handlers per event.** Up to 64 handlers can attach to the same event, and one script can attach more than once. A function name must be a plain global name (letters, digits and `_`, up to 64 characters). All of them run, in the order they were attached (scripts load in alphabetical order).
* **Unknown event name:** the line is ignored and a warning with the file and line goes to the log. The rest of the script loads.
* **Handler attached by name that does not exist:** an error is logged every time the event fires, and it counts towards `LuaMaxErrorsPerScript`.
* An error inside one handler does not stop the other handlers, and never stops the game.

### Return values

Some events only tell you something happened. Others ask a question, and the number you return is the answer.

* **Returning nothing keeps the normal game behavior.** So does returning the default value of the event.
* Only numbers count. `true` counts as `1` and `false` as `0`. Text and tables are ignored.
* With several handlers, all of them run and **the first one that returns a number different from the default wins**. The others cannot undo it.

{% hint style="warning" %}
The meaning of `1` and `0` is not the same in every event. In `OnUserItemDrop`, `0` blocks. In `OnUserMove`, `1` blocks. Check the table below before writing `return`.
{% endhint %}

### Turning one event off

Each event has a key in `GameServerInfo - Lua.dat`. With `DisableOn<Event> = 1` no script is called for that event; the game rule itself does not change.

```ini
DisableOnUserWalk = 1
```

See [GameServerInfo - Lua](../muserver/gameserver/lua.md).

### Good to know

* `aIndex` and `bIndex` are object indexes. Use them with the [functions](functions.md) (`GetObjectName(aIndex)`...).
* Text that comes from the game (chat, commands, names) arrives exactly as the server holds it, with no conversion.
* A script may change the world inside an event. After `OnCheckItemUse`, `OnUserItemUse`, `OnUserItemDrop` and `OnCheckItemSell` the server checks the item again: if the script removed it, the action is cancelled.
* `OnBattlePassLevelUp`, `OnLimitBreak`, `OnCosmeticPurchase` and `OnShopPurchase` are never called on the spot. They go to a queue and are delivered up to 0.1 second later. See [Delivery of these four events](#delivery-of-these-four-events).
* `OnUserWalk`, `OnUserDamage`, `OnUserExperience` and `OnMonsterSpawn` fire very often. Keep those handlers short and never run a synchronous SQL query inside them.

## Quick reference

| Event | Return value | Default |
|---|---|---|
| [`OnReadScript()`](#onreadscript) | not used | |
| [`OnShutScript()`](#onshutscript) | not used | |
| [`OnTimerThread()`](#ontimerthread) | not used | |
| [`OnCharacterEntry(aIndex)`](#oncharacterentry) | not used | |
| [`OnCharacterClose(aIndex)`](#oncharacterclose) | not used | |
| [`OnUserLevelUp(aIndex, Level)`](#onuserlevelup) | `-1` normal points, `0` no points, `N` = N points | `-1` |
| [`OnUserExperience(...)`](#onuserexperience) | new experience, `-1` keeps it | `-1` |
| [`OnUserDie(aIndex, bIndex)`](#onuserdie) | not used | |
| [`OnCheckUserKiller(aIndex, bIndex)`](#oncheckuserkiller) | `1` gets PK status, `0` does not | `1` |
| [`OnUserRespawn(aIndex, KillerType)`](#onuserrespawn) | not used | |
| [`OnMonsterDie(aIndex, bIndex)`](#onmonsterdie) | not used | |
| [`OnMonsterDieGiveItem(...)`](#onmonsterdiegiveitem) | `1` cancels the drop, `0` drops | `0` |
| [`OnUserItemPick(aIndex, Index)`](#onuseritempick) | `1` can pick, `0` cannot | `1` |
| [`OnUserItemDrop(aIndex, Slot, x, y)`](#onuseritemdrop) | `1` can drop, `0` cannot | `1` |
| [`OnUserItemMove(...)`](#onuseritemmove) | `1` can move, `0` cannot | `1` |
| [`OnCheckItemUse(aIndex, ItemIndex, TargetIndex)`](#oncheckitemuse) | `1` blocks, `0` allows | `0` |
| [`OnPotionInfinite(aIndex, Potion)`](#onpotioninfinite) | `1` potion is kept, `0` consumed | `0` |
| [`OnCheckItemSell(aIndex, slot, item)`](#oncheckitemsell) | `0` blocks, `1` allows | `1` |
| [`OnNpcTalk(aIndex, bIndex)`](#onnpctalk) | `1` handled by the script, `0` continue | `0` |
| [`OnCommandManagerDirect(aIndex, str)`](#oncommandmanagerdirect) | `1` handled by the script, `0` continue | `0` |
| [`OnCommandManager(aIndex, code, arg)`](#oncommandmanager) | `1` the script ran the command, `0` not handled | `0` |
| [`OnCommandDone(aIndex, code)`](#oncommanddone) | not used | |
| [`OnUserMove(aIndex, Map)`](#onusermove) | `1` blocks, `0` allows | `0` |
| [`OnUserWalk(aIndex, UserX, UserY)`](#onuserwalk) | `1` blocks, `0` allows | `0` |
| [`OnCheckUserTarget(aIndex, bIndex)`](#oncheckusertarget) | `1` can attack, `0` cannot | `1` |
| [`OnUserDamage(...)`](#onuserdamage) | new damage, `-1` = miss | keeps the damage |
| [`OnChaosMixResult(aIndex, Type, Item, Level)`](#onchaosmixresult) | not used | |
| [`OnResetCommand(aIndex)`](#onresetcommand) | not used | |
| [`OnMasterResetCommand(aIndex)`](#onmasterresetcommand) | not used | |
| [`OnReloadMonster()`](#onreloadmonster) | not used | |
| [`OnSQLAsyncResult(resultTable, label, param, result)`](#onsqlasyncresult) | not used | |
| [`OnPacketRecv(aIndex, Str)`](#onpacketrecv) | **not available yet** | |
| [`OnMinuteTick()`](#onminutetick) | not used | |
| [`OnUserChat(aIndex, text)`](#onuserchat) | `1` blocks the message, `0` allows | `0` |
| [`OnUserItemUse(aIndex, Slot)`](#onuseritemuse) | not used | |
| [`OnTradeComplete(aIndex, bIndex)`](#ontradecomplete) | not used | |
| [`OnPartyCreate(aIndex, PartyNumber)`](#onpartycreate) | not used | |
| [`OnPartyJoin(aIndex, PartyNumber)`](#onpartyjoin) | not used | |
| [`OnPartyLeave(aIndex, PartyNumber)`](#onpartyleave) | not used | |
| [`OnGuildCreate(aIndex, GuildName)`](#onguildcreate) | not used | |
| [`OnGuildJoin(aIndex, GuildName)`](#onguildjoin) | not used | |
| [`OnGuildLeave(aIndex, GuildName, MemberName)`](#onguildleave) | not used | |
| [`OnGuildDestroy(aIndex, GuildName)`](#onguilddestroy) | not used | |
| [`OnMonsterSpawn(aIndex, Class, Map)`](#onmonsterspawn) | not used | |
| [`OnBattlePassLevelUp(aIndex, Level)`](#onbattlepasslevelup) | not used | |
| [`OnLimitBreak(aIndex, Duration, Power)`](#onlimitbreak) | not used | |
| [`OnCosmeticPurchase(aIndex, Kind, Id)`](#oncosmeticpurchase) | not used | |
| [`OnShopPurchase(aIndex, ItemIndex, DurationType, Coin, Price)`](#onshoppurchase) | not used | |

---

## Standard events

**Scripts and timers**

### OnReadScript

`OnReadScript()`

Called once after all scripts were loaded: when the GameServer starts and after every `/reload lua`. Use it to prepare tables, connect to the database or create timers.

### OnShutScript

`OnShutScript()`

Called once before the scripts are closed: on `/reload lua` and when the GameServer shuts down. The database is still available here, so this is the place to save what must not be lost.

### OnTimerThread

`OnTimerThread()`

Called every second.

```lua
local seconds = 0

function Uptime_Tick()
    seconds = seconds + 1
    if seconds % 3600 == 0 then
        NoticeSendToAll(1, "The server has been online for " .. (seconds // 3600) .. " hour(s).")
    end
end

BridgeFunctionAttach("OnTimerThread", "Uptime_Tick")
```

For "every N seconds" or "once a day at 20:00", [timers](morpheus-extras.md#timers) are simpler.

**Entering and leaving**

### OnCharacterEntry

`OnCharacterEntry(aIndex)`

A player entered the game with a character. The character is fully loaded and its data was already sent to the client.

* `aIndex`: player index.

### OnCharacterClose

`OnCharacterClose(aIndex)`

A player is leaving the game: logout, disconnection, character change or server change. Name, inventory and map can still be read.

* `aIndex`: player index.
* **Notes:** use this event to read and save, not to act on the player. When the server is busy the event can arrive up to 0.1 second late. In that case the reading functions answer from a snapshot of the character, actions on the player do nothing, and inventory and skill readings may come back empty.

**Level and experience**

### OnUserLevelUp

`OnUserLevelUp(aIndex, Level)`

A player gained a level. Called once for each level gained.

* `aIndex`: player index. `Level`: the new level. For a Master Level gain, `Level` is the Master Level.
* **Return:** `-1` = the normal points of the server. `0` = no points for this level. `N` = exactly N points (up to 10000).
* **Notes:** on a normal level the value replaces the class points and the quest bonus point. On a Master Level it replaces the master skill tree point.

```lua
-- 10 points per level for VIP accounts, the normal amount for everyone else
function Vip_LevelUp(aIndex, level)
    if GetObjectAccountLevel(aIndex) >= 1 then
        return 10
    end
end

BridgeFunctionAttach("OnUserLevelUp", "Vip_LevelUp")
```

### OnUserExperience

`OnUserExperience(aIndex, Level, MasterLevel, Reset, MasterReset, Map, MapX, MapY, Experience)`

A player is about to receive experience from any source: monster, party, quest or item.

* `aIndex`: player index. `Level`, `MasterLevel`, `Reset`, `MasterReset`: the character's values. `Map`, `MapX`, `MapY`: where the player is. `Experience`: the amount about to be given.
* **Return:** the experience to give. `-1`, or nothing, keeps the amount.
* **Notes (partial):** the script runs before the Cosmetic Shop experience bonus, which is applied on top of the returned value. The number shown on screen when the monster dies is the one calculated before the script; the character really receives the value returned by the script, and the client catches up on the next level or relog.

```lua
-- double experience in Lorencia (map 0)
function DoubleExp_Lorencia(aIndex, level, masterLevel, reset, masterReset, map, x, y, experience)
    if map == 0 then
        return experience * 2
    end
end

BridgeFunctionAttach("OnUserExperience", "DoubleExp_Lorencia")
```

**Death, PK and respawn**

### OnUserDie

`OnUserDie(aIndex, bIndex)`

A player died. Fires before the rules of the events (Blood Castle, Devil Square, Chaos Castle...).

* `aIndex`: the player who died. `bIndex`: who killed: a player, a monster, or the owner of the summon that gave the last hit.

### OnCheckUserKiller

`OnCheckUserKiller(aIndex, bIndex)`

The server is about to give PK status to a player who killed another player.

* `aIndex`: the killer. `bIndex`: the victim.
* **Return:** `1` = receives PK status (default). `0` = does not.
* **Notes:** it fires after all the exceptions of the server (duel, guild war, Gens, events, maps without PK, self defense). A script can only remove the PK status; it cannot add it where the server already excused the kill.

### OnUserRespawn

`OnUserRespawn(aIndex, KillerType)`

A dead player is about to come back to life, before the respawn place is chosen.

* `aIndex`: player index. `KillerType`: how the player died, see [Killer types](#killer-types).
* **Notes:** a fall in Chaos Castle and a kill made by a script (`KillPlayer`) count as `0`. A death with no registered killer (poison, reflected damage, the end of an event) repeats the type of the character's previous death.

### OnMonsterDie

`OnMonsterDie(aIndex, bIndex)`

A monster was killed.

* `aIndex`: the monster. `bIndex`: who killed it. When a summon gave the last hit, `bIndex` is its owner.
* **Notes:** monsters removed without a fight (end of an event, a reload, `MonsterDelete`) do not fire it.

### OnMonsterDieGiveItem

`OnMonsterDieGiveItem(aIndex, bIndex, Map, MapX, MapY, ItemIndex, Money)`

A dead monster is about to drop an item or zen.

* `aIndex`: the monster. `bIndex`: the player who dealt the most damage. `Map`, `MapX`, `MapY`: where the monster died.
* `ItemIndex`: index of the item about to drop, or `-1` when the drop is zen. `Money`: amount of zen, or `-1` when the drop is an item.
* **Return:** `1` = cancels this drop. `0` = drops normally (default).
* **Notes (partial):** it covers the drop of [`ItemDrop.txt`](../muserver/data/item-drop.md) and the common drop (the item drawn from the monster drop table, and the zen). Cancelling an item of `ItemDrop.txt` ends the drop of that monster: the common drop does not draw another item in its place. Event item bags (EventItemBag), quest drops and the drops of events and invasions do not pass here. When the monster drops nothing, the event does not fire.

**Items**

### OnUserItemPick

`OnUserItemPick(aIndex, Index)`

A player is picking an item up from the ground, after the checks of the server.

* `aIndex`: player index. `Index`: slot of the item on the ground of that map. Read it with `MapGetItemTable(aIndex, Index)`.
* **Return:** `1` = can pick (default). `0` = cannot; the item stays on the ground.

### OnUserItemDrop

`OnUserItemDrop(aIndex, Slot, x, y)`

A player is throwing an item on the ground, after the checks of the server. It also covers opening a box by dropping it.

* `aIndex`: player index. `Slot`: inventory slot of the item. `x`, `y`: where it would fall.
* **Return:** `1` = can drop (default). `0` = cannot; the item goes back to its slot.

### OnUserItemMove

`OnUserItemMove(aIndex, aFlag, aSlot, bFlag, bSlot)`

A player is moving an item from one place to another.

* `aIndex`: player index. `aFlag`, `aSlot`: where the item comes from. `bFlag`, `bSlot`: where it goes. See [Item move flags](#item-move-flags).
* **Return:** `1` = can move (default). `0` = cannot; the item goes back to where it was.

```lua
-- nothing goes into the trade window in map 0
function NoTrade_Move(aIndex, aFlag, aSlot, bFlag, bSlot)
    if bFlag == 1 and GetObjectMap(aIndex) == 0 then
        return 0
    end
end

BridgeFunctionAttach("OnUserItemMove", "NoTrade_Move")
```

### OnCheckItemUse

`OnCheckItemUse(aIndex, ItemIndex, TargetIndex)`

A player is using an item: a jewel on another item, a potion, a scroll.

* `aIndex`: player index. `ItemIndex`: index of the item being used (`group * 512 + number`). `TargetIndex`: index of the item in the target slot, or `-1` when that slot is empty.
* **Return:** `1` = blocks the use. `0` = allows (default).
* **Notes:** it fires for every item use. When the item is not being applied on another item, `TargetIndex` comes from a slot sent by the client and may mean nothing.

### OnPotionInfinite

`OnPotionInfinite(aIndex, Potion)`

A potion was just used and is about to be consumed.

* `aIndex`: player index. `Potion`: item index of the potion.
* **Return:** `1` = the potion is not consumed. `0` = consumed (default).
* **Notes (partial):** see [Potions covered](#potions-covered-by-onpotioninfinite). Antidote does not pass here.

### OnCheckItemSell

`OnCheckItemSell(aIndex, slot, item)`

A player is selling an item to an NPC shop, after the checks of the server.

* `aIndex`: player index. `slot`: inventory slot. `item`: a table with the item, see [Item table](#item-table-of-oncheckitemsell).
* **Return:** `0` = blocks the sale. `1` = allows (default).

```lua
-- excellent items cannot be sold to NPCs
function NoSell_Excellent(aIndex, slot, item)
    if item.NewOption ~= 0 then
        NoticeSend(aIndex, 1, "Excellent items cannot be sold here.")
        return 0
    end
end

BridgeFunctionAttach("OnCheckItemSell", "NoSell_Excellent")
```

### OnChaosMixResult

`OnChaosMixResult(aIndex, Type, Item, Level)`

A Chaos Machine mix succeeded.

* `aIndex`: player index. `Type`: which mix, see [Chaos mix types](#chaos-mix-types). `Item`, `Level`: index and level of the item created, or `-1` and `0` when the mix creates no item.
* **Notes (partial):** a mix that fails does not fire the event.

**NPCs and commands**

### OnNpcTalk

`OnNpcTalk(aIndex, bIndex)`

A player clicked an NPC. Fires before quests, custom NPCs and shops.

* `aIndex`: the **NPC**. `bIndex`: the **player**.
* **Return:** `1` = the script handled the click; the game opens nothing. `0` = continue normally (default).
* **Notes:** it does not fire when the player already has a window open.

### OnCommandManagerDirect

`OnCommandManagerDirect(aIndex, str)`

A player typed something that starts with `/`. Fires before `Command.txt` is consulted, so it is the way to create commands entirely by script.

* `aIndex`: player index. `str`: the whole text typed, slash included (`/event 1`).
* **Return:** `1` = the script handled it. `0` = continue to `Command.txt` (default).
* **Notes:** it also fires for commands run by an NPC (custom NPC command).

```lua
function Cmd_Online(aIndex, str)
    if CommandGetArgString(str, 0) == "/online" then
        NoticeSend(aIndex, 1, "Players online: " .. GetGameServerCurUser())
        return 1
    end
    return 0
end

BridgeFunctionAttach("OnCommandManagerDirect", "Cmd_Online")
```

### OnCommandManager

`OnCommandManager(aIndex, code, arg)`

A player typed a command that exists in `Command.txt` and passed all its requirements (level, reset, zen, coins, delay, GM level).

* `aIndex`: player index. `code`: index of the command line in `Command.txt`. `arg`: the text after the command.
* **Return:** `1` = the script executed the command: the built-in command is skipped and the cost and delay are charged. `0` = not handled: the built-in command runs (default).
* **Notes (partial):** a command listed in `Command.txt` with no built-in behavior and no script does nothing. Commands created this way share one delay counter.

### OnCommandDone

`OnCommandDone(aIndex, code)`

A command from `Command.txt`, built-in or handled by a script, was executed and charged.

* `aIndex`: player index. `code`: index of the command line.
* **Notes:** it does not fire when the command fails (for example an invalid argument).

### OnResetCommand

`OnResetCommand(aIndex)`

A player completed a reset: the reset was applied, the rewards delivered and the character data resent. It covers `/reset`, the automatic reset and a reset asked through an NPC (custom NPC command): all of them go through the same command.

* `aIndex`: player index.

### OnMasterResetCommand

`OnMasterResetCommand(aIndex)`

The same, for the master reset, with the same coverage.

**Movement and combat**

### OnUserMove

`OnUserMove(aIndex, Map)`

A player is using the move window (M key) or `/move`, after the checks and before the cost is charged.

* `aIndex`: player index. `Map`: destination map.
* **Return:** `1` = blocks the move. `0` = allows (default).
* **Notes:** gates, teleport by skill and the Custom Move system do not pass here.

### OnUserWalk

`OnUserWalk(aIndex, UserX, UserY)`

A player is walking. Fires on every step packet.

* `aIndex`: player index. `UserX`, `UserY`: the current position of the player on the server.
* **Return:** `1` = blocks the step and puts the player back in place. `0` = allows (default).

### OnCheckUserTarget

`OnCheckUserTarget(aIndex, bIndex)`

A player is attacking another player, with a normal attack or a skill. An attack by a summon counts as its owner.

* `aIndex`: the attacker. `bIndex`: the target.
* **Return:** `1` = can attack (default). `0` = cannot.
* **Notes:** a script can only forbid. It cannot allow an attack the server forbids. Attacks on a GM never reach the script.

### OnUserDamage

`OnUserDamage(aIndex, bIndex, Damage, Skill, Combo, DmgFlag)`

A player is about to deal damage. The value is the final damage, before it is applied.

* `aIndex`: the attacking player. `bIndex`: the target (player or monster). `Damage`: damage about to be applied. `Skill`: number of the skill used. `Combo`: `1` when it is a combo. `DmgFlag`: see [Damage flags](#damage-flags).
* **Return:** the new damage. `-1` = the attack misses. Nothing = the damage is kept.
* **Notes (partial):** it only fires when the attacker is a player. Elemental damage, reflected damage, poison and other effects, and damage dealt by summons do not pass here.

```lua
-- players deal 20% less damage to other players in map 6
function Arena_Damage(aIndex, bIndex, damage, skill, combo, flag)
    if GetObjectType(bIndex) == 1 and GetObjectMap(aIndex) == 6 then
        return damage * 80 // 100
    end
end

BridgeFunctionAttach("OnUserDamage", "Arena_Damage")
```

**Server**

### OnReloadMonster

`OnReloadMonster()`

The monsters were reloaded (`/reload monster`). Monsters created by scripts were removed by the reload: create them again here.

### OnSQLAsyncResult

`OnSQLAsyncResult(resultTable, label, param, result)`

The answer of a `SQLAsyncQuery`. See [Database (SQL)](sql.md#asynchronous-queries) for the format and an example.

### OnPacketRecv

`OnPacketRecv(aIndex, Str)`

{% hint style="info" %}
**Not available yet.** This event receives text sent by a script running in the game client. Client-side Lua is planned; until then the event can be attached but never fires, and `Send` / `SendAll` do nothing.
{% endhint %}

---

## Morpheus events

These 16 events do not exist in Matrix-style servers.

### OnMinuteTick

`OnMinuteTick()`

Called every 60 seconds.

### OnUserChat

`OnUserChat(aIndex, text)`

A player sent a chat message, after the word filter, the mute and the anti-spam of the server.

* `aIndex`: player index. `text`: the message as typed, with its prefix (`~` party, `@` guild, `@@` alliance, `$` Gens).
* **Return:** `1` = blocks the message. `0` = lets it through (default).
* **Notes:** it covers normal, party, guild, alliance and Gens chat. Whispers, `/post` and commands do not pass here (for commands use `OnCommandManagerDirect`).

```lua
function Chat_NoLinks(aIndex, text)
    if string.find(string.lower(text), "http", 1, true) then
        NoticeSend(aIndex, 1, "Links are not allowed in chat.")
        return 1
    end
end

BridgeFunctionAttach("OnUserChat", "Chat_NoLinks")
```

### OnUserItemUse

`OnUserItemUse(aIndex, Slot)`

A player asked to use an inventory item, right after `OnCheckItemUse` allowed it.

* `aIndex`: player index. `Slot`: inventory slot of the item.
* **Notes:** it is the request. The server may still refuse the use (for example a potion with full life).

### OnTradeComplete

`OnTradeComplete(aIndex, bIndex)`

A trade between two players finished, with items and zen already exchanged.

* `aIndex`: the player who confirmed last. `bIndex`: the other player.

### OnPartyCreate

`OnPartyCreate(aIndex, PartyNumber)`

A party was created.

* `aIndex`: the leader. `PartyNumber`: the party, for the [party functions](functions-world.md#party).
* **Notes:** the second member arrives right after, through `OnPartyJoin`.

### OnPartyJoin

`OnPartyJoin(aIndex, PartyNumber)`

A player joined a party. It also fires when a member comes back after a reconnection, and for parties made by events.

### OnPartyLeave

`OnPartyLeave(aIndex, PartyNumber)`

A player left a party. When a party ends, it fires once for each member.

* **Notes:** when the player left by disconnecting, the event can arrive up to 0.1 second late, with the player already out of the game.

### OnGuildCreate

`OnGuildCreate(aIndex, GuildName)`

A guild was created.

* `aIndex`: the guild master. `GuildName`: name of the guild.
* **Notes:** it fires only on the GameServer where the guild was created.

### OnGuildJoin

`OnGuildJoin(aIndex, GuildName)`

A player joined a guild. It fires only on the GameServer where the new member is.

### OnGuildLeave

`OnGuildLeave(aIndex, GuildName, MemberName)`

A member left or was removed from a guild.

* `aIndex`: the member, or `-1` when the member is not on this GameServer (use `MemberName`). `GuildName`: name of the guild. `MemberName`: name of the character.
* **Notes:** it fires only on the GameServer where the request was made.

### OnGuildDestroy

`OnGuildDestroy(aIndex, GuildName)`

A guild was disbanded. The guild no longer exists when the event fires.

* `aIndex`: the guild master, or `-1`. `GuildName`: name of the guild.
* **Notes:** it fires only on the GameServer where the request was made.

### OnMonsterSpawn

`OnMonsterSpawn(aIndex, Class, Map)`

A monster or NPC was created, or a dead monster came back.

* `aIndex`: the monster. `Class`: monster number. `Map`: map number.
* **Notes:** it fires for every monster of the server, including the ones created at start-up (once for each line of the spawn file), by events and by scripts. Keep the handler very short. For some monsters created by events the final position is set right after the event.

**Morpheus systems**

### OnBattlePassLevelUp

`OnBattlePassLevelUp(aIndex, Level)`

The [Battle Pass](../muserver/customs/battle-pass.md) level of a player went up.

* `aIndex`: player index. `Level`: the new Battle Pass level.
* **Notes:** it fires once for each XP credit, with the final level, even when that credit raised several levels at once. See [Delivery of these four events](#delivery-of-these-four-events).

```lua
function Pass_OnLevelUp(aIndex, level)
    if GetObjectConnected(aIndex) ~= 3 then
        return                      -- the player already left
    end
    if level % 10 == 0 then
        NoticeSendToAll(1, GetObjectName(aIndex) .. " reached Battle Pass level " .. level .. "!")
    end
end

BridgeFunctionAttach("OnBattlePassLevelUp", "Pass_OnLevelUp")
```

### OnLimitBreak

`OnLimitBreak(aIndex, Duration, Power)`

A player activated the [Limit Breaker](../muserver/customs/limit-breaker.md).

* `aIndex`: player index. `Duration`: seconds the activation lasts. `Power`: power of the activation, in percent.
* **Notes:** to read the state later use the [Limit Breaker functions](morpheus-extras.md#limit-breaker). See [Delivery of these four events](#delivery-of-these-four-events).

### OnCosmeticPurchase

`OnCosmeticPurchase(aIndex, Kind, Id)`

A player bought a skin or a rune in the [Cosmetic Shop](../muserver/customs/cosmetic-shop.md), and the purchase was charged.

* `aIndex`: player index. `Kind`: `1` = skin, `2` = rune. `Id`: id of the cosmetic, 1 to 64.
* **Notes:** a cosmetic given for free (Battle Pass reward, GM command, `CosmeticGive`) does not fire it. See [Delivery of these four events](#delivery-of-these-four-events).

### OnShopPurchase

`OnShopPurchase(aIndex, ItemIndex, DurationType, Coin, Price)`

A purchase in the [Morpheus Shop](../muserver/customs/morpheus-shop.md) was charged. It covers the three kinds of purchase: an effect (seal or scroll), an item with an expiry time and a permanent item.

* `aIndex`: player index. `ItemIndex`: index of the item bought (`group * 512 + number`). `DurationType` and `Coin`: see [Shop purchase values](#shop-purchase-values). `Price`: the amount charged.
* **Notes:** for an item with an expiry time, the item is still being created when the event arrives and reaches the inventory a moment later. See [Delivery of these four events](#delivery-of-these-four-events).

```lua
local COIN_NAME = { [1] = "WCoinC", [2] = "WCoinP", [3] = "GoblinPoint" }

function Shop_OnPurchase(aIndex, itemIndex, durationType, coin, price)
    LogPrint("[Shop] index " .. aIndex .. " bought item " .. itemIndex
        .. " for " .. price .. " " .. (COIN_NAME[coin] or "?"))
end

BridgeFunctionAttach("OnShopPurchase", "Shop_OnPurchase")
```

### Delivery of these four events

`OnBattlePassLevelUp`, `OnLimitBreak`, `OnCosmeticPurchase` and `OnShopPurchase` have no return value and are never called on the spot. The server puts them in a queue and delivers them up to 0.1 second later.

* The player may already have left when the event arrives. In that case the reading functions return the neutral value (`0`, `""`) and actions do nothing. Check `GetObjectConnected(aIndex) == 3` before rewarding.
* With more than 2000 events waiting in the queue, new ones are dropped and a warning goes to the log.

---

## Value tables

### Chaos mix types

`Type` of `OnChaosMixResult`.

| Type | Mix |
|---|---|
| 1 | Chaos item (Chaos weapons) |
| 2 | Devil Square invitation |
| 3 | Item level upgrade (+10 to +15) |
| 4 | Dinorant |
| 5 | Fruit |
| 6 | Wing of level 2, and capes |
| 7 | Blood Castle invitation |
| 8 | Wing of level 1 |
| 9 | Pet (Dark Horse, Dark Raven) |
| 10 | Horn of Fenrir |
| 11 | Horn of Fenrir upgrade |
| 12 | Illusion Temple invitation |
| 13 | Feather of Condor |
| 14 | Wing of level 3 |
| 1000 + N | Any other built-in mix. N is the internal number of that mix. |
| other | A mix from [Custom Mix](../muserver/customs/custom-mix.md): the value is the index of the custom mix. |

### Item move flags

`aFlag` and `bFlag` of `OnUserItemMove`.

| Flag | Place |
|---|---|
| 0 | Inventory (equipment included) |
| 1 | Trade window |
| 2 | Warehouse |
| 3 | Chaos Machine |
| 4 | Personal shop |
| 5 to 20 | The other mix windows |

### Damage flags

`DmgFlag` of `OnUserDamage`. The value is one kind plus, when it applies, one multiplier.

| Value | Meaning |
|---|---|
| 0 | Common damage |
| 1 | Ignore defense |
| 2 | Excellent |
| 3 | Critical |
| + 64 | Double damage |
| + 128 | Combo |
| + 256 | Triple damage |

Example: `130` = combo (128) + excellent (2).

```lua
local kind   = flag % 64            -- 0 common, 1 ignore, 2 excellent, 3 critical
local double = (flag & 64) ~= 0
local combo  = (flag & 128) ~= 0
local triple = (flag & 256) ~= 0
```

### Killer types

`KillerType` of `OnUserRespawn`.

| Value | The player was killed... |
|---|---|
| 0 | by a monster or by the environment (a fall in Chaos Castle and `KillPlayer` included) |
| 1 | by another player |
| 2 | in a guild war |
| 3 | in a duel |

A death with no registered killer (poison, reflected damage, the end of an event) repeats the value of the character's previous death.

### Shop purchase values

`DurationType` and `Coin` of `OnShopPurchase`.

| `DurationType` | The item lasts |
|---|---|
| 1 | 1 day |
| 2 | 7 days |
| 3 | 30 days |
| 4 | forever (permanent) |

| `Coin` | Paid with |
|---|---|
| 1 | WCoinC |
| 2 | WCoinP |
| 3 | GoblinPoint |

### Potions covered by OnPotionInfinite

`Potion` is the item index: `14 * 512 + number`.

| Item | Name |
|---|---|
| 14,0 | Apple |
| 14,1 / 14,2 / 14,3 | Small / Medium / Large Healing Potion |
| 14,4 / 14,5 / 14,6 | Small / Medium / Large Mana Potion |
| 14,35 / 14,36 / 14,37 | Small / Medium / Large SD Potion |
| 14,38 / 14,39 / 14,40 | Small / Medium / Large Complex Potion |
| 14,70 | Elite Healing Potion |
| 14,71 | Elite Mana Potion |
| 14,133 | Elite SD Potion |

### Item table of OnCheckItemSell

| Field | Meaning |
|---|---|
| `Serial` | Serial of the item. |
| `Index` | Item index (`group * 512 + number`). |
| `Level` | Item level, 0 to 15. |
| `Durability` | Durability. |
| `Option1` | `1` when the item has its skill. |
| `Option2` | `1` when the item has luck. |
| `Option3` | Level of the additional option, 0 to 7. |
| `NewOption` | Excellent options, as a bit mask (0 = not excellent). |
| `SetOption` | Ancient (set) option. |
| `JoHOption` | Jewel of Harmony option. |
| `Option380` | Level 380 option. |
| `SocketOption1` to `SocketOption5` | Socket options. |
| `SocketOptionBonus` | Socket bonus option. |
| `IsPeriodicItem` | `1` when the item has an expiry time. |
| `PeriodicTime` | Seconds left until it expires, `0` when the item does not expire. |
