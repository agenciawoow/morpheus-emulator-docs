# Item effects (CEffect)

Extra visual effects drawn by the client: glow, chrome and animated layers on item and wing meshes, lights and sparks attached to set pieces, effects on map objects, items that play their own animation, wings that ignore the map lighting and terrain tricks per map. Everything here is visual only: the server does not know about it.

## What it is

The effects come in families. Each family has its own file in the client data and, except the first one, its own switch.

| Family | File | What the player sees | Switch (`[RenderMesh]`) |
|---|---|---|---|
| Mesh layers on items and wings | `CEffectRenderMesh.txt` | A mesh of the item glows, turns chrome, changes color or gets a moving texture (lightning running on wings, a gold shine on a coin). | none, always read |
| Set effects | `CSetEffect.txt` | Lights, halos, flares and sparks attached to a bone of the character (head, chest, waist, hands) while a listed set piece is equipped. | `CSetEffect` |
| Map object layers | `CMapRenderMesh.txt` | Glow or chrome on objects of a map (rocks, signs, statues). | `CMapRenderMesh` |
| Map object effects | `CMapEffect.txt` | Lights, sparks or skill effects attached to objects of a map. | `CMapEffect` |
| Animated items | `CAnimationItem.txt` | The item plays its own model animation (axe blades open and close, bow arms flex, wings stop flapping when walking). | `CAnimationItem` |
| Bright wings | none (key only) | Wings keep their full brightness instead of following the map lighting. | `CWingBright` |
| Terrain extensions | `CMapEX.txt` | Per map: no ground drawn, a fixed or scrolling background under the map, a see-through tile, extra rain / snow / leaves / sparks. | `CMapEX` |

