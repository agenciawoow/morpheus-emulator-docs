# Database (SQL)

Scripts can read and write the SQL Server database of your server: rankings, custom tables, logs, rewards.

{% hint style="warning" %}
SQL is open to scripts, as in Matrix-style servers: a script can read and change **any table the database login can reach**. Two rules keep this safe:

1. Only install scripts you trust.
2. Give Lua its own SQL Server login **without the `sysadmin` role**, with access only to the game database. This is the real protection; the command filter described below is the second barrier.
{% endhint %}

## Two ways to query

| | Synchronous | Asynchronous |
|---|---|---|
| Functions | `SQLQuery`, `SQLFetch`, `SQLGet...` | `SQLAsyncQuery` + the `OnSQLAsyncResult` event |
| The answer | On the next line of the script | Later, in an event |
| While the database answers | **The game waits** | The game keeps running |
| Use it for | Quick reads when scripts load, small updates | Everything done while players are playing |

{% hint style="warning" %}
A synchronous query pauses the whole GameServer until the database answers. A query that takes 2 seconds freezes every player for 2 seconds. During play, prefer `SQLAsyncQuery`.
{% endhint %}

## Connecting

### Recommended: the `LuaSQL*` keys

Fill the connection in `GameServer/Data/GameServerInfo - Lua.dat`. The password stays out of the script files, and scripts cannot read these keys.

```ini
LuaSQLOdbc = MuOnline
LuaSQLUser = lua_scripts
LuaSQLPass = choose-a-strong-password
```

`LuaSQLOdbc` is the name of an ODBC data source on the server machine, the same kind the other servers use. Then:

```lua
SQLConnect()          -- no arguments: uses the LuaSQL* keys
```

You can even skip that line: `SQLQuery` and `SQLAsyncQuery` connect by themselves with the `LuaSQL*` keys when there is no connection yet.

### With arguments

```lua
SQLConnect("MuOnline", "lua_scripts", "choose-a-strong-password")
```

This works, for scripts that were written this way, but the password is then readable by anyone who can open the script file. Each value has at most 32 characters.

`SQLConnect` returns `1` when connected and `0` when not. The reason goes to the log, never with the password.

## Synchronous functions

| Function | Returns | Description |
|---|---|---|
| `SQLConnect(odbc, user, password)` | 1 / 0 | Opens the connection. With no arguments, uses the `LuaSQL*` keys. |
| `SQLDisconnect()` | 1 | Closes the synchronous connection. |
| `SQLCheck()` | 1 / 0 | `1` when the synchronous connection is open. |
| `SQLQuery(query)` | 1 / 0 | Runs a query. `0` when it fails. Up to 4096 characters. Closes the result of the previous query by itself. |
| `SQLFetch()` | 1 / 0 | Loads the next row of the result. `1` = a row is loaded. `0` = no more rows, or it failed. |
| `SQLGetNumber(column)` | number | The column with that name, as a number (a whole number when the value is whole). |
| `SQLGetSingle(column)` | number | The column with that name, always as a number with decimals. |
| `SQLGetString(column)` | text | The column with that name, as text. Up to 8000 bytes per field. |
| `SQLGetResult(position)` | number | The column at that position, counting from 0, as a number. |
| `SQLClose()` | 1 | Closes the result of the last query. |

Values returned in special cases:

| Case | `SQLGetNumber` | `SQLGetSingle` | `SQLGetString` | `SQLGetResult` |
|---|---|---|---|---|
| Column does not exist | `-1` | `-1.0` | `""` | `0` |
| No row loaded | `0` | `0.0` | `""` | `0` |
| Value is NULL | `0` | `0.0` | `""` | `0` |

### Reading rows

```lua
-- a made-up table: MyEventRanking (Name varchar(10), Points int)
function LoadRanking()
    local ranking = {}

    if SQLQuery("SELECT TOP 10 Name, Points FROM MyEventRanking ORDER BY Points DESC") == 0 then
        LogColor(1, "[Ranking] the query failed")
        return ranking
    end

    while SQLFetch() == 1 do
        ranking[#ranking + 1] = {
            name   = SQLGetString("Name"),
            points = SQLGetNumber("Points"),
        }
    end
    SQLClose()

    return ranking
end

BridgeFunctionAttach("OnReadScript", function()
    local ranking = LoadRanking()
    LogPrint("[Ranking] " .. #ranking .. " rows loaded")
end)
```

