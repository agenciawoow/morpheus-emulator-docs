# Feature overview

Morpheus Emulator is the complete MU Online base plus more than forty systems that the original game never had, a set of 32 events, clients for six platforms and a control panel that runs everything from a web browser.

This page explains what each part brings to your server. For the full list of systems and the release history, see the [Changelog](CHANGELOG.md).

## The product in numbers

| | |
|---|---|
| 6 platforms | Windows, Android, iPhone and iPad, macOS, web browser and mobile browser |
| 32 events | 14 MU classics and 18 built for Morpheus |
| 91 commands | Player, shop, event and moderation commands |
| 7 in-game languages | English, Portuguese, Spanish, Chinese, Korean, Vietnamese and Thai |
| 7 server programs | Connect, Data, Join, Game, GameServerCS, Relay and Voice |
| 40+ custom systems | Modules that do not exist in the original MU |
| 225 class matchups | Every pair among the 15 classes, simulated by the balance tool |

## One server, every platform

{% embed url="https://www.youtube.com/watch?v=SwxIJgfAIU0" %}
PC and mobile in the same world: the Android client playing alongside the Windows client on the same server.
{% endembed %}

These are not six different games. It is the same server, the same account and the same character. A player on a phone joins the same party as a player on a PC.

| Platform | Highlights |
|---|---|
| Windows | Full client in 32 and 64 bit, with a launcher that updates the game before entry. Modern panels, with MU's classic cursor preserved. |
| Android | The real game on the phone: on-screen joystick, skill ring, touch inventory, every game window, chat, shop, map and warp. Updates itself when opened. |
| iPhone and iPad | Native client on Apple's graphics stack, running at 120 frames per second on the iPhone 17 Pro, even in crowded combat. |
| macOS | The same native client, with its own Mac launcher. |
| Web browser | The game opens in a tab with nothing to install. The cheapest front door there is: players try your server before downloading anything. |
| Mobile browser | The same tab, with Android's touch controls. |

On every platform:

- The client ships in seven languages, switchable inside the game.
- New content arrives automatically when the player opens the game, downloading only what changed.

## Flagship systems

### Offline MU Helper

{% embed url="https://www.youtube.com/watch?v=uH3QRCLKqJ8" %}
MU Helper preview: configuring automatic hunting and keeping the character farming, on every platform.
{% endembed %}

The player closes the game and the character keeps hunting. It is the feature that best retains adult players who cannot leave a PC running. You control the duration, minimum level, experience rate and auto potion and buff delays per account level. See [Server features](muserver/customs/server-features.md).

### Morpheus Shop

The premium in-game store. The player builds the item before buying: level, luck, skill, additional option, excellent, socket and harmony, within the limits you define. They buy exactly what they want, and you control exactly what they are allowed to build. See [Morpheus Shop](muserver/customs/morpheus-shop.md) and the [Morpheus Shop editor](dashboard/editors/morpheus-shop.md).

### Battle Pass

A seasonal pass with a free track and a premium track per level, missions, a 28-day calendar and paid plans. Season name, plans and missions are written per language. See [Battle Pass](muserver/customs/battle-pass.md) and the [Battle Pass editor](dashboard/editors/battle-pass.md).

### Jewel Bank

A jewel bank where players deposit and withdraw jewels, with the jewels rendered in 3D by the game engine. Duplication protection is validated on the server.

### Party voice

Players talk by voice inside the game, on PC, Android and browser, with no Discord and no separate program. The voice server is part of the package, with no third-party service and no external subscription. An indicator shows who is speaking. See [Server features](muserver/customs/server-features.md).

### Discord Rich Presence

The player's character shows up on their Discord profile with your server's name. Every connected player advertises your server to their friend list, at no cost.

### Limit Breaker

A power state the player charges by playing and then activates for a limited time, with an aura around the character and bonuses calculated and validated by the server. See [Limit Breaker](muserver/customs/limit-breaker.md).

### Cosmetic Shop

A shop of skins and runes (a glowing mark on the ground under the character) that change how the character looks, with a 3D preview before buying. Ownership is per account and checked on the server. See [Cosmetic Shop](muserver/customs/cosmetic-shop.md).

### Boss HP Bar and Top 5 Damage

Bosses get their own health bar on screen, a live Top 5 of who is doing the most damage and a victory screen for the participants. Available on PC, mobile and browser. See [Boss HP Bar](muserver/customs/boss-hp-bar.md).

### Weather

