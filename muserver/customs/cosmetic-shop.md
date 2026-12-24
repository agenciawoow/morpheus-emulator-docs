# Cosmetic Shop

A store of looks: **skins** that replace the character's body and **runes** drawn on the ground under the character. Players preview them in 3D, buy them once per account and switch them on and off per character. Optional small bonuses per item.

## What it is

* **Skins.** A body model drawn in place of the 5 armor pieces. In the shipped mode the character keeps its weapon, shield, wings, pet and all animations. A skin can add a glow on the pieces, an outline and a permanent aura.
* **Runes.** An animated circle on the ground under the character, with light, sparks and lightning. 16 runes ship.
* **Ownership.** A purchase belongs to the **account**: every character of the account owns it. Which skin and which rune are **in use** is chosen **per character**. Each item can only be bought once per account, even with two GameServers.
* **Prices.** Each item can be sold in one or more currencies (Zen, WCoinC, WCoinP, Goblin Points, website wallet); the player picks the currency. An item without a valid price shows as "Coming soon".
* **Requirements.** Minimum level, resets, master resets, VIP level and allowed classes, per item.
* **Bonuses (optional).** Up to 4 per item: EXP, drop, Zen, PvE damage/defense, PvP damage/defense, max HP, attack speed. Only the skin and the rune **in use** count, and each type has a global cap.

The client decides **how** each item is drawn (from `morph.pak`); the server decides **who** owns and uses what, the prices, the requirements and the bonuses.

## Enable it

Both halves ship **on** in the release of 22/12/2026.

