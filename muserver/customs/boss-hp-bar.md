# Boss HP Bar

A big boss health bar at the top of the screen, a live **Top 5 Damage** ranking of the players hitting the boss, and a **victory notice** with the player who dealt the most damage when the boss dies.

## What it is

Three parts, each with its own switch:

| Part | What the player sees | Needs the server? |
|---|---|---|
| **Boss HP bar** | A themed bar at the top center with the boss name, level, HP and %, for the bosses listed in `BossHPBar.txt`. | No: client only. |
| **Top 5 Damage** | A panel with the 5 players who dealt the most damage in the current fight: rank, class portrait, name, damage, % of the total and a bar compared to the leader. | Yes: `BossDamageRankSwitch`. |
| **Victory notice** | "BOSS DEFEATED", the boss name, the Top 1 (most damage, **not** the last hit) and the player's own position. | Yes: `BossVictorySwitch`. |

The server only **reads** the fight: drops, boss attributes and behavior do not change. Bosses not in the list keep the original interface.

How damage is counted:

* Only **effective** damage counts: on the killing blow, only the HP that was left (overkill counts for nobody).
* Damage is kept by character name, so a player who relogs in the middle of the fight keeps it.
* With no damage for `BossDamageRankResetSec` seconds the fight is considered abandoned and the count starts over.
* If the boss disappears without dying (event ended, despawn, map change), the fight is discarded.
* The ranking goes to the participants on the boss's map and to every player who has the boss in view.

## Enable it

All three parts ship **on** in the release of 22/12/2026.

| Where | Key | Shipped | Meaning |
|---|---|---|---|
| Client settings (GetMainInfo `MainInfo.ini`), section `[Custom]` | `EnableBossHPBar` | `1` | `1` = own bar at the top for the listed bosses. `0` = original bar. |
| same | `EnableBossTopDamage` | `1` | `1` = Top 5 Damage panel. Needs `BossDamageRankSwitch = 1` on the server. |
| same | `EnableBossVictoryEffect` | `1` | `1` = victory notice. Needs `BossVictorySwitch = 1` on the server. |
| `GameServer/Data/GameServerInfo - Custom.dat` | `BossDamageRankSwitch` | `1` (code default `0`) | `1` = the server counts damage and sends the live ranking. |
| same | `BossVictorySwitch` | `1` (code default `0`) | `1` = the server sends the defeat with the Top 1. |
| same | `BossDamageRankUpdateMs` | `500` | Minimum time between two rankings of the same boss, in ms. Range 250..5000. |
| same | `BossDamageRankResetSec` | `60` | Seconds without damage that end the fight. Range 10..3600. |

With both server switches at `0` no damage is counted and nothing is sent. With the three client keys at `0` (or missing) nothing changes in the client and the art is not even loaded. Nothing is sent by the client, so `HackPacketCheck.txt` needs no change for this system.

### Install order

1. Stop the GameServers. Copy the new `GameServer.exe` to every GameServer folder, and the CS build to `GameServerCS`.
2. Copy `Data/Custom/BossHPBar/BossHPBar.txt` to `Data/Custom/` of every server room.
3. Paste at the end of `GameServerInfo - Custom.dat` of **every** GameServer, GameServerCS included:

```ini
;========================================================================
; Boss HP Bar System (Data\Custom\BossHPBar\BossHPBar.txt = the same as the Encoder)
; BossDamageRankSwitch   1 = live Top 5 damage (client: EnableBossTopDamage)
; BossVictorySwitch      1 = defeat notice with the Top 1 (client: EnableBossVictoryEffect)
; BossDamageRankUpdateMs minimum ranking interval (250..5000)
; BossDamageRankResetSec no damage for this long: the fight resets (10..3600)
;========================================================================
BossDamageRankSwitch            = 1
BossVictorySwitch               = 1
BossDamageRankUpdateMs          = 500
BossDamageRankResetSec          = 60
```

4. Start the GameServers and look for the blue line:

```
[BossHPBar] carregado: bosses=5 rejeitadas=0 ranking=1 vitoria=1
```