### Writing

```lua
function AddPoints(name, points)
    local query = string.format(
        "UPDATE MyEventRanking SET Points = Points + %d WHERE Name = '%s'",
        points, name)
    return SQLQuery(query) == 1
end
```

{% hint style="warning" %}
Never put text typed by a player straight into a query. A name like `x' OR '1'='1` would change the meaning of the query. Character names coming from `GetObjectName` are safe; anything typed in chat or in a command is not. Keep only the characters you expect:

```lua
local function SafeName(text)
    return (string.gsub(text, "[^%w_]", ""))
end
```
{% endhint %}

## Asynchronous queries

| Function | Returns | Description |
|---|---|---|
| `SQLAsyncQuery(label, query, param)` | 1 / 0 | Puts a query in the background queue. The answer arrives in `OnSQLAsyncResult`. |

| Argument | Meaning |
|---|---|
| `label` | A name you choose to recognize the answer. Up to 256 characters. |
| `query` | The SQL text. Up to 2048 characters. |
| `param` | Optional. Any text you want to receive back with the answer, for example who asked. Up to 4096 characters. |

It returns `1` when the query was put in the queue and `0` when it was refused. The queries run one after the other on their own connection, with the same login. When one finishes, the server fires the event:

```lua
OnSQLAsyncResult(resultTable, label, param, result)
```

| Argument | Meaning |
|---|---|
| `resultTable` | The answer, see below. |
| `label`, `param` | The same values given to `SQLAsyncQuery`. |
| `result` | `1` = the query worked. `0` = it failed. |

### What `resultTable` holds

| Query | `resultTable` |
|---|---|
| `SELECT` | A table with the rows: `resultTable[1]`, `resultTable[2]`... Each row is a table indexed by column name: `resultTable[1].Name`. `#resultTable` is the number of rows. |
| `INSERT`, `UPDATE`, `DELETE` | A number: how many rows were affected. |
| Any query that failed | The number `0`, and `result` is `0`. |

For a `SELECT`, the columns of the **first row** can also be read directly: `resultTable.Name` is the same as `resultTable[1].Name`. This is handy for queries that return one row.

* Numeric columns arrive as numbers, all others as text. `NULL` arrives as `0` or `""`.
* Column names are the ones of the query. Give a name to calculated columns: `SELECT COUNT(*) AS Total ...`.
* A `SELECT` with no rows gives an empty table, with `result` = `1`.

### Example

```lua
-- a made-up table: MyEventRanking (Name varchar(10), Points int)

function Top_OnCommand(aIndex, text)
    if CommandGetArgString(text, 0) ~= "/toppoints" then
        return 0
    end

    -- param carries who asked, so the answer goes to the right player
    local param = aIndex .. ";" .. GetObjectName(aIndex)
    SQLAsyncQuery("Top", "SELECT TOP 5 Name, Points FROM MyEventRanking ORDER BY Points DESC", param)
    return 1
end

function Top_OnResult(resultTable, label, param, result)
    if label ~= "Top" then
        return                      -- an answer for another script
    end

    local index, name = string.match(param, "^(%d+);(.*)$")
    local aIndex = tonumber(index)

    -- the player may have left while the database was answering
    if aIndex == nil or GetObjectConnected(aIndex) ~= 3 or GetObjectName(aIndex) ~= name then
        return
    end

    if result ~= 1 or type(resultTable) ~= "table" then
        NoticeSend(aIndex, 1, "The ranking is not available right now.")
        return
    end

    for position, row in ipairs(resultTable) do
        NoticeSend(aIndex, 1, position .. ". " .. row.Name .. " - " .. row.Points)
    end
end

BridgeFunctionAttach("OnCommandManagerDirect", "Top_OnCommand")
BridgeFunctionAttach("OnSQLAsyncResult", "Top_OnResult")
```

Every asynchronous answer of every script arrives in `OnSQLAsyncResult`. Always check the `label` first, and use labels that start with the name of your script.

