# Restricted room

Turn one GameServer ("room") into a private room: only the accounts written in a list can enter it. Everyone else is refused at login and when trying to move into it from another room.

## What it does

Typical uses: a test room for your staff, a closed beta, a tournament room for the registered players only, or a room you rent to a guild.

* The check is done by the GameServer, per room. Each GameServer has its own switch, so you can close one room and leave the others open.
* The check runs **at login** and **when a player changes server** into that room (moving to a map hosted by it). Players already inside are not affected by later changes to the list.
* The room still appears in the server list for everyone. A player who is not on the list sees the refusal message when trying to enter.
* There is no exception: GMs and VIP accounts must be on the list too.

## Enable it

| File | Key | Default | Meaning |
|---|---|---|---|
| `GameServer/Data/GameServerInfo - Common.dat` (of the room) | `ServerCheckConnectMember` | `0` | `1` = only the accounts in `ConnectMember.txt` can enter this GameServer. `0` = open room; the list file is not even read. |

1. Open `GameServerInfo - Common.dat` of the room you want to close and add (or change) the line below. The shipped files have it right below `MainChecksum = 0`:

   ```
   MainChecksum = 0
   ServerCheckConnectMember = 1 ; 1 = only the accounts in ..\Data\ConnectMember.txt enter this room
   ```