`CEffectRenderMesh.txt` rows go to the same list as [CustomItemRenderMesh](custom-files.md#customitemrendermesh). Its columns are documented in [Client custom files → CEffectRenderMesh](custom-files.md#ceffectrendermesh) and are only summarised here.

### The player option

Players can switch the effects off in **Settings → Graphics → Item effects (CEffect)** (Portuguese UI: *Efeitos de item*). On PC and in the desktop web version the same switch is in the system menu options, as **Item effects**.

<figure><img src="../../.gitbook/assets/settings-graphics.png" alt="Settings, Graphics tab, with the Item effects and Weather effects switches"><figcaption><p>Settings → Graphics: the Item effects (CEffect) switch, next to the weather switches.</p></figcaption></figure>

* **On by default** since 21/12/2026, on PC, Android, iOS and web. **Restore defaults** in the Graphics tab turns it back on.
* The choice is saved per device: Windows registry (value `RenderMesh`), the app preferences on Android/iOS, the browser storage on the web. A player who turned it off keeps it off after updates.
* Turning it off removes the mesh layers (also the ones from `CustomItemRenderMesh.txt` and `CustomRenderEffect.txt`), the set effects, the map object layers and effects, the item animations and the bright wings. Items are drawn normally.
* `CMapEX.txt` does **not** depend on this option: a map without ground stays without ground.

## Enable it

1. In the client settings file used by GetMainInfo (`MainInfo.ini`), add the `[RenderMesh]` section **at the end of the file** (new sections always go at the end) and switch on the families you use. A missing key counts as `0` (family off, its file is not packed):

   ```
   [RenderMesh]
   ;====================================================================================================
   ; RenderMesh modules
   ;====================================================================================================
   CSetEffect = 1
   CMapRenderMesh = 1
   CMapEffect = 1
   CAnimationItem = 1
   CMapEX = 1
   CWingBright = 1
   ```

2. Edit the files in the `Local` folder of GetMainInfo (`MuServer/Tools/MainInfo/Local/`).
3. Regenerate `morph.pak` and [publish the update to players](../../dashboard/client-hub/publishing-updates.md). Players see the change after restarting the game.

| Where you edit | What |
|---|---|
| [Client Hub → Client settings](../../dashboard/client-hub/client-settings.md), **Custom loaders** tab, **Renders** category | `CEffectRenderMesh.txt` |
| GetMainInfo folder (`MuServer/Tools/MainInfo/`) | `MainInfo.ini` section `[RenderMesh]`, and `Local/CSetEffect.txt`, `CMapRenderMesh.txt`, `CMapEffect.txt`, `CAnimationItem.txt`, `CMapEX.txt` (not in the Client Hub editor yet) |

{% hint style="warning" %}
**Client and `morph.pak` are one delivery.** These effects are stored in `morph.pak` (entries +038 to +043). Generate the pak with the Encoder / GetMainInfo that came with the same client build, and publish the new `main.exe` and the new `morph.pak` together. A pak made by another Encoder build can crash the client. A pak generated before these effects existed simply gives the new client no effects.
{% endhint %}

## Files & syntax

All files use the usual client table format (see "Files & syntax" in [Client custom files](custom-files.md)): `//` comments, columns separated by spaces or tabs, text in double quotes, list ends with `end`. Up to 5000 rows per file.

Common to all files:

* **Items** are given as two columns `Type Index` (item group 0-15 and index inside the group).
* **Colors** are floats: `1.0` = full color, values up to `2.55` are brighter than normal.
* **Effect textures** (`EffectCode`): `32002` light, `32131` flare, `32048` spark, `32140` magic, `32134` lightning.
* `-` in a numeric column counts as `0`.

### CEffectRenderMesh.txt

One row per mesh layer of an item: `Type Index Red Green Blue Group RenderEffect EffectType TimeEffectType TextureID TimeTextureID LevelGlow`. Several rows can target the same item and the same mesh. Full column reference: [CEffectRenderMesh](custom-files.md#ceffectrendermesh).

The shipped file: gold glow on the coins and jewels, and lightning running along the Wings of Dragon:

```
// Gold Coin
// Type  Index 	Red	  Green  Blue   Group  RenderEffect  EffectType  TimeEffectType  TextureID  TimeTextureID  LevelGlow  Comment
   13	 168	1.0	  1.0	 1.0	0	   2	         -1	         1.0		     -1	        -1	           0          // render coin
   13	 168	1.27  0.90	 0.20   0	   70	         -1	         1.0		     -1	        -1	           0          // effect glow Gold

// --- Wings of Dragon (12 5): mesh 0 = body, mesh 1 = "_R" glow copy (same geometry)
   12	 5	1.0	  1.0	 1.0	0	   2	         -1	         1.0		     -1	        -1	           1          // body
   12	 5	0.50  0.75	 1.50	1	   66	          0	         3.0		  32134	         5.0	           0          // blue lightning running on the wings, flickering
   12	 5	0.30  0.55	 1.40	1	   66	          2	         2.0		  32054	        -1	           0          // blue lightning in the opposite direction
end
```

The first row of an item (`RenderEffect 2`) draws the mesh normally; the next rows add layers on top. `70` = chrome with glow, `66` = additive (bright) layer.

### CSetEffect.txt

Sprites and particles attached to a bone of the character, shown while the listed piece is equipped. Each piece works on its own: a row on the armor shows with the armor, even without the rest of the set.

| # | Column | Meaning | Values |
|---|---|---|---|
| 1-2 | Type, Index | Set piece | `7` helm, `8` armor, `9` pants, `10` gloves, `11` boots; index of the set |
| 3 | EffectIndex | Kind of effect | `0` = sprite (light, drawn every frame), `1` = particle (sparks that spawn and move) |
| 4 | EffectCode | Texture | see the list above |
| 5 | EffectValue | Bone of the character skeleton | `20` head, `35` chest, `2` waist, `28` / `37` hands |
| 6-8 | X, Y, Z | Offset from the bone | float |
| 9-11 | ColorR, ColorG, ColorB | Color | 0.0-2.55 |
| 12 | EffectSize | Size (sprite: `1.0` = 64 units) | > 0 |
| 13 | EffectType | Particle sub-type | number, `-` = 0 |
| 14 | EffectSide | Sprite rotation | number, `-` = 0 |

Rows with a bone out of range, an `EffectIndex` other than 0 or 1, or a size of 0 or less are dropped by the client.

```
// Type  Index  EffectIndex  EffectCode  EffectValue   X      Y      Z     ColorR  ColorG  ColorB  EffectSize  EffectType  EffectSide
   7     28     0            32002       20            0.0    0.0    0.0   0.40    0.70    1.60    2.0         -           -        // helm: blue halo on the head
   8     28     0            32002       35            0.0    0.0    0.0   0.40    0.70    1.60    2.8         -           -        // armor: blue glow on the chest
   8     28     1            32048       35            0.0    0.0    0.0   0.60    0.90    1.60    1.0         0           -        // armor: sparks from the chest
   10    28     1            32048       28            0.0    0.0    0.0   0.60    0.90    1.60    1.0         0           -        // gloves: sparks on the left hand
   10    28     1            32048       37            0.0    0.0    0.0   0.60    0.90    1.60    1.0         0           -        // gloves: sparks on the right hand
   9     28     0            32131       2             0.0    0.0    0.0   0.40    0.70    1.60    1.8         -           -        // pants: flare at the waist
end
```

{% hint style="info" %}
The shipped `CSetEffect.txt` uses large sizes on purpose (it was made for testing). Reduce `EffectSize` before going live.
{% endhint %}

### CMapRenderMesh.txt

Extra layers on the meshes of map objects.

| # | Column | Meaning | Values |
|---|---|---|---|
| 1 | Map | Map number | e.g. `2` = Devias |
| 2 | Object | Object type: file `ObjectNN.bmd` of the map is type `NN - 1` | number |
| 3 | Index | Mesh inside the object model | `0` = first mesh |
| 4 | Type | Render mode | `2` = solid texture, `66` = additive (glow), `70` = chrome with glow |
| 5-7 | ColorR, ColorG, ColorB | Color | 0.0-2.55 (above 1 = stronger) |
| 8 | Effect | Texture animation | `0` = still, `1` = scrolls vertically, `2` / `3` = animated 4x4 sheet (uses the mesh's own texture) |
| 9 | Hide | Hide the normal object | `1` = only the layers are drawn (no body, no shadow); `0` = layers on top of the object |

With the player option off, the objects are drawn normally (also those with `Hide 1`).

```
//      Map      Object      Index      Type      ColorR      ColorG      ColorB      Effect      Hide
// --- Devias: snow rocks (type 73) with a scrolling blue glow; signs (type 58) with blue chrome
        2        73          0          66        0.30        0.60        1.40        1           0
        2        58          0          70        0.40        0.70        1.30        0           0
        2        58          1          70        0.40        0.70        1.30        0           0
end
```

### CMapEffect.txt

Sprites, particles and skill effects attached to map objects. `Map` and `Object` as in `CMapRenderMesh.txt`.

| # | Column | Meaning | Values |
|---|---|---|---|
| 1 | Map | Map number | number |
| 2 | Object | Object type | number |
| 3 | Index | Kind of effect | `0` = sprite (light, every frame), `1` = particle (50% chance per game tick), `2` = skill effect (chance `EffectSize`/1024 per tick) |
| 4 | EffectCode | Texture or effect | see the list above |
| 5 | EffectValue | Where on the object | bone number (`0` and up), `-1` = center of the model, `-2-n` = center of mesh `n` |
| 6-8 | ColorR, ColorG, ColorB | Color | 0.0-2.55 |
| 9 | EffectSize | Sprite size (`1.0` = 64 units), or chance of the skill effect | float |
| 10 | EffectType | Sub-type | number, `-` = 0 |
| 11 | Hide | `1` = hide the object body | 0 / 1 |

Particles follow the scale of the object. Per frame the client draws at most 256 sprites, 48 particles and 4 skill effects from this file.

```
//      Map      Object     Index      EffectCode      EffectValue      ColorR      ColorG      ColorB      EffectSize      EffectType      Hide
// --- Devias: signs (type 58) with a big blue light and sparks; snow rocks (type 73) with a flare
        2        58         0          32002          -1                0.40        0.70        1.60        2.5             -               0
        2        58         1          32048          -1                0.60        0.90        1.60        1.0             0               0
        2        73         0          32131           0                0.40        0.70        1.60        1.5             -               0
end
```

### CAnimationItem.txt

Items that play their own model animation (action 0 of the `.bmd`).

| # | Column | Meaning | Values |
|---|---|---|---|
| 1-2 | Type, Index | Item | group and index |
| 3 | AnimationIndex | Mode | `0` = item: always animates; `1` = bow: also animates while held (the game does not animate bows in hand by itself); `2` = wing: always animates (already the game default); `3` = wing V2: animates only while the character stands still (walking or attacking freezes it) |

The movement is the one inside the model: only models that have an animation can move. Default models with one: maces `2 2` and `2 6`, staffs `5 6` and `5 7`, bows `4 0` to `4 6` (swords already animate). Listed items also animate on the character's back in town.

```
//      Type            Index           AnimationIndex
        2               6               0       // Chaos Dragon Axe: blades open and close
        2               2               0
        5               7               0       // Chaos Lightning Staff: the stones move
        5               6               0
        4               1               1       // Bow: arms flex, also in hand
        4               0               1
        12              3               3       // wing stops flapping while walking
end
```

### CWingBright

No file: the key `CWingBright = 1` in `[RenderMesh]` makes wings ignore the map lighting, so they look equally bright in dark maps. Only with the player option on.

### CMapEX.txt

Terrain extensions per map. Works even with the player option off.

| # | Column | Meaning | Values |
|---|---|---|---|
| 1 | Map | Map number (Devias = `2`, folder `World3`) | number |
| 2 | TerrainHeightv2 | `1` = 24-bit terrain height (the "red" `TerrainHeight.OZB`), like the `#Ext` column of [CustomWorld](custom-files.md#customworld) | 0 / 1 |
| 3 | TerrainNoGround | `1` = the ground is not drawn (like Icarus); collision and height still work | 0 / 1 |
| 4 | TerrainAlpha | `1` = tile `TileName` uses `Effect\CEffect_AlphaTile.tga` (a hole in the ground) | 0 / 1 |
| 5 | TileName | Tile for `TerrainAlpha`: `TileGrass01`, `TileGrass02`, `TileGround01`..`03`, `TileWater01`, `TileWood01`, `TileRock01`..`05`, `TileRock07`, `ExtTile01`..`35`, `AlphaTile01`, `TileGrass01_TGA`..`03_TGA` | text, `""` or `-` = none |
| 6 | TerrainBackGround | `1` = fixed texture under the map, `2` = scrolling with time (like the red Icarus) | 0 / 1 / 2 |
| 7 | BackGroundName | Background texture, relative to `Data\` (`.ozj` = `.jpg`) | text, `""` or `-` = none |
| 8 | TerrainEffect | Extra ambient effect: `1` rain, `2` snow, `3` green leaves, `4` pink leaves, `5` sparks | `0` = only the map's own effect |

```
//  Map   TerrainHeightv2   TerrainNoGround   TerrainAlpha   TileName        TerrainBackGround   BackGroundName                   TerrainEffect
// --- Example: Devias without ground, scrolling clouds below, green leaves. Uncomment to test:
//  2     0                 1                 0              ""              2                   "Effect\CEffect_Backgr01.ozj"    3
// --- Kardamahal Underground Temple: ExtTile01 see-through
    143   0                 0                 1              "ExtTile01"     0                   ""                               0
end
```

`TerrainEffect` is a fixed ambient effect of the map. For rain, snow and storms that come and go on a schedule, use [Weather](../customs/weather.md).

## Pitfalls

* **Nothing changed in game.** Check, in this order: the `[RenderMesh]` key of the family is `1`; `morph.pak` was regenerated and published; the player restarted the game; the player did not switch **Item effects** off; the client and the pak come from the same build.
* **Keys outside `[RenderMesh]`.** A key placed under another section is ignored and counts as `0`. Add new sections at the end of `MainInfo.ini`: a header inserted in the middle "captures" the keys below it.
* **`CEffectRenderMesh.txt` has no switch**: it is always packed. To remove its effects, delete its rows.
* **Effects far away.** Beyond a certain distance from the camera (mostly with the camera zoomed out) items are drawn without their layers, to save frames.
* **Map object numbers.** `Object` is the object type, which is the number of the `ObjectNN.bmd` file **minus 1**. A wrong number simply shows nothing.
* **`Hide 1` hides the whole object body**, not only one mesh: only the layers (and, in `CMapEffect.txt`, the sprites and particles) remain. A `CMapEffect.txt` row with `Hide 1` turns the object into just its light or sparks.
* **Heavy files cost frames**, mostly on phones: many particle rows, `CMapEffect` skill effects and large sprites. Test on a mid-range phone.
* **`CMapEX` is not optional for players.** A map changed by `CMapEX.txt` looks the same with the option off.

## Reload module

No hot reload. Edit the files, regenerate `morph.pak`, [publish the update](../../dashboard/client-hub/publishing-updates.md) and have players restart the game. There is no server-side counterpart and nothing to reload on the GameServer.

## Related pages

* [Client custom files](custom-files.md): [CEffectRenderMesh](custom-files.md#ceffectrendermesh), [CustomItemRenderMesh](custom-files.md#customitemrendermesh), [CustomRenderEffect](custom-files.md#customrendereffect), [CustomImage](custom-files.md#customimage)
* [Client settings reference](client-settings-reference.md)
* [Weather and day/night](../customs/weather.md)
* [Client Hub → Client settings](../../dashboard/client-hub/client-settings.md)
* [Publishing updates](../../dashboard/client-hub/publishing-updates.md)
