# sqlite

SQLite bridge for Velocodex. Uses the Windows system `winsqlite3.dll`.

## Requirements

- Windows x64 (Windows 10/11, which ships `winsqlite3.dll` in System32)
- Velocodex compiler

## Installation

```toml
[dependencies]
sqlite = "github:ZFOURTYONE2716/velo-sqlite"
```

Or:

```sh
velocodex add sqlite
```

## Usage

```velo
import "pkg:sqlite" as sqlite

let db = sqlite.open("app.db")
if not sqlite.is_open(db):
    panic(sqlite.error(db))

sqlite.exec(db, "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, score INTEGER)")
sqlite.exec(db, "INSERT INTO users (name, score) VALUES ('Ada', 42), ('Lin', 29)")

let rows = sqlite.query(db, "SELECT id, name, score FROM users ORDER BY id")
for row in rows:
    println(row[0] + ": " + row[1] + " = " + row[2])

let one = sqlite.query_one(db, "SELECT name FROM users WHERE score = 29")
println(one[0])

sqlite.close(db)
```

## API

| Function | Description |
|---|---|
| `open(path) -> Db` | Open/create a database file (or `:memory:`) |
| `is_open(db) -> Bool` | True when the handle is valid |
| `exec(db, sql) -> Bool` | Run a statement; returns true on SQLITE_OK |
| `query(db, sql) -> [[Str]]` | Run a query and return rows as strings |
| `query_one(db, sql) -> [Str]` | Return the first row, or an empty array |
| `error(db) -> Str` | Last error message for the connection |
| `close(db) -> Unit` | Close the database |
| `close_err(db) -> Bool` | Close and return true on SQLITE_OK |
| `version() -> Str` | SQLite library version string |

## Notes

- `exec` and `query` handle UTF-8 strings with NUL terminators through `std:bridge`.
- All result cells are returned as strings; NULL cells become `""`.
- The package currently targets Windows x64 through `winsqlite3.dll`.
## Linux

Use the Linux backend module with the same API:

```velo
import "pkg:sqlite/linux" as sqlite
```

It uses the system `libsqlite3.so.0` (Ubuntu/Debian: `libsqlite3-0`, Alpine: `sqlite-libs`) through dynamic ELF FFI. The same functions are available: `open`, `is_open`, `exec`, `query`, `query_one`, `error`, `close`, `close_err`, and `version`.