## Limits and timeouts

| Limit | Value |
|---|---|
| `SQLQuery` text | 4096 characters. A longer query is **refused whole**, never cut. |
| `SQLAsyncQuery` text | 2048 characters, refused whole when longer. |
| `SQLGetString` | 8000 bytes per field. |
| Columns per result | 128. The columns after that are not read. |
| Asynchronous queue | 1000 queries waiting. More are refused (`SQLAsyncQuery` returns `0`). |
| Asynchronous result | 5000 rows or 4 MB. The rest is dropped and a warning goes to the log. |
| Results waiting for delivery | 256 results or 64 MB. At that point the background queries wait for the scripts to receive what is ready, and near 64 MB `SQLAsyncQuery` returns `0` until there is room. |

| Key in `GameServerInfo - Lua.dat` | Default | Range | Meaning |
|---|---|---|---|
| `LuaSQLLoginTimeout` | 5 | 1 to 30 | Seconds to wait for the connection. |
| `LuaSQLQueryTimeout` | 15 | 1 to 120 | Seconds a synchronous query may take. |
| `LuaSQLAsyncQueryTimeout` | 60 | 1 to 600 | Seconds an asynchronous query may take. |

Also:

* The time a script spends waiting for a synchronous query is not counted against `LuaMaxExecMs`. The query timeout applies instead.
* `/reload lua` and a shutdown cancel the asynchronous query that is running and drop the ones still in the queue. Their answers never arrive. Closing the scripts also closes the connections.
* The text of a query is sent to the database in the Windows-1252 code page, whether the script file is saved as UTF-8 or ANSI. The size limits count the text after this conversion.
* Text that comes from the database reaches the script exactly as stored, with no conversion.

## Commands that leave the database

With `LuaSQLAllowSystemCommands = 0` (the default) the server refuses SQL that reaches outside the game database. `SELECT`, `INSERT`, `UPDATE`, `DELETE` and `EXEC` of your stored procedures are free.

Refused:

| Group | Examples |
|---|---|
| Running programs and server settings | `xp_cmdshell` and every `xp_` procedure, `sp_OA...`, `sp_configure`, `RECONFIGURE`, `SHUTDOWN`, `DBCC`, `sp_MSforeach...`, `sp_sqlexec`, `sp_send_dbmail` |
| Reading or writing outside the database | `OPENROWSET`, `OPENDATASOURCE`, `OPENQUERY`, `BULK INSERT`, `bcp` |
| Backups | `BACKUP` and `RESTORE` of a database, log, certificate or key |
| Logins and permissions | `CREATE` / `ALTER` / `DROP LOGIN`, `sp_addlogin`, `sp_password`, `sp_addsrvrolemember`, `ALTER` / `CREATE SERVER ...`, `EXECUTE AS`, `sys.sql_logins`, `syslogins` |
| Server objects | `CREATE` / `ALTER ASSEMBLY`, `CREDENTIAL`, `ENDPOINT`, linked servers (`sp_addlinkedserver`), Agent jobs (`sp_add_job`, `sp_start_job`) |
| SQL built at run time | `EXEC(...)`, `EXECUTE(...)`, `EXEC @variable`, `sp_executesql`, `sp_prepare`, `sp_cursor...` |

The filter is not fooled by upper or lower case, `--` and `/* */` comments, spaces and line breaks, brackets or quotes around names, or accented letters.

### The two kinds of refusal

| Where the forbidden word is | What happens |
|---|---|
| In the command itself | A **script error**. The log shows `BLOQUEADO` with the script and line, and the error counts towards `LuaMaxErrorsPerScript`. |
| Only inside a quoted text of the query (a player name, a chat line) | The query is **not run** and the function returns `0`. The log also shows a `BLOQUEADO` line, but there is no script error: a player typing a strange word cannot disable your script. |

A table or column whose name starts with `xp_` is refused too. Rename it, or turn the filter off.

### Turning the filter off

```ini
LuaSQLAllowSystemCommands = 1
```

With `1` any SQL passes. Do this only if a script you fully trust needs one of the commands above, and only with a database login that cannot harm the machine.

See [GameServerInfo - Lua](../muserver/gameserver/lua.md) for all the keys.
