# DataServer

## What it does

The DataServer is the only program that reads and writes game data in the SQL database: characters, inventories, warehouses, guilds, rankings, event results and so on. GameServers connect to it; players never do.

It also checks new character names (on creation and on rename) against a list of forbidden words.

## Where it lives

| File | Purpose |
|---|---|
| `DataServer/Data/DataServer.ini` | Database connection and listening port |
| `DataServer/Data/AllowableIpList.txt` | Which machines may connect (your GameServers) |
| `DataServer/Data/BadSyntax.txt` | Words not allowed in character names |

---

## DataServer.ini

INI format, section `[DataServerInfo]`.

| Key | Default | Values | Description |
|---|---|---|---|
| `DataServerPort` | 55960 | 1 to 65535 | TCP port GameServers connect to. Must equal `DataServerPort` in every `GameServerInfo - Common.dat`. |
| `AdvancedLog` | 0 | 0, 1 | `1` = write extra detail about every request to the DataServer log. Use only while troubleshooting; it makes the log grow fast. |
| `DataServerODBC` | (empty) | text | Name of the ODBC data source (DSN) that points to the database. Set up at installation. |

The file also holds the database login. It is created when the server is installed and you should not need to change it.

{% hint style="danger" %}
Never share `DataServer.ini` or post it in a support ticket without removing the database login first.
{% endhint %}

### Example

```ini
[DataServerInfo]
DataServerODBC = MuOnline
DataServerPort = 55960
AdvancedLog = 0
```

### Rules and pitfalls

- `DataServerODBC` is the **data source** name configured in Windows ODBC, not the database name.
- If the DataServer cannot open the database at startup, every GameServer will fail to load characters. Check the DataServer window first when players cannot enter.

### Reload

Restart the DataServer. Restart it only with all GameServers closed, or characters online at that moment may lose their last changes.

---

## Database tables of newer features

Some features need a table or column that older databases do not have. The scripts ship in `MuServer/SQL/Update 03/`. Run each one **once**, by hand, against the database the DataServer uses (the one with `Character` and `MEMB_INFO`); all of them are safe to run again. There is no automatic migration.

| Script | Creates | Used by |
|---|---|---|
| `UP03-offline_resume.sql` | Table `CustomOfflineResume` | Offline attack, offline store and offline helper coming back by themselves after a GameServer crash or restart. See [Server features](../customs/server-features.md). The `HWID` column is added by the DataServer on first use. |
| `UP03-MorpheusBetaMode.sql` | Table `MorpheusBetaMode` | [Beta Mode](#beta-mode-table) |
| `003_memb_stat_online_hours.sql` | Column `MEMB_STAT.OnlineHours` and new versions of the `WZ_CONNECT_MEMB` / `WZ_DISCONNECT_MEMB` procedures | [Play time](#play-time) |

### Beta Mode table

When `BetaModeSwitch = 1` in a GameServer's [`GameServerInfo - Common.dat`](../gameserver/common.md#beta-mode), every time a player enters the world that GameServer tells the DataServer the account and the beta phase (`BetaModeTypeID`). The DataServer keeps **one row per account and phase** in `MorpheusBetaMode`:

| Column | Meaning |
|---|---|
| `AccountID` | The account |
| `BetaModeTypeID` | `1` = Beta 1, `2` = Beta 2 |
| `DateBegin` | First entry in that phase (written once) |
| `DateEnd` | Latest entry in that phase (updated on every entry) |

A player who joined both betas has two rows, so you can tell who was in each one. To list the participants:

```sql
SELECT AccountID, BetaModeTypeID, DateBegin, DateEnd
  FROM MorpheusBetaMode
 ORDER BY BetaModeTypeID, AccountID;
```

{% hint style="warning" %}
Create the table and update the DataServer **before** turning `BetaModeSwitch` on. An older DataServer silently ignores the GameServer's message, and without the table nothing is recorded.
{% endhint %}

### Play time

The total time each account has spent online is kept in `MEMB_STAT.OnlineHours`. Despite the name, the column stores **minutes**. The login procedures add the length of each session when the account disconnects, including sessions cut by a server change.

Players see it as **Time played** (`Xh Ymin`) in the My Account panel, on every platform: the stored total plus the current session. If the column does not exist the panel shows `-` and nothing else changes. The value is accurate to about one minute per session.

---

## AllowableIpList.txt

### What it does

Only machines listed here can connect to the DataServer. Connections from any other IP are refused immediately. This protects your database from outside access.

### Syntax

Section `0`, one quoted IP address per line, closed with `end`:

```
0
"127.0.0.1"
"192.0.2.10"
end
```

### Rules and pitfalls

- If every GameServer runs on the same machine as the DataServer, `"127.0.0.1"` is all you need (this is the shipped setting).
- Add the IP of every other machine that runs a GameServer. Use the address the DataServer sees, normally the private/LAN IP.
- Exact match only. No ranges, no wildcards.
- An empty list blocks every GameServer.

### Reload

Restart the DataServer.

---

## BadSyntax.txt

### What it does

A list of words that cannot appear anywhere in a character name. It is checked when a character is created, when a name is checked, and when a character is renamed. The server already rejects names with invalid characters; this list is for words you want to forbid (offensive words, "GM", "ADMIN", your server's staff tags, and so on).

### Syntax

One quoted word per line, closed with `end`:

```
"GM"
"ADMIN"
"Staff"
end
```

The shipped file has an empty list (only a comment and `end`).

### Rules and pitfalls

- The check is a **substring** match: `"GM"` blocks `GMaster`, `KingGM` and `xGMx`.
- The check is **case sensitive**: `"GM"` does not block `gm` or `Gm`. Add each variant you want to block.
- Names that already exist are not affected.

### Reload

Restart the DataServer.