2. Write the allowed logins in `ConnectMember.txt` (see below).
3. Apply with `/reload common` (or **Reload Common** in [Services and reload](../../dashboard/services-and-reload.md#hot-reload)), or restart the GameServer.

The same `/reload common` also turns the room back to open when you set the key to `0`.

{% hint style="warning" %}
With the switch on and the list **missing, empty or unreadable**, the room is closed to **everybody**. The GameServer writes a red warning in its log. Always create the list before turning the switch on.
{% endhint %}

## Where the list lives

`ConnectMember.txt` is read from the `Data` folder **next to** the GameServer folder (the program looks for `..\Data\ConnectMember.txt`):

```
MuServer/
├── Data/ConnectMember.txt        ← list used by every GameServer of this MuServer folder that has the switch on
├── GameServer/Data/GameServerInfo - Common.dat
└── GameServerCS/Data/GameServerInfo - Common.dat
```

* All GameServers inside the same MuServer folder share this one file (they also share the rest of `Data/`, see [Multiple GameServers](multiple-gameservers.md)). Only the ones with `ServerCheckConnectMember = 1` use it.
* A room installed in its own folder, with its own `Data/` (for example `MuServer/PvPRoom/GameServer` + `MuServer/PvPRoom/Data`), has its own list in its own `Data/ConnectMember.txt`.

## File format

`Data/ConnectMember.txt`, one **login** (account name, not character name) per line:

```
// -----------------------------------------------------------
// Accounts allowed to enter the server
// Only used by rooms with ServerCheckConnectMember = 1 (GameServerInfo - Common.dat).
// One login per line, with or without quotes. Upper/lower case does not matter.
// Missing file or no login at all = nobody enters the room.
// After editing: /reload common (or restart the GameServer).
// -----------------------------------------------------------
 "player1"
 player2      // comment after the name is fine
end
```

| Rule | Detail |
|---|---|
| One login per line | With or without double quotes (`"player1"` or `player1`). Spaces or tabs before the name are fine. |
| Comments | `//` at the start of a line, or after the name. Blank lines are ignored. |
| `end` | Stops the list. Anything below it is ignored. |
| Case | Ignored: `Player1` and `player1` are the same account. |
| Repeated names | Counted once. |
| Encoding | ANSI or UTF-8 (with or without BOM). A file saved as **Unicode (UTF-16)** is refused as a whole: nobody enters. |
| Size | Up to 1 MB. A bigger file closes the room. |

Lines that cannot be a real account are **ignored** and reported in red in the GameServer log with their line number (`linha N: ...`). The rest of the list still works:

| Problem on the line | Why it is ignored |
|---|---|
| Name longer than 10 characters | A MU login has at most 10 characters. |
| Name with a space or a quote inside | No account can have that name. |
| Two words on the same line (`player1 player2`) | One name per line only. |
| Quote that is never closed (`"player1`) | The line is skipped; it never swallows the next line. |
| Control characters | Not a valid login. |

A name with accents or special characters is accepted with a **yellow** warning: it only matches an account that has exactly those characters.

## What the player sees

A player whose account is not on the list gets this message on the login screen:

> **Restricted access: this room is only for authorized accounts.**

The client shows it in Portuguese (*"Acesso restrito: esta sala e somente para contas autorizadas."*) on PC, Android, iOS and web. Clients older than the 22/12/2026 build do not know this refusal code (`0x14`) and show a generic login failure instead.

Players on the list log in normally.

## Server log

| Log line (Portuguese, as written) | Meaning |
|---|---|
| `[ConnectMember] N conta(s) autorizada(s), M linha(s) ignorada(s)` (blue) | List loaded: N accounts allowed, M lines ignored. |
| Same line in red, ending in `sala fechada para todos` | The list loaded with **0** accounts: room closed to everyone. |
| `[ConnectMember] ...ConnectMember.txt ausente: sala fechada para todos` | Switch on, file not found: room closed. |
| `[ConnectMember] arquivo salvo como Unicode (UTF-16)...` | Save the file again as ANSI or UTF-8. |
| `[ConnectMember] linha N: ...` (red) | That line was ignored; the reason follows. |
| `[ConnectMember] conta fora da lista recusada [index](login) ip:...` | Login refused: account not on the list. |
| `[ConnectMember] troca de servidor recusada, conta fora da lista ...` | Server change into this room refused. |

The `[ConnectMember]` load lines only appear on rooms with the switch on.

## Example

A staff test room next to an open main room, in the same MuServer folder:

```
MuServer/GameServer/Data/GameServerInfo - Common.dat     ServerCheckConnectMember = 0   (open)
MuServer/GameServer2/Data/GameServerInfo - Common.dat    ServerCheckConnectMember = 1   (staff only)
MuServer/Data/ConnectMember.txt                          player1, player2
```

After `/reload common` on GameServer2, the log shows `[ConnectMember] 2 conta(s) autorizada(s), 0 linha(s) ignorada(s)`. `player1` and `player2` can enter GameServer2; every other account is refused there and keeps playing on GameServer.

## Pitfalls

* **Switch on + no list = nobody enters**, not even you. Create the list first.
* **Logins, not character names.** The list is checked against the account used on the login screen.
* **Removing a name does not kick the player.** The list is only checked at login and at server change. Disconnect the player (or restart the room) if they must leave now.
* **GMs are not exempt.** Put your own staff accounts in the list.
* **Shared `Data/`.** Rooms in the same MuServer folder read the same `ConnectMember.txt`. To give two closed rooms different lists, they must live in separate folders with their own `Data/`.
* **Map routing.** If `MapServerInfo.dat` sends a map of an open room to the restricted room, players not on the list cannot follow that map change. Keep the maps of the restricted room out of the routes used by open rooms.
* **Notepad "Unicode".** Saving as Unicode (UTF-16) makes the whole file unreadable and closes the room. Use ANSI or UTF-8.
* Test the room with one account on the list and one off it before announcing it.

## Reload

| Change | Apply with |
|---|---|
| `ServerCheckConnectMember` (on or off) | `/reload common`, **Reload Common** in the panel, or restart the GameServer |
| `Data/ConnectMember.txt` | `/reload common` (the list is only read while the switch is `1`) |

## Related pages

* [GameServerInfo - Common](common.md#server-settings) (`ServerLock`, `AccountLevelLock_AL0..3` for VIP-only rooms)
* [Multiple GameServers](multiple-gameservers.md)
* [Castle Siege server](castle-siege-server.md)
* [Commands](../data/commands.md)
* [Services and reload](../../dashboard/services-and-reload.md#hot-reload)