| Where | Key | Shipped | Meaning |
|---|---|---|---|
| `GameServer/Data/GameServerInfo - Custom.dat` | `CosmeticShopSwitch` | `1` (code default `0`) | Server half. `0` = shop inert. |
| `GameServerInfo - Custom.dat` | `CosmeticShopWalletID` | `0` | Website wallet charged by currency 4. `0` = currency 4 is off. |
| `GameServerInfo - Custom.dat` | `RuneOnlySafezoneSwitch` | `0` | `1` = runes are only **drawn** inside safe zones. Visual only: bonuses still apply everywhere. |
| Client settings (GetMainInfo `MainInfo.ini`), section `[CosmeticShop]` | `Enable` | `1` | Client half. The catalog goes into `morph.pak` only with this on. Without it the menu item does not appear. |
| `Data/Hack/HackPacketCheck.txt` | row `217` | `217  *  0  0  0  0` | Lets the client send the shop packets. Without it the shop stays silent. |
| `Data/Command.txt` | line `90` | `"/cosmetic"` | Opens the shop for every player; `give` is GM only (see [Commands related](#commands-related)). |

### Install order

1. Stop **all** servers.
2. Copy the new `DataServer.exe`. On boot it creates the tables `MorpheusCosmeticOwned` and `MorpheusCosmeticActive` by itself (`SQL/003_cosmetic_shop.sql` is optional).
3. Copy the new `GameServer.exe` to every GameServer folder, and the CS build to `GameServerCS`.
4. Copy the folder `Data/Custom/Cosmetic/` (`CosmeticShop.txt`, `CosmeticSkin.txt`, `CosmeticRune.txt`) to `Data/Custom/` of every server room.
5. Paste at the end of `GameServerInfo - Custom.dat` of **every** GameServer, GameServerCS included:

```ini
;========================================================================
; Cosmetic Shop (Data\Custom\Cosmetic\). Turn on together with [CosmeticShop] Enable in MainInfo.ini.
; RuneOnlySafezoneSwitch: 1 = runes only show inside the safe zone (visual only; bonuses stay).
;========================================================================
CosmeticShopSwitch              = 1
CosmeticShopWalletID            = 0
RuneOnlySafezoneSwitch          = 0
```

6. Add this line to `Data/Command.txt` after line 89 (`/clima`), before `end`:

```
	90       "/cosmetic"		1	1	1	1			0	0	0	0			0	0	0	0			0	0	0	0			0	0	0	0			0	0	0	0		0	0		0	0	0	//cosmetic			- Cosmetic Shop: opens the panel; give <name> <kind> <id> grants for free (GM only)
```

7. Check `Data/Hack/HackPacketCheck.txt`: the row with `Index` 217 must have `*` in the `Value` column.
8. Start the DataServer, then the GameServers. Look for:

```
[Cosmetic] tabelas MorpheusCosmeticOwned/Active prontas                     (DataServer, blue)
[Cosmetic] carregado: itens=... moedas=... rejeitadas=0 ...                (GameServer, blue)
[Cosmetic] HackPacketCheck.txt com a linha 217 (0xD9): pacotes liberados    (GameServer, blue)
```

9. In GetMainInfo: add the `[CosmeticShop]` section to `MainInfo.ini`, put `CosmeticSkin.txt`, `CosmeticRune.txt`, `CosmeticAura.txt` and `CosmeticText.txt` in `Local\`, and generate `morph.pak`.

```ini
[CosmeticShop]
;====================================================================================================
; Cosmetic Shop
; Needs CosmeticShopSwitch = 1 on the GameServer.
;====================================================================================================
Enable = 1
```

10. Publish `main.exe`, `morph.pak` and the art (`data/custom/skin/`, `data/custom/rune/`, `data/ui/cosmeticshop.html`, `data/ui/assets/cosmetic/`) as **one** update with a **new version number**. See [Publishing updates](../../dashboard/client-hub/publishing-updates.md).

{% hint style="danger" %}
**`CosmeticShop.txt` ships with TEST prices, requirements and bonuses.** Review every price, requirement and bonus before opening the shop to the public.
{% endhint %}

{% hint style="warning" %}
**`morph.pak` must be generated by the Encoder (GetMainInfo) delivered with this release.** A pak from an older or third-party Encoder makes the new `main.exe` crash during loading. `main.exe` and `morph.pak` are one delivery.
{% endhint %}

## Files & syntax

| File | Server `Data/Custom/Cosmetic/` | Client `Local\` | What it holds |
|---|---|---|---|
| `CosmeticShop.txt` | yes | - | Currencies, prices, requirements, bonuses, caps |
| `CosmeticSkin.txt` | yes | yes | The skins (ids, names, model, look) |
| `CosmeticRune.txt` | yes | yes | The runes (ids, names, textures, look) |
| `CosmeticAura.txt` | - | yes | Permanent auras used by skins (same format as `LimitBreakProfile.txt`) |
| `CosmeticText.txt` | - | yes | Description of each item in the shop panel |

`CosmeticSkin.txt` and `CosmeticRune.txt` must be **exactly the same** on the server and in `Local\`: the client draws with them and the server sells with them. If any of the three server files is missing or invalid, the shop turns off with the red line `[Cosmetic] arquivos incompletos ... - loja DESLIGADA`.

### CosmeticShop.txt

Five numbered sections, each ending with `end`. `Kind` is always `1` = skin, `2` = rune; `Id` is the item id from `CosmeticSkin.txt` / `CosmeticRune.txt`.

**Section 0 - accepted currencies**: `CurrencyId Enable "Label"`

| CurrencyId | Currency |
|---|---|
| `0` | Zen |
| `1` | WCoinC |
| `2` | WCoinP |
| `3` | Goblin Points |
| `4` | Website wallet (needs `CosmeticShopWalletID` > 0) |

`Enable 0` = the currency is neither shown nor accepted, even if an item lists it.

**Section 1 - prices**: `Kind Id CurrencyId Price`. Repeat the row with another currency to let the player choose. `Price` 1..2,000,000,000. An item without a valid price shows as "Coming soon".

**Section 2 - requirements**: `Kind Id MinLevel MinReset MinMReset AccountLevel ClassMask`

| Column | Meaning |
|---|---|
| `MinLevel` / `MinReset` / `MinMReset` | Minimum level, resets, master resets. |
| `AccountLevel` | `0` Free, `1` VIP 1, `2` VIP 2, `3` VIP 3. |
| `ClassMask` | Sum of: `1` Dark Wizard, `2` Dark Knight, `4` Fairy Elf, `8` Magic Gladiator, `16` Dark Lord, `32` Summoner, `64` Rage Fighter. `0` = all classes. |

Items without a row here have no requirement.

**Section 3 - bonuses (optional, up to 4 per item)**: `Kind Id BonusType Value`

| BonusType | Bonus | Cap key (section 4) |
|---|---|---|
| `1` | EXP % | `MaxExpPct` |
| `2` | Drop % | `MaxDropPct` |
| `3` | Zen % | `MaxZenPct` |
| `4` | PvE damage % | `MaxPveDmgPct` |
| `5` | PvE defense % | `MaxPveDefPct` |
| `6` | PvP damage % | `MaxPvpDmgPct` |
| `7` | PvP defense % | `MaxPvpDefPct` |
| `8` | Max HP % | `MaxHpPct` |
| `9` | Attack speed (points) | `MaxAttackSpeed` |

The skin and the rune in use add up; the sum of each type is cut at its cap.

**Section 4 - config**: `Key Value`

| Key | Shipped | Meaning |
|---|---|---|
| `ChatMessage` | `1` | `1` = system messages in the chat. |
| `DsTimeoutSec` | `10` | No answer from the DataServer in this time = shop unavailable for that session. |
| `BuyTimeoutSec` | `30` | A purchase without answer in this time is refused. |
| `LogBuy` | `1` | `1` = write every purchase in the GameServer log. |
| `MaxExpPct` ... `MaxAttackSpeed` | see example | Caps of section 3. |

### CosmeticSkin.txt

| Column | Meaning |
|---|---|
| `Id` | 1..64, unique. The number used by the server, the database and `CosmeticShop.txt`. |
| `Enable` | `0` = out of the shop (players who own it still see it). `1` = on sale. |
| `"Name"` | Name in the shop (up to 31 letters). |
| `"Model"` | `Data\Custom\Skin\<name>.bmd`, without extension. |
| `Mode` | `0` = body: a model built for the bones of `Player.bmd`; replaces the 5 pieces and keeps weapon, shield, wings, pet and all animations. `1` = transformation: a model with its own skeleton and animations (like a transformation ring); weapon-type animations are lost. |
| `Scale` | 0.5..2.0 (1.0 = normal size). |
| `PreviewRotY` / `PreviewY` | Initial angle (degrees) and height adjustment in the 3D preview. |
| `Effect` | Glow on the pieces: `0` none, `1` fire, `2` ice, `3` darkness, `4` holy, `5` poison, `6` arcane, `7` chrome. |
| `Parts` | Which pieces get the `Effect` (sum): `1` helm, `2` armor, `4` pants, `8` gloves, `16` boots, `32` right weapon, `64` shield/left weapon, `128` wings. `31` = body, `255` = all. |
| `AuraProfile` | Id in `CosmeticAura.txt` (permanent aura), `0` = none. |
| `GlowR` `GlowG` `GlowB` / `GlowPulse` | Body outline color (`0 0 0` = none); `GlowPulse 1` = pulsing. |
| `Rarity` | `1` common, `2` rare, `3` epic, `4` legendary (card color). |
| `"Icon"` | `assets/cosmetic/skin/<name>.webp` in the panel; `"*"` = card made by the 3D viewer. |

The glow (`Effect`) follows the game option "Item effects"; the skin and its aura always show. A cosmetic aura is replaced by the Limit Breaker aura while the Limit Breaker is active, and comes back after.

### CosmeticRune.txt

| Column | Meaning |
|---|---|
| `Id` / `Enable` / `"Name"` | Same as skins (1..64, `0` = out of the shop, up to 31 letters). |
| `"Texture"` | `Data\Custom\Rune\<name>` (the ring). Two runes can share a texture. |
| `Scale` | Side of the circle in terrain cells (1.0 = 100 units). |
| `RotSpeed` | Rotation speed (0.01 slow, 0.03 fast, negative = other way, 0 = still). |
| `Opacity` | 0.05..1.0 (0.9 recommended). |
| `Blend` | `0` = alpha only. `1` = alpha + additive glow in the `Glow` color. |
| `"Layer2"` / `Layer2Scale` / `Layer2Speed` | Second texture spinning the other way (`"-"` = none), its relative size (0.2..3.0) and speed. |
| `Pulse` | Size and glow "breathing": `0` none, `0.1` soft .. `0.5` strong. |
| `GlowR` `GlowG` `GlowB` / `GlowIntensity` | Colored light on the ground around (`0 0 0` = none); intensity 0..3. |
| `Particles` / `Lightning` | Sparks rising from the edge, short lightning along the edge: 0..3 each. |
| `PartR` `PartG` `PartB` | Color of sparks and lightning (0.0..4.0). |
| `"GlowTex"` / `GlowPulse` | Third layer: additive glow over ring and core (`"-"` = none); pulse 0..100 %. |
| `Rarity` | `1` common .. `4` legendary. |
| `"Icon"` | `assets/cosmetic/rune/<name>.webp` in the panel; `"*"` = the texture itself. |

### CosmeticText.txt (client only)

`Kind Id "Description"`, up to 247 letters. Without a row, the panel builds a sentence from the item's effects.

## Example

`CosmeticShop.txt` (shipped test values, shortened):

```
0
//Id Enable "Label"
0   1      "Zen"
1   1      "WCoinC"
2   1      "WCoinP"
3   1      "Goblin Point"
4   0      "Carteira"          // website wallet: off
end

1
//Kind Id Currency Price
2    1  1          4500        // Rune 1: 4,500 WCoinC
2    1  0          500000000   // ...or 500,000,000 Zen (the player chooses)
2    5  3          5000        // Rune 5: 5,000 Goblin Points
1    2  1          15000       // Skin 2: 15,000 WCoinC
end

2
//Kind Id MinLevel MinReset MinMReset AccountLevel ClassMask
2    6  300      0        0         1            0     // Rune 6: level 300 and VIP 1, every class
1    2  250      0        0         0            0     // Skin 2: level 250
end

3
//Kind Id BonusType Value
2    1  1         3     // Rune 1: EXP +3 %
2    1  4         2     // Rune 1: PvE damage +2 %
1    2  4         3     // Skin 2: PvE damage +3 %
end

4
ChatMessage     1
DsTimeoutSec    10
BuyTimeoutSec   30
LogBuy          1
MaxExpPct       30
MaxDropPct      30
MaxZenPct       50
MaxPveDmgPct    20
MaxPveDefPct    20
MaxPvpDmgPct    10
MaxPvpDefPct    10
MaxHpPct        20
MaxAttackSpeed  20
end
```

`CosmeticSkin.txt`, as shipped:

```
//Id Enable "Name"                     "Model"     Mode Scale RotY  PosY  Effect Parts Aura GlowR GlowG GlowB Pulse Rarity "Icon"
1   1   "Ferreiro de Lorencia"         "Smith01"   0    1.00  180.0 0.0   0      0     0    0.0   0.0   0.0   0     2      "skin_ferreiro"
2   1   "Ferreiro Infernal"            "Smith01"   0    1.00  180.0 0.0   1      255   1    1.0   0.5   0.1   1     4      "skin_ferreiro"
3   1   "Cavaleiro Abóbora"            "Skin001"   0    1.00  180.0 0.0   0      0     0    0.0   0.0   0.0   0     3      "skin_abobora"
4   1   "Rena de Natal"                "Skin002"   0    1.00  180.0 0.0   0      0     0    0.0   0.0   0.0   0     3      "skin_rena"
end
```

Skin 2 reuses the model of skin 1 with a fire glow on every piece (`Effect 1`, `Parts 255`), an orange pulsing outline and aura profile 1.

`CosmeticRune.txt`, two shipped rows (a 3-layer rune and a single-art rune):

```
//Id Enable "Name"          "Texture"        Scale RotSpeed Opacity Blend "Layer2" L2Scale L2Speed Pulse GlowR GlowG GlowB GlowInt Part Light PartR PartG PartB "GlowTex"          GPulse Rarity "Icon"
2   1   "Runa do Sol"       "rune_sol"       2.80  0.015    0.95    1     "-"      1.0     0.8     0.10  1.00  0.50  0.10  1.0     2    0     1.2   0.7   0.2   "rune_sol_glow"    40     3      "rune_sol"
12  1   "Runa Infernal"     "rune_infernal"  2.0   0.010    0.95    0     "-"      1.0     1.0     0.10  1.00  0.25  0.05  1.0     2    0     1.2   0.4   0.1   "-"                0      4      "rune_infernal"
end
```

Skin and rune names are shown as written: translate them in these files if your players do not speak Portuguese.

## What the player sees

<figure><img src="../../.gitbook/assets/cosmetic-shop.png" alt="Cosmetic Shop window"><figcaption><p>Mobile/web HUD: the Cosmetic Shop with the Skins and Runes tabs, 3D preview of the character and the balance.</p></figcaption></figure>

* **Opening the shop.** Mobile (Android, iOS, mobile web): the **Cosmetics** item (diamond icon) of the HUD menu. PC: system menu, **Shortcuts**, then the **Cosméticos** button. The item only appears when the client has the catalog (`[CosmeticShop] Enable = 1` in the published `morph.pak`).
* **Tabs** Skins and Runes, sorted by recommended, rarity or price. Each card shows the rarity, price and state (owned, in use, coming soon).
* **Try on.** The 3D preview shows the player's own character wearing the skin or standing on the rune before buying.
* **Buy.** The player picks the currency; a confirmation shows the balance after the purchase. Refusals tell the reason: not enough balance, level / reset / master reset / VIP / class requirement, already owned, purchase in progress.
* **Use / Remove.** Owned items can be put on and taken off at any time, per character. Other players see the skin and the rune.

## Commands related

| Command | Who | Effect |
|---|---|---|
| `/cosmetic` | as set in `Command.txt` | Opens the shop panel. |
| `/cosmetic give <name> <kind> <id>` | GM only | Grants a skin (`kind 1`) or rune (`kind 2`) to an online character's account for free. Saved in the database with source "GM". Example: `/cosmetic give player1 2 6`. |
| `/cosmetic info` | as set in `Command.txt` | Shows whether the shop is on and how many players have state loaded. |
| `/reload cosmetic` (or `/reload loja`) | admin | Reloads only `Data/Custom/Cosmetic/`. |

The shipped `Command.txt` line has `GameMaster = 0`, so **every player can type `/cosmetic`** to open the shop. `give` still checks for GM authority in the server code. With `GameMaster = 2` only admins can use the command, and everyone else gets "You do not have permission" instead of the shop.

Admin queries (database):

```sql
-- What an account owns (Kind 1 skin, 2 rune; Source 1 shop, 2 battle pass, 3 GM, 4 event;
-- Currency 0 Zen, 1 WCoinC, 2 WCoinP, 3 GoblinPoint, 4 website wallet, 255 free)
SELECT Kind, Id, Source, Currency, Price, Name, BoughtAt FROM MorpheusCosmeticOwned WHERE AccountID = 'player1';

-- Skin and rune in use per character (0 = none)
SELECT Name, Skin, Rune FROM MorpheusCosmeticActive WHERE Name = 'player1';
```

## Pitfalls

* **Menu item missing.** The client needs `[CosmeticShop] Enable = 1`, a regenerated `morph.pak` and the new `main.exe`, published together.
* **Shop opens but nothing happens / "shop disabled".** Check `CosmeticShopSwitch = 1` on that GameServer, the blue `[Cosmetic] carregado` line, and `HackPacketCheck.txt` row 217 with `*` (red line `HackPacketCheck.txt sem a linha 217 (0xD9): a loja fica MUDA`).
* **Items with the wrong name, or "Coming soon" on everything.** `CosmeticSkin.txt` / `CosmeticRune.txt` differ between the server and `Local\`. Copy the same file to both and regenerate `morph.pak`.
* **Skin or rune does not show.** The model or texture was not published to `data/custom/skin/` or `data/custom/rune/`.
* **`DataServer nao respondeu em N s: loja indisponivel nesta sessao` in the log.** Update the DataServer and start it **before** the GameServers; check the line `tabelas MorpheusCosmeticOwned/Active prontas`.
* Currency 4 (website wallet) needs both `CosmeticShopWalletID` > 0 **and** `4 1 ...` in section 0. Test a purchase before announcing it.
* Never change the `Id` of an item that was already sold: ownership in the database is stored by `Id`.
* `Enable 0` in `CosmeticSkin.txt` / `CosmeticRune.txt` only removes the item from the shop; owners keep it.
* `RuneOnlySafezoneSwitch` only hides the rune outside towns; its bonuses still apply.
* Turn it on in **every** GameServer, GameServerCS included.

## Reload module

* `/reload cosmetic` (or `/reload loja`) re-reads the three files of `Data/Custom/Cosmetic/`. `/reload custom` re-reads them too, together with `CosmeticShopSwitch`, `CosmeticShopWalletID` and `RuneOnlySafezoneSwitch`.
* The client files (`Local\` + `MainInfo.ini`) have no hot reload: regenerate `morph.pak` and [publish the update](../../dashboard/client-hub/publishing-updates.md) with a new version number.

## Related pages

* [GameServerInfo - Custom](../gameserver/custom.md)
* [Commands (Command.txt)](../data/commands.md)
* [Anti-hack (HackPacketCheck.txt)](../data/anti-hack.md)
* [DataServer](../servers/dataserver.md)
* [Limit Breaker](limit-breaker.md)
* [Morpheus Shop](morpheus-shop.md)
* [Publishing updates](../../dashboard/client-hub/publishing-updates.md)
