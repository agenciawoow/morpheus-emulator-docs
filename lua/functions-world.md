# World functions

Inventory, items, money, monsters, movement, buffs, parties, guilds and invasions. Read [Conventions](functions.md#conventions) first: an invalid index, a map that is not loaded, a coordinate outside 0 to 255 or a value out of range never raises an error. The function does nothing and returns `0`, or the neutral value shown.

Item indexes are always `group * 512 + number`.

## Inventory

Slots are numbered from 0:

| Slots | What |
|---|---|
| 0 to 11 | Equipment (weapons, armor, wings, pet, rings, pendant) |
| 12 to 75 | Main inventory |
| 76 to 203 | Extended inventory |
| 204 to 235 | Personal shop |

| Function | Returns | Description |
|---|---|---|
| `InventoryGetWearSize()` | number | Number of equipment slots: `12`. |
| `InventoryGetMainSize()` | number | End of the main inventory: `76`. |
| `InventoryGetFullSize()` | number | Total number of slots: `236`. |
| `InventoryGetItemIndex(aIndex, slot)` | number | Index of the item in that slot. `-1` when the slot is empty or invalid. |
| `InventoryGetItemTable(aIndex, slot)` | table | **Partial.** The item in that slot, see [Item table](#item-table). For an empty or invalid slot the table has `Index = -1`. |
| `InventoryGetItemCount(aIndex, item, level)` | number | How many of that item the player has. `level` `-1` (or left out) = any level. Stackable items count their units. |
| `InventoryGetFreeSlotCount(aIndex)` | number | Free cells of the inventory. To know if an item fits use `InventoryCheckSpaceByItem`. |
| `InventoryCheckSpaceByItem(aIndex, item)` | 1 / 0 | `1` when that item fits in the inventory. |
| `InventoryCheckSpaceBySize(aIndex, width, height)` | 1 / 0 | `1` when something of that size (1 to 8 each) fits. |
| `InventoryDelItemIndex(aIndex, slot)` | 1 / 0 | **Partial.** Deletes the item in that slot. Personal shop slots (204 to 235) are not deleted. For an equipped item the attributes are recalculated and the look is updated. |
| `InventoryDelItemCount(aIndex, item, level, count)` | 1 / 0 | Deletes that many of the item, searching from slot 0. Equipped items are included. |
| `ItemGetSpecialOption(aIndex, invSlot, slot)` | table | Option `slot` (0 to 13) of the item in `invSlot`: `{Index, Value}`. `nil` when the inventory slot is empty or `slot` is out of range. `0` when the player is invalid. |
| `ItemSetSpecialOption(aIndex, invSlot, slot, optionIndex, optionValue)` | 1 / 0 | **Partial.** Changes one option of an item, in memory only: the value is calculated again when the item is reloaded or moved. Slot 0 of an item with a skill is refused. Values from 0 to 65535. |

```lua
-- charge 10 Jewels of Chaos (12,15) for a service
local CHAOS = 12 * 512 + 15

function PayChaos(aIndex)
    if InventoryGetItemCount(aIndex, CHAOS, -1) < 10 then
        NoticeSend(aIndex, 1, "You need 10 Jewels of Chaos.")
        return false
    end
    return InventoryDelItemCount(aIndex, CHAOS, -1, 10) == 1
end
```

### Item table

Returned by `InventoryGetItemTable` and `MapGetItemTable`.

| Field | Meaning |
|---|---|
| `Index` | Item index. `-1` when there is no item. |
| `Serial` | Serial of the item. |
| `Level` | Item level, 0 to 15. |
| `Durability` | Durability. |
| `Option1` | `1` when the item has its skill. |
| `Option2` | `1` when the item has luck. |
| `Option3` | Level of the additional option, 0 to 7. |
| `NewOption` | Excellent options, as a bit mask. |
| `SetOption` | Ancient (set) option. |
| `JoHOption` | Jewel of Harmony option. |
| `Option380` | Level 380 option. |
| `SocketOption1` to `SocketOption5` | Socket options. |
| `SocketOptionBonus` | Socket bonus option. |
| `IsPeriodicItem` | `1` when the item has an expiry time. Inventory only. |
| `PeriodicTime` | Moment the item expires, as a Unix time. Inventory only. |
| `PeriodicTimeConvert` | The same moment as text: `YYYY-MM-DD HH:MM:SS`. Inventory only. |
| `PeriodicTimeRemain` | Seconds left. Inventory only. |
| `PeriodicTimeRemainConvert` | Time left as text: `Nd HH:MM:SS`. Inventory only. |
| `X`, `Y` | Position on the ground. `MapGetItemTable` only. |

## Items

| Function | Returns | Description |
|---|---|---|
| `GetItemName(item)` | text | Name of the item. `"(Unknown)"` when it does not exist. |
| `GetItemLevelName(item, level)` | text | **Partial.** Returns the base name of the item; this server has no separate names per level. `"(Unknown)"` when the item does not exist or the level is outside 0 to 15. |
| `ItemGiveEx(aIndex, item, level, dur, skill, luck, option, excellent, ...)` | 1 / 0 | **Partial.** Creates an item in the player's inventory. See below. |
| `ItemGive(aIndex, specialValue)` | 1 / 0 | **Partial.** Gives the player one full opening of the [EventItemBag](../muserver/data/event-item-bag.md) with that special value. What does not fit in the inventory falls at the player's feet, reserved for that player. |
| `ItemDropEx(aIndex, map, x, y, item, level, dur, skill, luck, option, excellent, ...)` | 1 / 0 | **Partial.** Drops an item on the ground. See below. |
| `ItemDrop(aIndex, map, x, y, specialValue)` | 1 / 0 | Drops one opening of an EventItemBag at that place. Refused on a wall or empty tile and on a map that is not loaded. |
| `MapGetItemTable(aIndex, slot)` | table | **Partial.** The item lying on the ground of the map where the player is, slot 0 to 299. Same [Item table](#item-table), plus `X` and `Y`. For an empty slot the table has `Index = -1`. |

### ItemGiveEx and ItemDropEx

```lua
ItemGiveEx(aIndex, item, level, dur, skill, luck, option, excellent,
           set, joh, opt380, socket1, socket2, socket3, socket4, socket5, socketBonus, duration)

ItemDropEx(aIndex, map, x, y, item, level, dur, skill, luck, option, excellent,
           set, joh, opt380, socket1, socket2, socket3, socket4, socket5, socketBonus, duration, owner)
```

The first line of arguments is required. The second line is optional.

| Argument | Values | Meaning |
|---|---|---|
| `item` | item index | `group * 512 + number`. |
| `level` | 0 to 15 | Item level. |
| `dur` | 0 to 255 | Durability. `0` = the default of the item. |
| `skill` | 0, 1 | `1` = with skill. |
| `luck` | 0, 1 | `1` = with luck. |
| `option` | 0 to 7 | Level of the additional option. |
| `excellent` | 0 to 63 | Excellent options, as a bit mask. |
| `set` | 0 to 15 | Ancient (set) option. Default `0`. |
| `joh` | 0 to 255 | Jewel of Harmony option. Default `0`. |
| `opt380` | 0 to 255 | Level 380 option. Default `0`. |
| `socket1` to `socket5` | 0 to 255 | Socket options. `255` = no socket (default). |
| `socketBonus` | 0 to 255 | Socket bonus. Default `255`. |
| `duration` | seconds | Time until the item expires. `0` = permanent (default). |
| `owner` | player index | `ItemDropEx` only: who can pick the item up first. Invalid or left out = anyone. |

What to know:

* **The item is created a moment later**, not on the same line: the request goes to the DataServer, like every item created by the server.
* **`ItemGiveEx` checks the inventory space first.** It returns `0` and creates nothing when the item does not fit. Items requested in the last 5 seconds are counted, so giving several items in a row is safe.
* Both return `0` and create nothing when the item does not exist or a value is out of range.
* In `ItemDropEx`, `aIndex` must be a player in game: the request is made in that player's name.

```lua
-- give a +9 Dragon Armor (8,1) with luck, only if it fits
local ARMOR = 8 * 512 + 1

if ItemGiveEx(aIndex, ARMOR, 9, 0, 0, 1, 0, 0) == 0 then
    NoticeSend(aIndex, 1, "Make room in your inventory first.")
end
```

## Money

| Function | Returns | Description |
|---|---|---|
| `GetObjectMoney(aIndex)` | number | Zen the character is carrying. |
| `SetObjectMoney(aIndex, zen)` | 1 / 0 | Sets the zen of the character, 0 to 2,000,000,000, and updates the client. |
| `MoneySend(aIndex, zen)` | 1 / 0 | Only updates the number shown on the player's screen. The zen on the server does not change: use `SetObjectMoney` for that. |
| `MoneyDrop(map, x, y, zen, aIndex)` | 1 / 0 | **Partial.** Drops zen on the ground. The fifth argument is ignored. |
| `ObjectGetCoin(aIndex)` | 4 numbers | **Partial.** Returns Coin1 (WCoinC), Coin2 (WCoinP), Coin3 (Goblin Points) and a fourth value that is always `0`. |
| `ObjectAddCoin(aIndex, coin1, coin2, coin3)` | 1 / 0 | Adds coins. A negative value counts as 0. Each coin stops at 2,000,000,000. The player gets the usual "coins received" notice. |
| `ObjectSubCoin(aIndex, coin1, coin2, coin3, coin4)` | 1 / 0 | **Partial.** Removes coins. The balance is checked first: if any coin is short, it returns `0` and removes nothing. Asking to remove the fourth coin returns `0`. |

```lua
-- sell a service for 50 WCoinC
function PayWCoin(aIndex)
    local coin1, coin2, coin3 = ObjectGetCoin(aIndex)
    if coin1 < 50 then
        NoticeSend(aIndex, 1, "You need 50 WCoinC.")
        return false
    end
    return ObjectSubCoin(aIndex, 50, 0, 0, 0) == 1
end
```

## Monsters

| Function | Returns | Description |
|---|---|---|
| `GetMonsterName(class)` | text | Name of the monster. `"(Unknown)"` when it does not exist. |
| `MonsterCreate(class, map, x, y, dir, range)` | index or `-1` | **Partial.** Creates a monster or NPC. See below. |
| `MonsterDelete(index)` | 1 / 0 | Removes a monster or NPC. Never a player or a bot. If it is a summon, its owner is released. |
| `MonsterSummonCreate(aIndex, class, life, defense, defenseRate, damage, attackRate)` | 1 / 0 | **Partial.** Gives the player a summon of that monster class. The five rates are extra percent (0 to 10000) on top of the base monster. It replaces the current summon. NPCs are refused. The summon goes away when the player leaves, not when scripts are reloaded. |
| `MonsterSummonDelete(aIndex)` | 1 / 0 | Removes the player's summon. |

### MonsterCreate

| Argument | Values | Meaning |
|---|---|---|
| `class` | monster number | Number in `Monster.txt`. |
| `map`, `x`, `y` | | Where it appears. The map must be loaded on this GameServer and the tile must not be a wall or empty. |
| `dir` | 0 to 7, or -1 | Direction it faces. `-1` (or left out) = random. |
| `range` | 0 to 50 | How far it wanders from its place. `0` (or left out) = it only moves to chase a target. Use `0` for NPCs. |

* It returns the **index of the new object, or `-1`** when nothing was created. Do not test the result against `0`: `0` is a valid index.
* The monster **does not come back after it dies**. Its slot stays taken until you call `MonsterDelete`.
* Every monster created by scripts is removed by `/reload lua` and by a monster reload. After a monster reload, create them again in `OnReloadMonster`.
* Monster classes reserved for built-in events (200, 215 to 222, 277, 278, 283, 286 to 288) are refused.

```lua
local index = MonsterCreate(43, 0, 150, 130, -1, 5)
if index == -1 then
    LogColor(1, "[MyEvent] the monster could not be created")
end
```

## Movement and maps

| Function | Returns | Description |
|---|---|---|
| `GetMapName(map)` | text | Name of the map. `"(Unknown)"` when the map is not registered. |
| `MapCheckAttr(map, x, y, attr)` | 1 / 0 | `1` when that tile has the attribute: `1` safe zone, `2` occupied, `4` wall, `8` empty. Maps 0 to 199. A map that is not loaded returns `0`. |
| `MoveUser(aIndex, gate)` | 1 / 0 | Moves the player to a gate of `Gate.txt`, with the same rules the game applies to that gate (Gens, mounts in Atlans and Icarus, Castle Siege...). |
| `MoveUserEx(aIndex, map, x, y)` | 1 / 0 | Moves the player to a position. Refused for a dead player, during another teleport, and on a wall or empty tile. If the map belongs to another GameServer, the player changes server. |
| `SetObjectMap(aIndex, map)` | 1 / 0 | **Partial.** Teleports the player to that map, at once. See below. |
| `SetObjectMapX(aIndex, x)` | 1 / 0 | **Partial.** Teleports the player to that X, at once. |
| `SetObjectMapY(aIndex, y)` | 1 / 0 | **Partial.** Teleports the player to that Y, at once. |

{% hint style="warning" %}
`SetObjectMap`, `SetObjectMapX` and `SetObjectMapY` **move the player immediately, one call at a time**. A script that calls the three in a row teleports the player three times. To send a player somewhere, use one `MoveUserEx(aIndex, map, x, y)`. They work on players only, and they do not change GameServer: a map of another server returns `0`.
{% endhint %}

```lua
-- is the player standing in a safe zone?
local map, x, y = GetObjectMap(aIndex), GetObjectMapX(aIndex), GetObjectMapY(aIndex)
if MapCheckAttr(map, x, y, 1) == 1 then
    NoticeSend(aIndex, 1, "You are in a safe zone.")
end
```

## Effects

Effects are the buffs and debuffs of `Effect.txt`.

| Function | Returns | Description |
|---|---|---|
| `EffectAdd(aIndex, mode, effect, seconds, value1, value2, value3, value4)` | 1 / 0 | Gives an effect. `mode` `0` = use the duration written in `Effect.txt`; any other value = use `seconds`. Values fixed in `Effect.txt` win over `value1` to `value4` (0 to 65535). |
| `EffectDel(aIndex, effect)` | 1 / 0 | Removes that effect. |
| `EffectCheck(aIndex, effect)` | 1 / 0 | `1` when the object has that effect. |
| `EffectClear(aIndex)` | 1 / 0 | Removes the common effects. Persistent effects and the ones that come from items stay. |

```lua
local EFFECT = 1      -- an effect index from your Effect.txt

if EffectCheck(aIndex, EFFECT) == 0 then
    EffectAdd(aIndex, 1, EFFECT, 600, 0, 0, 0, 0)    -- 10 minutes
end
```

`FireworksSend(aIndex, x, y)` is listed here too because it is visual only:

| Function | Returns | Description |
|---|---|---|
| `FireworksSend(aIndex, x, y)` | 1 / 0 | Shows fireworks at that position to the player and to everyone who sees the player. |

## Party

The party number of a player is `GetObjectPartyNumber(aIndex)` (`-1` = no party).

| Function | Returns | Description |
|---|---|---|
| `PartyCreate(aIndex)` | 1 / 0 | Creates a party with that player as leader. Read the new number with `GetObjectPartyNumber`. |
| `PartyDestroy(party)` | 1 / 0 | Ends the party. |
| `PartyAddMember(party, aIndex)` | 1 / 0 | Adds the player. Refused when the player is already in a party or the party is full. |
| `PartyDelMember(party, aIndex)` | 1 / 0 | **Partial.** Removes the player. With only 2 members, removing one ends the party (game rule). |
| `PartyGetMemberCount(party)` | number | Members in the party. |
| `PartyGetMemberIndex(party, slot)` | number | Index of the member in that slot, counting from 0. `-1` when the slot is empty. |

```lua
-- send a notice to the whole party of a player
function NoticeParty(aIndex, text)
    local party = GetObjectPartyNumber(aIndex)
    if party == -1 then
        NoticeSend(aIndex, 1, text)
        return
    end
    for slot = 0, PartyGetMemberCount(party) - 1 do
        local member = PartyGetMemberIndex(party, slot)
        if member ~= -1 then
            NoticeSend(member, 1, text)
        end
    end
end
```

## Guild

| Function | Returns | Description |
|---|---|---|
| `ObjectGetUserGuildInfo(aIndex)` | table | Guild data of the player, see below. An empty table when the player has no guild. |
| `ObjectGuildRequest(aIndex, bIndex)` | 1 / 0 | Player `aIndex` asks to join the guild of master `bIndex`, exactly like the request made in the client, with all its checks. `1` = the window opened on the master. |
| `ObjectGuildAddMember(aIndex, guildName)` | 1 / 0 | **Partial.** Puts the player in a guild with no confirmation. `1` = request sent; the player joins a moment later. The member limit is respected when the master is online. Refused during the siege. |
| `ObjectGuildDelMember(aIndex, guildName)` | 1 / 0 | **Partial.** Removes the player from the guild. `1` = request sent. Removing the guild master is refused. Refused during the siege. |
| `SetObjectGuildNotice(aIndex, notice)` | 1 / 0 | **Partial.** Changes the notice of the player's guild, up to 58 characters. It is saved to the database and the members are told. An empty text clears the notice in memory only. |
| `SetObjectGuildStatus(aIndex, status)` | 1 / 0 | **Partial.** Changes the rank of the player: `0` member, `32` battle master, `64` assistant master. `1` = request sent. `128` (guild master) and changing the master are refused. The limit on the number of battle masters and assistants is not applied. |

Fields of `ObjectGetUserGuildInfo`:

| Field | Meaning |
|---|---|
| `GuildCount` | Members in the guild. |
| `GuildTotalScore` | Total score of the guild. |
| `GuildPlayScore` | Current war score. |
| `UserNumber` | Server number of the player in the guild list. `-1` if not found. |
| `UserConnected` | Object index of the player in the guild list. `-1` if not found. |
| `UserStatus` | Rank of the player. `-1` if not found. |

```lua
local info = ObjectGetUserGuildInfo(aIndex)
if info.GuildCount ~= nil then
    NoticeSend(aIndex, 1, GetObjectGuildName(aIndex) .. ": " .. info.GuildCount .. " members")
end
```

## Invasions

The invasions of the [Invasion manager](../muserver/events/invasions.md). The index is the invasion number, 0 to 49.

| Function | Returns | Description |
|---|---|---|
| `InvasionGetState(index)` | number | `0` not scheduled, `1` waiting for its time, `2` running. |
| `InvasionGetRemainTime(index)` | number | Seconds left in the current state. |
| `InvasionSetRemainTime(index, seconds)` | 1 / 0 | Changes the time left, up to 30 days. `0` forces the change of state on the next second. |
| `InvasionGetMonsterTable(index)` | table | List of the monsters of the invasion. Each entry: `{Index, Class, Map, X, Y, Live}`. |

```lua
if InvasionGetState(0) == 2 then
    local alive = 0
    for _, monster in ipairs(InvasionGetMonsterTable(0)) do
        if monster.Live == 1 then
            alive = alive + 1
        end
    end
    NoticeSendToAll(1, "Invasion: " .. alive .. " monsters left.")
end
```