5. In GetMainInfo: paste the three keys in `MainInfo.ini`, inside `[Custom]`, right **before** the `[Interface]` line; put the same `BossHPBar.txt` in `Local\`; generate `morph.pak`.

```ini
;====================================================================================================
; Boss HP Bar System (Local\BossHPBar.txt: MonsterID Switch Type). Each key turns on one part:
; EnableBossHPBar          1: own bar at the top for the bosses of BossHPBar.txt | 0: original bar
; EnableBossTopDamage      1: Top 5 Damage window (needs BossDamageRankSwitch = 1 on the GameServer)
; EnableBossVictoryEffect  1: victory animation (needs BossVictorySwitch = 1 on the GameServer)
;====================================================================================================
EnableBossHPBar = 1
EnableBossTopDamage = 1
EnableBossVictoryEffect = 1
```

6. Publish `main.exe`, `morph.pak` and the art as **one** update with a **new version number** (see [Publishing updates](../../dashboard/client-hub/publishing-updates.md)):

| Files | Used by |
|---|---|
| `data/interface/bosshpbar/boss_bar_1` .. `boss_bar_8` (each with `_s` and `_t` sizes) | PC: the bar frames |
| `data/interface/bosshpbar/top_damage`, `top_damage_s`, `top_damage_t` | PC: Top 5 and victory panel |
| `data/font/roboto_400regular.ttf`, `roboto_700bold.ttf` | PC: smooth Top 5 text. Without them the PC uses the game font |
| `data/ui/ingamehud.html`, `css/ingamehud.css`, `js/ingamehud.js`, `assets/hud/boss/`, `assets/hud/topdamage/` | Mobile and web HUD |

{% hint style="warning" %}
**`morph.pak` must be generated by the Encoder (GetMainInfo) delivered with this release**, and published together with the new `main.exe`. A pak from an older or third-party Encoder makes the new `main.exe` crash during loading.
{% endhint %}

### Platforms

| Platform | What draws it |
|---|---|
| PC (Windows) | Native interface. |
| Android, iOS, mobile web | HTML HUD, with the same art. The small native HP bar over the boss's head is hidden while the new HUD is up. |

On Android the HUD is inside the app: the new bar and Top 5 only appear with an app version that includes them. On iPhone they appear once the client update is published. Mixing versions breaks nothing: an old client keeps the old boss bar.

{% hint style="info" %}
If you already published the **first** Top 5 design (patch of 21/12/2026), delete `data/interface/bosshpbar/boss_top5_parts.ozt` and `data/ui/assets/hud/boss/top5_*.webp` from your update source before publishing the new one. The `boss_bar_*` and `bar_*.webp` files stay.
{% endhint %}

## Files & syntax

One file, `BossHPBar.txt`, **identical** in `Data/Custom/BossHPBar/` (server: which bosses are counted) and in GetMainInfo `Local\` (client: which bar each boss gets). One row per boss, then `end`.

| Column | Meaning | Values |
|---|---|---|
| `MonsterID` | Monster class (server `Monster.txt`) | 0..1023 |
| `Switch` | `0` = original bar. `1` = custom bar + Top 5 + victory | 0 / 1 |
| `Type` | Bar art: `0` Original, `1` Infernal, `2` Royal, `3` Frost, `4` Arcane, `5` Infernal II, `6` Royal II, `7` Frost II, `8` Arcane II | 0..8 |

A boss outside the list, with `Switch 0`, with `Type 0`, or whose art failed to load, uses the original interface. Keep exactly 3 columns per row: extra columns are ignored by the server and logged in red (`lido com 3 coluna(s) e esta linha tem N a mais - ignoradas`).

## Example

`BossHPBar.txt`, as shipped:

```
//MonsterID Switch Type
275   1   1      // Kundun     - Infernal
295   1   2      // Erohim     - Royal
459   1   3      // Selupan    - Frost
361   1   4      // Nightmare  - Arcane
561   1   8      // Medusa     - Arcane II
end
```

To add a boss, add a row with its class from your `Monster.txt` on **both** sides, then `/reload custom` on the server and regenerate and publish `morph.pak`.

## What the player sees

<figure><img src="../../.gitbook/assets/hud-boss-top5.png" alt="Boss bar and Top 5 Damage on the mobile HUD"><figcaption><p>Mobile/web HUD: the boss bar at the top and the Top 5 Damage panel open.</p></figcaption></figure>

**The bar** appears when a listed boss is close (about 12 steps) or being fought, and fades out a few seconds after the boss leaves the screen. It shows the name, level, HP (large values shortened, for example `279,2M`), the % with two decimals, and an orange trail when HP drops.

**The Top 5** appears below the bar while there is damage. Its header has the title, the fight time, an **arrow** and an **X**:

| Control | Result |
|---|---|
| Arrow | Collapses the panel to its header (remembered). Tap again to expand. |
| X | Closes the panel until the **next** boss. |
| Drag (header on PC, finger on mobile) | Moves the panel; the position is saved. |

Rows: shield for ranks 1-3 and a number for 4-5, the class portrait (gold rim for the leader), the name, the damage, the % of the total and a bar compared to the leader (gold for 1st, violet for the others). The panel goes away 15 seconds after the last ranking.

<figure><img src="../../.gitbook/assets/hud-boss-top5-folded.png" alt="Top 5 collapsed to its header"><figcaption><p>Mobile/web HUD: the Top 5 collapsed to its header with the arrow.</p></figcaption></figure>

The bar can be moved too: on PC drag it with the left button (right click puts it back in the default place); on mobile drag it with the finger. On mobile, taps on the bar and on the Top 5 do not attack the monster behind them, and both hide when the player hides the HUD or opens camera mode.

**The victory notice** shows when the boss dies: "BOSS DEFEATED", the boss name, the Top 1 with portrait, damage and %, "Congratulations to the participants!", and the player's own position, share and the number of participants.

<figure><img src="../../.gitbook/assets/hud-boss-victory.png" alt="Boss defeated notice"><figcaption><p>Mobile/web HUD: the victory notice with the Top 1 and the player's position.</p></figcaption></figure>

The server also writes each defeat in the GameServer log:

```
[BossHPBar] boss <class> derrotado no mapa <map>: top1 <name> (<damage> de <total>), <N> participante(s), <seconds> s
```

## Commands related

None. The bar and the panels appear by themselves. Admin: `/reload custom` (see below).

## Pitfalls

* **The bar shows, the Top 5 does not.** `BossDamageRankSwitch = 0` on that GameServer, or `EnableBossTopDamage = 0` in the published `morph.pak`. The same applies to the victory notice with `BossVictorySwitch` / `EnableBossVictoryEffect`.
* **Nothing on any boss.** The boss is not in `BossHPBar.txt` (or has `Switch 0` / `Type 0`), or `morph.pak` was not regenerated and published with `main.exe`.
* **The bar shows but the Top 5 never fills.** The boss is in `Local\BossHPBar.txt` but not in the server's copy (or has `Switch 0` there). Keep both files identical.
* **`[BossHPBar] desligado`** in the log = both server switches are `0`. **`nao abriu ... ranking e vitoria desligados`** = the file is missing from `Data/Custom/BossHPBar/`.
* **PC: bar missing for one bar type.** That art (`boss_bar_N`) was not published; those bosses fall back to the original bar.
* **PC: Top 5 and victory only as plain text.** `top_damage` art not published. Plain-looking Top 5 text = the Roboto fonts are missing in `data/font/`.
* **Mobile shows the old Top 5.** The app is an older version (Android carries its HUD inside the app) or the update with the new `ingamehud` files was not published.
* The Top 1 is the player with the most damage, not the one who landed the last hit.
* A low `BossDamageRankResetSec` resets the ranking during long breaks (for example while the party heals). A high one keeps an abandoned fight's ranking until the boss dies.
* Turn it on in **every** GameServer, GameServerCS included, and copy the file to every server room.

## Reload module

* `/reload custom` re-reads the four `Boss*` keys and `BossHPBar.txt`. Fights in progress continue; fights of bosses removed from the list are dropped.
* The client side (`Local\BossHPBar.txt` and the `[Custom]` keys) has no hot reload: regenerate `morph.pak` and [publish the update](../../dashboard/client-hub/publishing-updates.md) with a new version number.

## Related pages

* [GameServerInfo - Custom](../gameserver/custom.md)
* [Monsters](../data/monsters.md)
* [Client settings reference](../client/client-settings-reference.md)
* [Limit Breaker](limit-breaker.md)
* [Cosmetic Shop](cosmetic-shop.md)
* [Publishing updates](../../dashboard/client-hub/publishing-updates.md)
