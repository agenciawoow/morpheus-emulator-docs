# Player functions

Reading and changing characters. Read [Conventions](functions.md#conventions) first: an invalid index never raises an error, it returns `0` or `""`.

Most getters also work on monsters and NPCs (name, class, level, life, map, position). Functions marked "player only" return the neutral value for anything else.

## Player getters

### Identity and connection

| Function | Returns | Description |
|---|---|---|
| `GetObjectConnected(aIndex)` | number | Connection state: `0` empty, `1` connected, `2` logged in, `3` in game. |
| `GetObjectType(aIndex)` | number | `1` player, `2` monster, `3` NPC, `6` bot. |
| `GetObjectAccount(aIndex)` | text | Account (login) name. |
| `GetObjectName(aIndex)` | text | Character name. For a monster or NPC, its name. |
| `GetObjectIpAddress(aIndex)` | text | IP address of the player, for example `203.0.113.10`. |
| `GetObjectHardwareId(aIndex)` | text | Hardware id sent by the client. |
| `GetObjectAuthority(aIndex)` | number | Authority value of the character. |
| `GetObjectAccountLevel(aIndex)` | number | Account (VIP) level: `0` free, `1` to `3` VIP. |
| `GetObjectAccountExpireDate(aIndex)` | text | Date the account level expires. |
| `GetObjectOfflineFlag(aIndex)` | number | `1` when the character is in offline attack, offline store or offline helper. |
| `GetUserLanguage(aIndex)` | number | Language of the player's client: `0` Eng, `1` Por, `2` Spn. Morpheus also has `3` Chs, `4` Kor, `5` Vie, `6` Tai. |
| `GetObjectIndexByName(name)` | number | Index of the character with that name, in game. `-1` if not found. Upper and lower case must match. |
| `GetIndexByAccountName(account)` | number | Index of the player logged into that account. `-1` if the account is not logged in. |

```lua
local index = GetObjectIndexByName("Hero")
if index ~= -1 then
    NoticeSend(index, 1, "A GM is looking for you.")
end
```

### Class, level and points

| Function | Returns | Description |
|---|---|---|
| `GetObjectClass(aIndex)` | number | Class of the character. For a monster or NPC, its number in `Monster.txt`. |
| `GetObjectChangeUp(aIndex)` | number | Evolution of the character. |
| `GetObjectLevel(aIndex)` | number | Level. |
| `GetObjectLevelUpPoint(aIndex)` | number | Free points to distribute. |
| `GetObjectExperience(aIndex)` | number | Normal experience (not the Master one). |
| `GetObjectMasterLevel(aIndex)` | number | Master Level. |
| `GetObjectMasterPoint(aIndex)` | number | Free master skill tree points. |
| `GetObjectReset(aIndex)` | number | Resets. |
| `GetObjectMasterReset(aIndex)` | number | Master resets. |
| `GetObjectStrength(aIndex)` | number | Strength points distributed. |
| `GetObjectDexterity(aIndex)` | number | Agility points distributed. |
| `GetObjectVitality(aIndex)` | number | Vitality points distributed. |
| `GetObjectEnergy(aIndex)` | number | Energy points distributed. |
| `GetObjectLeadership(aIndex)` | number | Command points distributed. |
| `GetObjectExtraStrength(aIndex)` | number | Strength added by items and buffs. |
| `GetObjectExtraDexterity(aIndex)` | number | Agility added by items and buffs. |
| `GetObjectExtraVitality(aIndex)` | number | Vitality added by items and buffs. |
| `GetObjectExtraEnergy(aIndex)` | number | Energy added by items and buffs. |
| `GetObjectExtraLeadership(aIndex)` | number | Command added by items and buffs. |
| `GetObjectDefaultStrength(aIndex)` | number | Starting strength of the class. Player only. |
| `GetObjectDefaultDexterity(aIndex)` | number | Starting agility of the class. Player only. |
| `GetObjectDefaultVitality(aIndex)` | number | Starting vitality of the class. Player only. |
| `GetObjectDefaultEnergy(aIndex)` | number | Starting energy of the class. Player only. |
| `GetObjectDefaultLeadership(aIndex)` | number | Starting command of the class. Player only. |

### Life, mana, shield

| Function | Returns | Description |
|---|---|---|
| `GetObjectLive(aIndex)` | number | `1` when the object is alive. |
| `GetObjectLife(aIndex)` | number | Current life, as a whole number. |
| `GetObjectMaxLife(aIndex)` | number | Maximum life in effect: base plus bonus. |
| `GetObjectMana(aIndex)` | number | Current mana, as a whole number. |
| `GetObjectMaxMana(aIndex)` | number | Maximum mana in effect. |
| `GetObjectBP(aIndex)` | number | Current stamina (AG). |
| `GetObjectMaxBP(aIndex)` | number | Maximum stamina in effect. |
| `GetObjectShield(aIndex)` | number | Current shield (SD). |
| `GetObjectMaxShield(aIndex)` | number | Maximum shield in effect. |

### Position and state

| Function | Returns | Description |
|---|---|---|
| `GetObjectMap(aIndex)` | number | Map number. |
| `GetObjectMapX(aIndex)` | number | X position. |
| `GetObjectMapY(aIndex)` | number | Y position. |
| `GetObjectPKCount(aIndex)` | number | PK count. |
| `GetObjectPKLevel(aIndex)` | number | PK level, `1` to `6`. |
| `GetObjectPKTimer(aIndex)` | number | PK timer. |
| `GetObjectChange(aIndex)` | number | Monster number the character is transformed into. `-1` when not transformed. |
| `GetObjectInterface(aIndex)` | number | Type of the window the player has open (trade, warehouse, shop...). `0` when none. |
| `GetWarehouseNumber(aIndex)` | number | Number of the warehouse selected with the warehouse command. |
| `GetObjectPartyNumber(aIndex)` | number | Party number. `-1` when not in a party. |
| `QuestStateCheck(aIndex, quest)` | number | `1` when the classic quest with that index in `Quest.txt` is complete. |
| `GetEventEntryLimit(aIndex, event)` | text | **Partial.** Events: `0` Blood Castle, `1` Chaos Castle, `2` Devil Square, `3` Doppelganger, `4` Illusion Temple, `5` Imperial Guardian. This server has no entry limit per event: returns `"Unlimited"` for a valid player, `"null"` for an invalid index and `""` for an event outside 0 to 5. |

### Guild and Gens

| Function | Returns | Description |
|---|---|---|
| `GetObjectGuildNumber(aIndex)` | number | Guild number. |
| `GetObjectGuildName(aIndex)` | text | Guild name, `""` when not in a guild. |
| `GetObjectGuildStatus(aIndex)` | number | Rank in the guild: `0` member, `32` battle master, `64` assistant master, `128` guild master. |
| `GetObjectGuildRelationship(aIndex, bIndex)` | number | Relation between the guilds of two players: `0` none, `1` alliance, `2` rival. |
| `GetObjectGuildUnionNumber(aIndex)` | number | Alliance number. |
| `GetObjectGuildUnionName(aIndex)` | text | Alliance name. |
| `GetObjectCSGuildSide(aIndex)` | number | **Partial.** Side of the player's guild in Castle Siege. It only has a value on the Castle Siege GameServer; on a normal GameServer it is always `0`. |
| `GetObjectGensFamily(aIndex)` | number | `0` none, `1` Vanert, `2` Duprian. |
| `GetObjectGensRank(aIndex)` | number | Gens ranking position. |
| `GetObjectGensSymbol(aIndex)` | number | Gens rank symbol. |
| `GetObjectGensContribution(aIndex)` | number | Gens contribution points. |

More guild functions are in [World functions](functions-world.md#guild).

### Script options and permissions

| Function | Returns | Description |
|---|---|---|
| `UserGetOrigOptionValue(aIndex, option)` | number | Value of an attribute coming from items and buffs, without what scripts added. Option names below. |
| `UserGetOptionValue(aIndex, option)` | number | Value a script set for that attribute with `UserSetOptionValue`. |
| `PermissionCheck(aIndex, permission)` | number | **Partial.** `1` when the player has the permission. Every player starts with all permissions (1 to 49). See [Permissions](#permissions). |

---

## Player setters and actions

All of these return `1` when applied and `0` when not.

### Life, stamina, shield

| Function | Returns | Description |
|---|---|---|
| `SetObjectLife(aIndex, value)` | 1 / 0 | **Partial.** Sets the current life of a living player, monster or NPC, between 1 and the maximum. It cannot set 0: to kill use `KillPlayer`. |
| `SetObjectAddLife(aIndex, value)` | 1 / 0 | **Partial.** Sets the bonus life. On a player it lasts until the next attribute recalculation (item change, level up, `UserCalcAttribute`). |
| `SetObjectMaxLife(aIndex, value)` | 1 / 0 | **Partial.** Sets the base maximum life. On a player it lasts until the next attribute recalculation; on a monster it is permanent. |
| `SetObjectShield(aIndex, value)` | 1 / 0 | Sets the current shield, up to the maximum. Player only. |
| `SetObjectAddShield(aIndex, value)` | 1 / 0 | **Partial.** Sets the bonus shield, until the next attribute recalculation. Player only. |
| `SetObjectMaxShield(aIndex, value)` | 1 / 0 | **Partial.** Sets the base maximum shield, until the next attribute recalculation. Player only. |
| `SetObjectBP(aIndex, value)` | 1 / 0 | Sets the current stamina (AG), up to the maximum. Player only. |
| `SetObjectAddBP(aIndex, value)` | 1 / 0 | **Partial.** Sets the bonus stamina, until the next attribute recalculation. Player only. |
| `SetObjectMaxBP(aIndex, value)` | 1 / 0 | **Partial.** Sets the base maximum stamina, until the next attribute recalculation. Player only. |
| `KillPlayer(aIndex)` | 1 / 0 | Kills the character. There is no killer: no PK is counted and no experience or zen is lost. |

### Level and points

| Function | Returns | Description |
|---|---|---|
| `SetObjectLevel(aIndex, level)` | 1 / 0 | Sets the level, from 1 to the maximum level of the server. Adjusts the experience, recalculates and updates the client. Does not change the points. |
| `SetObjectLevelUpPoint(aIndex, points)` | 1 / 0 | Sets the free points, 0 to 2,000,000,000. Updates the client. |
| `SetObjectStrength(aIndex, value)` | 1 / 0 | Sets strength. Minimum = starting value of the class, maximum = `MaxStatPoint` of the account level. Recalculates and updates the client. |
| `SetObjectDexterity(aIndex, value)` | 1 / 0 | Sets agility, same limits. |
| `SetObjectVitality(aIndex, value)` | 1 / 0 | Sets vitality, same limits. |
| `SetObjectEnergy(aIndex, value)` | 1 / 0 | Sets energy, same limits. |
| `SetObjectLeadership(aIndex, value)` | 1 / 0 | Sets command. Dark Lord and Lord Emperor only. |
| `AddUserStrength(aIndex, points)` | 1 / 0 | Adds strength (a negative value subtracts), within the same limits. Does not use the free points. |
| `AddUserAgility(aIndex, points)` | 1 / 0 | Adds agility. |
| `AddUserVitality(aIndex, points)` | 1 / 0 | Adds vitality. |
| `AddUserEnergy(aIndex, points)` | 1 / 0 | Adds energy. |
| `AddUserCommand(aIndex, points)` | 1 / 0 | Adds command. Dark Lord and Lord Emperor only. |
| `AddObjectExperience(aIndex, amount)` | 1 / 0 | Gives experience through the normal path: the character levels up, and seals that freeze experience are respected. Up to 2,147,483,647 per call. |
| `SetObjectMasterLevel(aIndex, level)` | 1 / 0 | Sets the Master Level, from 0 to the maximum of the server. Only for characters already in Master Level. Does not change the master points. |
| `SetObjectMasterPoint(aIndex, points)` | 1 / 0 | Sets the free master points, 0 to 65535. Only for characters already in Master Level. |
| `MasterSkillTreeRebuild(aIndex, group)` | 1 / 0 | **Partial.** `0` resets the whole master skill tree. Groups 1 to 3 (one column) are not available and return `0`. |
| `SetUserReset(aIndex, reset, type, reAddPoint)` | 1 / 0 | **Partial.** Changes the resets. `type`: `0` replace, `1` add. `reAddPoint = 1` gives back all points using the rule of the reset command. Saved to the database. The character's day, week and month reset counters go back to zero. Limit: the maximum reset of the server, or 1,000,000. |
| `SetUserMasterReset(aIndex, masterReset, type, reAddPoint)` | 1 / 0 | **Partial.** The same, for master resets. |

```lua
-- move free points into strength, like an "/addstr" command
function GiveStrength(aIndex, points)
    local free = GetObjectLevelUpPoint(aIndex)
    if points < 1 or free < points then
        return false
    end

    local before = GetObjectStrength(aIndex)
    AddUserStrength(aIndex, points)

    -- the stat stops at the server limit, so charge only what was really added
    local used = GetObjectStrength(aIndex) - before
    SetObjectLevelUpPoint(aIndex, free - used)
    return used > 0
end
```

### PK, chat and account

| Function | Returns | Description |
|---|---|---|
| `SetObjectPKCount(aIndex, value)` | 1 / 0 | Sets the PK count, 0 to 100. |
| `SetObjectPKLevel(aIndex, value)` | 1 / 0 | Sets the PK level, 1 to 6. The client and the players around are updated. |
| `SetObjectPKTimer(aIndex, value)` | 1 / 0 | Sets the PK timer. |
| `PKLevelSend(aIndex, pkLevel)` | 1 / 0 | Sends a PK level to the client. |
| `SetObjectChatLimitTime(aIndex, seconds)` | 1 / 0 | **Partial.** Mutes the player. The server counts the mute in minutes: the seconds are rounded up. |
| `SetObjectSkillBlockTime(aIndex, skill, ms)` | 1 / 0 | **Partial.** Blocks one skill of the player for `ms` milliseconds. See below. |
| `UserSetAccountLevel(aIndex, level, seconds)` | 1 / 0 | Sets the account (VIP) level, 0 to 3, for that many seconds. The change appears on the player a moment later, when the JoinServer answers. See also `VipSet` in [Morpheus extras](morpheus-extras.md#vip). |
| `UserDisconnect(aIndex)` | 1 / 0 | Disconnects the player: asks the client to close now and forces the connection down about 2 seconds later. An offline-mode character is closed in about 5 seconds. |
| `UserGameLogout(aIndex, type)` | 1 / 0 | Logs the player out: `0` close the game, `1` character selection, `2` server selection. Refused (`0`) during a trade, with the warehouse or Chaos Machine open, and right after PvP. |

`SetObjectSkillBlockTime`:

* `skill` is the skill index of the server (the number in the first column of `Skill.txt`). An unknown skill returns `0`.
* `ms` is in **milliseconds**, up to 86,400,000 (24 hours). A longer time is cut to 24 hours.
* A time of `0` or less, or left out, **removes** the block of that skill.
* While blocked, the skill simply does not come out, the same way as a skill that is still in cooldown.
* The block lasts for the session of the character and is removed by `/reload lua`. Up to 32 skills can be blocked per player; beyond that the call returns `0`.

```lua
-- no Teleport (skill 6) for 30 seconds
SetObjectSkillBlockTime(aIndex, 6, 30 * 1000)

-- lift the block
SetObjectSkillBlockTime(aIndex, 6)
```

### Attributes and client updates

| Function | Returns | Description |
|---|---|---|
| `UserSetOptionValue(aIndex, option, value)` | 1 / 0 | Adds a bonus to one attribute of the player. Option names below. Limit: -100,000,000 to 100,000,000. Call `UserCalcAttribute` after it. |
| `UserCalcAttribute(aIndex)` | 1 / 0 | Recalculates all attributes of the character. |
| `UserInfoSend(aIndex)` | 1 / 0 | Sends the character sheet again (level, points, attributes). |
| `LevelUpSend(aIndex)` | 1 / 0 | Updates the level on the client. |
| `MasterLevelUpSend(aIndex)` | 1 / 0 | Updates the Master Level on the client. |
| `UserActionSend(aIndex, bIndex, action)` | 1 / 0 | Makes the character perform an action (0 to 255) towards `bIndex`. |
| `SkinChangeSend(aIndex, monster)` | 1 / 0 | Transforms the character into that monster. `-1` goes back to normal. |
| `PermissionInsert(aIndex, permission)` | 1 / 0 | **Partial.** Gives a permission back to the player. |
| `PermissionRemove(aIndex, permission)` | 1 / 0 | **Partial.** Removes a permission from the player. See [Permissions](#permissions). |

To move a character (`MoveUser`, `MoveUserEx`, `SetObjectMap`) see [Movement and maps](functions-world.md#movement-and-maps). For zen and coins see [Money](functions-world.md#money).

### Option names

For `UserSetOptionValue`, `UserGetOptionValue` and `UserGetOrigOptionValue`. The name is a text and must be written exactly.

| Kind | Names |
|---|---|
| Damage | `AddPhysiDamage`, `AddMagicDamage`, `AddCurseDamage`, `AddMinPhysiDamage`, `AddMaxPhysiDamage`, `AddMinMagicDamage`, `AddMaxMagicDamage`, `AddMinCurseDamage`, `AddMaxCurseDamage` |
| Attack and speed | `AddAttackSuccessRate`, `AddPhysiSpeed`, `AddMagicSpeed` |
| Defense | `AddDefense`, `AddDefenseSuccessRate`, `SubDefense`, `AddDamageReduction`, `AddDamageReflect` |
| Life, mana, stamina, shield | `AddMaxHP`, `AddMaxMP`, `AddMaxBP`, `AddMaxSD` |
| Stats | `AddStrength`, `AddDexterity`, `AddVitality`, `AddEnergy`, `AddLeadership` |
| Critical and excellent | `AddCriticalDamageRate`, `AddCriticalDamage`, `AddExcellentDamageRate`, `AddExcellentDamage`, `AddIgnoreDefenseRate` |
| Experience and drop | `AddExperienceRate`, `AddMasterExperienceRate`, `AddVolcanoExperienceRate`, `AddPartyBonusExperienceRate`, `AddItemDropRate` |
| Recovery | `AddHPRecovery`, `AddMPRecovery`, `AddBPRecovery`, `AddSDRecovery`, `AddHPRecoveryRate`, `AddMPRecoveryRate`, `AddBPRecoveryRate`, `AddSDRecoveryRate` |
| Sword power | `AddSwordPowerDamageRate`, `AddSwordPowerDefenseRate` |
| Multipliers | `MulPhysiDamage`, `MulMagicDamage`, `MulCurseDamage`, `MulAttackSuccessRate`, `MulPhysiSpeed`, `MulMagicSpeed`, `MulDefense`, `MulDefenseSuccessRate`, `MulMaxHP`, `MulMaxMP`, `MulMaxBP`, `MulMaxSD` |
| Dividers | `DivPhysiDamage`, `DivMagicDamage`, `DivCurseDamage`, `DivAttackSuccessRate`, `DivPhysiSpeed`, `DivMagicSpeed`, `DivDefense`, `DivDefenseSuccessRate`, `DivMaxHP`, `DivMaxMP`, `DivMaxBP`, `DivMaxSD` |

The values a script sets are kept apart from the values of items and buffs, and are applied together at the next recalculation. They are removed by themselves when the player logs out and when the scripts are reloaded, so give them again in `OnCharacterEntry`.

```lua
-- +50 defense and +5% experience for VIP accounts
function VipBonus_OnEntry(aIndex)
    if GetObjectAccountLevel(aIndex) >= 1 then
        UserSetOptionValue(aIndex, "AddDefense", 50)
        UserSetOptionValue(aIndex, "AddExperienceRate", 5)
        UserCalcAttribute(aIndex)
    end
end

BridgeFunctionAttach("OnCharacterEntry", "VipBonus_OnEntry")
```

### Permissions

| Number | Permission |
|---|---|
| 1 | Move item |
| 2 | Sell item |
| 3 | Buy item |
| 4 | Use item |
| 5 | Drop item |
| 6 | Pick item |
| 7 | Open trade |
| 8 | Open personal shop |
| 9 | Use the Chaos Machine |
| 10 | Open the cash shop |
| 11 | Use chat |
| 12 | Move the character |
| 13 to 49 | Free for your own use |

{% hint style="warning" %}
On this server the permissions are a **flag store**: `PermissionRemove` records that the player lost the permission, and `PermissionCheck` tells you so, but the server does not block the action by itself. To really block it, check the permission inside the matching event. The state lasts until the player logs out or the scripts are reloaded.
{% endhint %}

```lua
-- make permission 5 (drop item) really block drops
function Perm_OnDrop(aIndex, slot, x, y)
    if PermissionCheck(aIndex, 5) == 0 then
        return 0
    end
end

BridgeFunctionAttach("OnUserItemDrop", "Perm_OnDrop")
```