Rain, storms, snow, blizzards, sandstorms and fog per map, on a schedule you define, with a game clock, wet ground, puddles and reflections. GMs can force the weather with `/clima`. See [Weather](muserver/customs/weather.md).

### Item effects

Extra visual effects on items, wings and sets on every platform. Players can turn them off in the settings; they are on by default. See [Item effects](muserver/client/item-effects.md).

### Restricted room

Turn any GameServer into a room only for the accounts you list: testers, VIP guests or staff. See [Restricted room](muserver/gameserver/restricted-room.md).

## Morpheus Tournament: the Colosseum

{% embed url="https://www.youtube.com/watch?v=XjHUO5kCdG4" %}
Morpheus Tournament UI preview: bracket, matches, betting, ranking, rules and history tabs.
{% endembed %}

A one-on-one single-elimination tournament that the server runs entirely on its own. It opens registration, draws the bracket, calls the fighters, judges every match, builds the ranking and hands out the prize. The GM does not have to referee anything.

Players follow everything in a dedicated panel opened from the Colosseum NPC. There is no HUD button, so the tournament stays a place in the world rather than one more menu.

**How the competition works**

- Up to 64 fighters per edition.
- Registration costs an item that you define. This gives the slot weight and keeps no-shows out of the bracket.
- Each match is a single sudden-death fight. The server records the winner and the reason: death, opponent no-show, disconnection, life timeout, damage timeout or GM decision.
- Players who are not fighting can watch: the panel teleports spectators to the arena.

**The six tabs**

| Tab | Content |
|---|---|
| Bracket | The tournament tree, from the first match to the final |
| Matches | The current round, who entered and who advanced |
| Betting | Odds, your bets and your balance |
| Ranking | The accumulated standings |
| Rules | The format and what applies to this specific edition |
| History | Previous editions: date, participants, format, the champion and the final rounds |

{% hint style="info" %}
Betting ships **turned off**. When you enable it, odds come from the pools themselves, players follow their own bets by state (all, open, won, lost) with totals and balance, and an opponent no-show still pays out.
{% endhint %}

See [Morpheus Tournament](muserver/events/morpheus-tournament.md).

## PvP balance

In the original MU each class calculates damage with a different constant. Two characters with exactly the same stats hit differently purely because of their class, and there is no fair way to compare them. This is the root of the eternal "that class is broken" complaint.

Morpheus solves it in two parts.

### A single PvP damage formula

When enabled, PvP damage is calculated by one formula, identical for every class, fed by the character's base stats. You control:

| Setting | What it controls |
|---|---|
| Weight of each stat | How much strength, agility, energy, vitality and command contribute. Weight zero means the stat does not count. |
| Rates | Minimum damage, maximum damage, normal hit, skill and pet multipliers |
| Defense | Defense base and how much agility contributes |
| Damage floor | The minimum that always lands, so no matchup becomes a permanent zero |
| Life and shield | Base value and how much vitality adds |
| Damage over time | Controlled separately, along with reflect |
| Per-class rate | A fine adjustment per class on top of the formula |

Per-item rules define how much a specific item adds in PvP and under which conditions: minimum level, excellent, ancient, +380, socket, harmony or luck. Gear matters without deciding the fight on its own.

{% hint style="success" %}
Nothing breaks when it is off. With the master switch off, or if the table has an error, the server falls back to MU's original calculation. The equipment bonus is recalculated only when the player changes an item, logs in or receives a buff, not on every hit.
{% endhint %}

### The balance analysis tool

The tool reads your GameServer configuration, builds the best gear set for each of the 15 classes and simulates all 225 matchups, a thousand fights each, using the server's real formulas. The result is a report that opens in a browser, with the full win-rate matrix, the worst imbalances highlighted and the proposed changes.

It then adjusts nine configuration levers (class-versus-class matrix, per-class multiplier, physical and magical damage divisors, per-class accuracy and mana shield absorption) to bring every matchup into a healthy win-rate band, 45% to 55% by default.

- It runs in analysis mode by default and waits for your confirmation.
- It makes an automatic backup before any change.
- Every value has a ceiling and a floor, and the total change per run is capped.

On a real run, matchups inside the healthy band went from 9% to 82%, and the average deviation from perfect balance dropped from 35.2 to 5.9 points. When a player says their class is weak, you have a report to show.

See [Balance Class](muserver/customs/balance-class.md).

## Automatic assistants

