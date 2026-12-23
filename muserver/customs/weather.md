# Weather and day/night

Dynamic weather per map (rain, thunderstorms, snow, blizzards, sandstorms and fog) on a schedule you define, plus a game clock that moves the sun, the shadows and the day/night cycle.

## What it is

The system has two halves that work together:

| Half | Who | Decides |
|---|---|---|
| **Server** | GameServer, file `Data/Custom/CustomWeatherEffect.txt` | **Which** weather each map has, when, how strong and for how long, and what time it is in the game. The same weather is sent to every player on the map. |
| **Client** | Client data, file `CustomWeatherEffect.txt` in the client custom files | **How** it looks: sun path, night darkness, density of rain and snow, puddles, reflections, lightning, screen tint, which maps show weather at all. See [CustomWeatherEffect (client)](../client/custom-files.md#customweathereffect). |

Players can turn the effects off or lower their quality in the game settings.

### Weather types

| Code | Type | What the player sees |
|---|---|---|
| `0` | Clear | Clear sky. The ground dries, snow on the ground melts. |
| `1` | Rain | Rain, splashes, wet ground getting darker, puddles that grow with time, footprints and ripples when walking through them, character reflections in puddles and water. |
| `2` | Snow | Snowflakes, snow piling up on the ground and on objects, sparkles, footprints in the snow. |
| `3` | Thunderstorm | Heavy rain with lightning bolts, flashes and thunder, darker sky. |
| `4` | Sandstorm | Blowing sand and a sandy screen tint. |
| `5` | Blizzard | Snow with strong wind and fog. |
| `6` | Fog | Dense fog. |

The game clock drives the sun and the moon: shadows turn during the day and maps get darker at night. Under a roof (a bar, a church) the character is sheltered: no rain and no fog veil there.

## Enable it

1. **Server:** keep `Data/Custom/CustomWeatherEffect.txt` in the shared `Data` folder of the GameServer (shipped). Without it, the GameServer falls back to `Data/Weather.ini` (see [Legacy Weather.ini](#legacy-weatherini)).
2. **Client:** keep the client `CustomWeatherEffect.txt` in the client custom files and [publish the update](../../dashboard/client-hub/publishing-updates.md). Without the client profile the client shows **no** weather, no moving sun and no day/night, whatever the server sends.
3. **Player:** the **Weather effects** switch in the game settings is on by default.

There is no `GameServerInfo` switch: the file itself turns the system on.

{% hint style="warning" %}
**Two files with the same name.** `CustomWeatherEffect.txt` exists on the **server** (`MuServer/Data/Custom/`, the schedule described on this page) and in the **client** custom files (an INI profile of the visual look). They have completely different formats. Never copy one over the other.
{% endhint %}

## Server file: Data/Custom/CustomWeatherEffect.txt

A text file with five kinds of lines, in any order. `//`, `;` or `#` start a comment, blank lines are ignored, `end` stops the file. Each GameServer folder reads `..\Data\Custom\CustomWeatherEffect.txt`, so every GameServer in the same MuServer folder shares one schedule; a room installed with its own `Data/` has its own copy.

### Relogio (game clock)

```
Relogio <MinutesPerDay> <StartHour> <Announce>
```

| Field | Meaning | Values |
|---|---|---|
| `MinutesPerDay` | Real minutes per game day | `1440` = the real local time of the server machine. `240` = 6 game days per real day. `0` = clock stopped at `StartHour`. |
| `StartHour` | Game hour when the GameServer starts (ignored with `1440`) | 0-23 |
| `Announce` | `1` = announce each weather change in the chat of the map's players | 0 / 1 (default `1`) |

### Janela (time windows)

```
Janela <map|*> <type> <HH:MM> <HH:MM>
```

The weather type can only be **drawn** on that map between the two times. `*` = every map. A window may cross midnight (`17:00 07:00`). A type with no window on a map can be drawn at any hour. Up to 8 windows per map.

Windows limit the random draws and the chaining (below). They do not limit the fixed schedule (`Agenda`) nor the `/clima` command.

### Agenda (fixed daily schedule)

```
Agenda <map> <HH:MM> <type> <seconds> <strength>
```

Starts that weather on that map at that game time, once per game day, for `seconds`, at `strength` percent. If the GameServer starts or reloads in the middle of the scheduled period, the weather starts with the time that is left. It never replaces weather forced with `/clima`. Up to 8 per map.

### Encadeia (chaining)

```
Encadeia <from> <to> <chance%>
```

When a **randomly drawn** weather ends, it can turn into another one instead of clearing: rain into thunderstorm, snow into blizzard, and so on. Lines are tried in order; the target type must be inside its window at that moment. The chained weather gets a strength close to the previous one and 50-100% of its duration (at least 2 minutes). Up to 16 lines.

If the file has no `Encadeia` line at all, the GameServer uses the five shipped ones (`1 3 25`, `3 1 70`, `1 6 35`, `2 5 20`, `5 2 70`).

### Map rows

```
Map Mode Types DryMin DryMax WeatherMin WeatherMax Chance StrengthMin StrengthMax  // Name
```

| Column | Meaning | Values |
|---|---|---|
| `Map` | Map number | 0 and up |
| `Mode` | `0` = only the `Agenda` lines (no random weather). `1` = random draw among `Types` **and** the `Agenda` lines. `2` = the classic MU random weather (this file's `Agenda`, windows and chaining do not apply to the map). | 0 / 1 / 2 |
| `Types` | Types for the random draw (mode 1), comma separated, **no spaces** | e.g. `2,5`, up to 8 |
| `DryMin` / `DryMax` | Clear-sky time between two weathers | seconds |
| `WeatherMin` / `WeatherMax` | Duration of a drawn weather | seconds |
| `Chance` | Chance that a weather starts each time the dry time ends (otherwise it waits another dry period) | 0-100 |
| `StrengthMin` / `StrengthMax` | Strength of a drawn weather | 0-100 (%) |
| `// Name` | Map name used in the chat announcements | text after `//` |

A map that is not in the file keeps the classic MU random weather.

### Example

Abridged from the shipped file:

```
// 01 | GAME CLOCK
Relogio 1440 8 1

// 02 | TIME WINDOWS   Types: 1 rain | 2 snow | 3 thunderstorm | 4 sand | 5 blizzard | 6 fog
Janela *  6  03:00 08:30      // fog: early morning, on every map
Janela 2  5  17:00 07:00      // Devias: blizzard only at night; snow all day
Janela 8  4  10:00 17:30      // Tarkan: sand in the heat of the day

// 03 | FIXED SCHEDULE   once per game day
Agenda 0  05:00 6 18000 80    // Lorencia: fog
Agenda 0  13:01 4 1740  100   // Lorencia: sand
Agenda 0  18:00 1 7200  80    // Lorencia: rain
Agenda 0  22:00 2 7200  90    // Lorencia: snow

// 04 | CHAINING
Encadeia 1 3 25     // rain can turn into a thunderstorm
Encadeia 3 1 70     // a thunderstorm ends in rain
Encadeia 2 5 20     // snow can turn into a blizzard

// 05 | MAPS
// 	Mapa   Modo  Tipos    SecoMin SecoMax ClimaMin ClimaMax Chance ForcaMin ForcaMax  // Nome
	0      0     1,3,6    300     900     240      600      60      50       100      // Lorencia
	1      2     1        300     900     240      600      35      40       90       // Dungeon
	2      1     2,5      300     900     240      600      60      50       100      // Devias
	8      1     4        300     900     240      600      60      50       100      // Tarkan
end
```

Here Lorencia (mode 0) only follows its fixed schedule, Devias (mode 1) draws snow or blizzard (blizzard only at night), and the Dungeon (mode 2) keeps the classic weather.

## Legacy Weather.ini

`Data/Weather.ini` is only read when `Data/Custom/CustomWeatherEffect.txt` does not exist. It has a clock and a random draw per map, without windows or fixed schedule (the default chaining still applies).

| Section | Key | Default | Meaning |
|---|---|---|---|
| `[Clock]` | `DayMinutes` | `1440` | Real minutes per game day (`1440` = real local time, `0` = stopped). |
| `[Clock]` | `StartHour` | `8` | Starting game hour. |
| `[MapN]` | `Enable` | `0` | `1` = random weather on map N. Maps without a section keep the classic weather. |
| `[MapN]` | `Kinds` | `1` | Types to draw, e.g. `2,3`. |
| `[MapN]` | `Chance` | `35` | % chance each time the dry time ends. |
| `[MapN]` | `MinDuration` / `MaxDuration` | `180` / `600` | Duration in seconds. |
| `[MapN]` | `MinGap` / `MaxGap` | `300` / `1200` | Dry time in seconds. |
| `[MapN]` | `MinIntensity` / `MaxIntensity` | `40` / `90` | Strength in %. |

```
[Clock]
DayMinutes=1440
StartHour=8

[Map2]
; Devias: snow
Enable=1
Kinds=2,3
Chance=40
MinDuration=240
MaxDuration=900
MinGap=300
MaxGap=1200
MinIntensity=40
MaxIntensity=90
```

The type list in the comment at the top of the shipped `Weather.ini` is outdated: the codes are the ones in [Weather types](#weather-types) (`3` = thunderstorm with rain, `5` = blizzard).

## Commands

| Command | Who | What it does |
|---|---|---|
| `/clima <type> [seconds] [strength]` | Admin (`GameMaster 2` in `Command.txt`, index 89) | Forces the weather of the map you are standing on. Types: `limpo`/`clear`, `chuva`/`rain`, `neve`/`snow`, `tempestade`/`storm`/`trovoada`/`thunder`/`raios`, `areia`/`sand`, `nevasca`/`blizzard`, `nevoa`/`neblina`/`fog`, or the number `0`-`6`. Defaults: 300 seconds, strength 70. `limpo` ends the current weather. |
| `/clima lista` | Admin | Shows the game clock and every map with a schedule or active weather: current type, strength, time left, windows and next fixed schedule. |
| `/reload weather` (or `/reload clima`) | Admin | Re-reads `Custom/CustomWeatherEffect.txt` (or `Weather.ini`). Also done by `/reload common`. |

```
/clima chuva 600 90      rain for 10 minutes at 90% on this map
/clima tempestade        thunderstorm, 5 minutes, 70%
/clima limpo             clear sky now
/clima lista
```

Forced weather works on any map, also maps without a schedule, and expires after its time. See also [Commands → /clima](../data/commands.md#clima-weather).

## What the player sees

**Chat announcements.** With `Announce = 1`, players on the map get a notice when the weather changes. The texts are in Portuguese, with the map name from the `// Name` of the map row:

| Notice (as shown) | Meaning |
|---|---|
| `Comeca a chover em Lorencia (80%, 120 min)` | It starts raining in Lorencia (strength, duration). |
| `Comeca a nevar em Devias (...)` | It starts snowing. |
| `Nuvens negras cobrem ...: tempestade (...)` | Dark clouds cover the map: thunderstorm. |
| `Uma tempestade de areia avanca sobre ... (...)` | A sandstorm moves over the map. |
| `Uma nevasca atinge ... (...)` | A blizzard hits the map. |
| `Uma nevoa densa desce sobre ... (...)` | A dense fog comes down. |
| `O ceu abre em ...` | The sky clears. |

**Settings.** In **Settings → Graphics**:

<figure><img src="../../.gitbook/assets/settings-graphics.png" alt="Settings, Graphics tab, with Weather effects and Weather quality"><figcaption><p>Settings → Graphics: Weather effects (on/off) and Weather quality (Low, Medium, High).</p></figcaption></figure>

| Option | Default | Effect |
|---|---|---|
| **Weather effects** (Portuguese UI: *Efeitos climáticos*) | On | Off = no rain, snow, sand, fog, wet ground or reflections, and also no moving sun and no day/night. |
| **Weather quality** (*Qualidade do clima*): Low / Medium / High | High on PC, Medium on Android and iOS, High on the web (Low on weak devices) | **Low**: fewer particles, no reflections, no screen tint. **Medium**: more particles, lighter reflections. **High**: everything the client profile allows. On Android the character reflection only appears on High. |

On PC and in the desktop web version the same options are in the system menu options: the weather line (click its text to switch Low / Medium / High) and, on PC, **Terrain VBO (weather)**. Wet ground, puddles, snow on the ground and reflections need the new terrain; switching weather effects on also switches it on.

The choice is saved per device (Windows registry, app preferences on Android/iOS, browser storage on the web).

**Older clients** that do not have the new weather only show the classic MU rain, for rain and thunderstorm.

## Pitfalls

* **No weather at all, the server log shows the schedule.** The client profile is missing or empty: publish the client `CustomWeatherEffect.txt`. Also check the player did not turn **Weather effects** off.
* **Weather on the server, but not on one map.** The client profile turns weather off by default on 44 maps (dungeons, events, Kalima, Icarus, Kanturu 3, Barracks/Refuge, Illusion Temple, Doppelganger, Imperial Guardian...). Use `WeatherEnabled=1` in a `[MapN]` section of the client profile to allow it, or `WeatherEnabled=0` to block a map.
* **A schedule that never fires.** `Agenda` only works on maps with mode `0` or `1`. On mode `2`, and on maps missing from the file, the map keeps the classic weather.
* **A type that never appears.** Check its `Janela`: outside the window it is never drawn. A window that ends before it starts crosses midnight on purpose.
* **Spaces in `Types`.** `2, 5` ends the list after `2,` and pushes `5` into the next column, shifting every value after it. Write `2,5`.
* **Wrong hours.** With `MinutesPerDay = 1440` the game clock is the **server machine's** local time, not the player's. Use `/clima lista` to see the game time.
* **Mixing files.** The server reads only one schedule: `Custom/CustomWeatherEffect.txt` when it exists, otherwise `Weather.ini`. Editing `Weather.ini` while the table exists changes nothing.
* **"MODO DESENVOLVEDOR" in the chat.** A `Data/PostProcess/` folder next to the client executable overrides the published profile (developer mode). Remove it from the client you distribute.
* **Performance on phones.** Thunderstorms with reflections are the heaviest case. Players on weak phones can choose **Low**.

## Reload

| Change | Apply with |
|---|---|
| Server `Data/Custom/CustomWeatherEffect.txt` or `Data/Weather.ini` | `/reload weather` (or `/reload clima`, `/reload common`, **Reload Common** in [Services and reload](../../dashboard/services-and-reload.md#hot-reload)) |
| Client `CustomWeatherEffect.txt` (visual profile) | Save in [Client Hub → Client settings](../../dashboard/client-hub/client-settings.md), [publish the update](../../dashboard/client-hub/publishing-updates.md), players restart the game |

## Related pages

* [Client custom files → CustomWeatherEffect](../client/custom-files.md#customweathereffect) (visual profile: sun path, night, rain and snow density, puddles, reflections, lightning, screen tint)
* [Commands → /clima](../data/commands.md#clima-weather)
* [Item effects (CEffect)](../client/item-effects.md) (`CMapEX.txt` for fixed ambient rain/snow/leaves on a map)
* [Multiple GameServers](../gameserver/multiple-gameservers.md)