- Hunting helper with automatic potions and return to the spot.
- Automatic alchemist, buffer and warper.
- Automatic reset and PK clearing.
- Automatic reward and shop.
- Offline store and offline attack, which keep working while the player is disconnected.
- [Bot Buffer](muserver/customs/bot-buffer.md) characters that buff players.

## Minigames and extras

| Feature | Description |
|---|---|
| Mining | Five stages with jewel packs as rewards |
| MU Rummy | A card game inside MU |
| [Online Lottery](muserver/customs/online-lottery.md) | Drawn among connected players |
| [Quiz](muserver/customs/quiz.md) | Questions and answers you register |
| Event roulette | Luck-based rewards |

## Server customization

- [Custom Wing](muserver/customs/custom-wing.md), [Custom Jewel](muserver/customs/custom-jewel.md) and [Custom Mix](muserver/customs/custom-mix.md) recipes.
- [Balance Class](muserver/customs/balance-class.md), custom attack and [Combo](muserver/customs/combo.md) for every class.
- [Start Item](muserver/customs/start-item.md) per class.
- [Custom Quest](muserver/customs/custom-quest.md) and [NPC customs](muserver/customs/npc-customs.md): collector NPCs, command NPCs and NPCs that move.
- [Rankings](muserver/customs/ranking.md) and player Top lists.
- [Death Message](muserver/customs/death-message.md), [Custom Move](muserver/customs/custom-move.md), [Buy VIP](muserver/customs/buy-vip.md), [Exchange Coin](muserver/customs/exchange-coin.md) and [Pick](muserver/customs/pick.md).
- Custom description for every command.
- Experience and drop bonus by period with the [Bonus Manager](muserver/events/bonus-manager.md).

## Commands

There are 91 registered commands, each with its own permission and requirements.

| Group | Examples |
|---|---|
| Player | `/move` `/add` `/reset` `/remaster` `/pkclear` `/ware` `/post` `/marry` `/quest` `/make` `/pick` `/helper` `/top` |
| Shop | `/store` `/offstore` `/offattack` |
| Events | `/startbc` `/startds` `/startcc` `/startit` `/starttvt` `/startgvg` `/startquiz` `/startdrop` `/startking` `/startinvasion` `/startarena` |
| Moderation | `/notice` `/gift` `/reward` `/rewardall` `/rename` `/moveall` `/moveguild` `/disablepvp` `/lock` `/killall` `/reload` |

## Events

32 events, each running on a schedule, by GM command or from a single click in the control panel. Rewards and drops are configured event by event, and players see an on-screen announcement when an event starts. See the event list in the [Changelog](CHANGELOG.md#events).

## Rebuilt interface

{% embed url="https://www.youtube.com/watch?v=2So8XQk4BZc" %}
The new NPC system: NPC shops and dialogs as modern panels, the same on PC, mobile and web.
{% endembed %}

{% embed url="https://www.youtube.com/watch?v=7Ek_AiOnG2g" %}
Super Camera 3D on mobile: free camera rotation and zoom with touch controls.
{% endembed %}

{% embed url="https://www.youtube.com/watch?v=RsgiPorKIeM" %}
My Account: the in-game account panel — change password, change PIN, last login and the anti-hack center.
{% endembed %}

- Inventory, guild, party, character, pet and quest rebuilt as new panels, with the same look on all platforms.
- Personal shop, command window and NPC dialogs redesigned.
- Minimap, name plates and status bars unified.
- Character selection screen rebuilt with its own scene.
- Mobile camera with larger controls and an option to hide the interface for screenshots.

## Mobile HUD

The on-screen interface of Android, iPhone and iPad and the mobile browser was extended with:

| Feature | What it does |
|---|---|
| Chat emoji | Players pick an emoji from the chat box on PC (`ChatEmoticon` in the [client settings](muserver/client/client-settings-reference.md)); it travels as a short code such as `:e12:` and is drawn as the emoji in the chat and chat balloons, also on mobile. |
| Floating chat | A translucent chat window on top of the game, which the player can drag, minimize (with an unread counter) and restore. It shows only player chat (general, `/post`, party, guild, whisper, trade); system messages stay as notifications. Off by default; the player turns it on in the chat panel. |
| Attack mode | The Ctrl button opens a choice of three modes: **Monsters** (never hits players), **Target only** (only the player or monster the player tapped) and **Forced** (the classic Ctrl: hits whatever is in range). The choice is saved. |
| Punch button | Attack without a skill: tap a monster to mark it, hold the button to chase it and hit. |
| Invasion and boss widget | Name, time left, monsters alive and boss kills of the running invasions. The player can drag it anywhere; the position is saved. |
| Auto Combo | One button casts the combo rotation. You choose the interval and whether it is for Blade Knights only or every class (`MobileComboIntervalMs` and `MobileComboClassMode` in the [client settings](muserver/client/client-settings-reference.md)). |

## Settings

The in-game settings panel of Android, iPhone and iPad and the mobile browser was redesigned into five tabs, each with a **Restore defaults** button.

<figure><img src=".gitbook/assets/settings-graphics.png" alt="Settings, Graphics tab"><figcaption><p>Graphics: graphics mode, FPS limit, render switches, item effects and weather.</p></figcaption></figure>

| Tab | Contents |
|---|---|
| Graphics | Graphics mode (Quality, Performance, Extreme); FPS limit (60, 90, 120 or unlimited; fewer frames save battery); switches for effects, equipment, terrain, objects, **Item effects** (on by default) and **Weather effects**; weather quality (low, medium, high). |
| Game | Auto attack, Auto Ctrl and auto potion; game language; whisper sound and the swipe hint. |
| Audio | Music and sound effects volume (0 to 10, shown in percent), mute; changes apply immediately. |
| Interface | Hide the HUD, hide chat notifications, show item names on the ground; text size (four sizes); performance indicator with FPS, ping, connection and battery. |
| Joystick | Fixed mode, custom joystick, and its size and horizontal and vertical position. |

<figure><img src=".gitbook/assets/settings-game.png" alt="Settings, Game tab"><figcaption><p>Game: combat helpers, language and general options.</p></figcaption></figure>

<figure><img src=".gitbook/assets/settings-audio.png" alt="Settings, Audio tab"><figcaption><p>Audio: music and sound effects volume.</p></figcaption></figure>

<figure><img src=".gitbook/assets/settings-interface.png" alt="Settings, Interface tab"><figcaption><p>Interface: HUD, text size and performance indicator.</p></figcaption></figure>

<figure><img src=".gitbook/assets/settings-joystick.png" alt="Settings, Joystick tab"><figcaption><p>Joystick: fixed or custom joystick, size and position.</p></figcaption></figure>

## Multilingual server

Every player receives server notices and messages in their own language and can switch language inside the game without logging out. Translations ship inside the client package, so text and game versions always match.

## The emulator underneath

| Area | Included |
|---|---|
| Progression | Three evolutions per class, Master Level with the full skill tree, Reset and Master Reset, Gens, quests including Quest World |
| Items | Excellent, Ancient, Sockets, Jewel of Harmony, +380, full Chaos Machine, item bags, lucky items |
| Companions | Wings of every generation, pets, Muun, mercenaries, mounts, Pentagram, Dark Spirit and raven, earrings and nation flags |
| Monster AI | Group, patrol, conditional and state-based behaviour for real bosses, packs and ambushes |
| Social | Guilds with alliances and search, party with search and password, marriage, friends and mail |
| Combat | PK system, open PvP fields, duels with spectators, skill combos |
| Economy | NPC, personal and offline shops, Cash Shop, Morpheus Shop, tiered VIP, custom currencies, PC Point, vault, safe trade |
| Anti-cheat | Packet, skill and speed checks, chat and name filters, GM blocking, server-side duplication protection, hardened network protocol |

## Control panel

You run the entire server from a web browser, from anywhere:

- Start, stop and restart each server; watch CPU, memory, disk and online services.
- Hot reload items, monsters, shop, server list and customs without taking the server down.
- Edit any configuration file in the browser, saved in the exact format MU expects, with overwrite protection and an automatic copy of the previous version.
- Back up a service folder, compare it with the live files and restore only the files you choose.
- Visual editors for the [Morpheus Shop](dashboard/editors/morpheus-shop.md), [Cash Shop](dashboard/editors/cash-shop.md), [Battle Pass](dashboard/editors/battle-pass.md), [EventItemBag](dashboard/editors/event-item-bag.md), [NPC shops](dashboard/editors/npc-shop.md) and [spawn spots](dashboard/editors/spot.md).
- The [Client Hub](dashboard/client-hub/README.md) to change what players see (server list, game texts, items, client settings, game panels) and publish it with one button.
- Per-service server logs readable from the browser.
- Two-factor sign-in and a tamper-evident activity log.

See the [Control panel guide](dashboard/README.md).
