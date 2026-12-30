# sqlite

The SQLite driver for [Ziro](https://github.com/ziro-language/Ziro). A database is one file, and there is no server to run: right for desktop programs, tools, tests and many websites.

```
zi add sqlite --allow native
```

```zi
import Sqlite.Sqlite;
import Std.Db.Db;

class User {
    public int id = 0;
    public string name = "";
}

fn main(): Result<void> {
    Db db = try Sqlite::open("shop.db");
    try db.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT NOT NULL)");
    string name = "Ada";
    try db.execute("INSERT INTO users (name) VALUES (${name})");
    List<User> users = try (try db.query("SELECT id, name FROM users")).into<User>();
    foreach (users as u) Console::printLine("${u.id} ${u.name}");
    db.close();
    return Ok();
}
```

Values in `${...}` travel apart from the SQL, so they cannot change what a query does. `Db`, transactions and rows come from `Std.Db`, which is the same for every database, and the package `orm` works with it.

`Sqlite::memory()` gives a database that exists only while the program runs, for tests.

## What it needs

The package calls the SQLite library of the system. Windows 10 and 11 have it. Most Linux systems do as well; if not: `sudo apt install libsqlite3-0` on Debian and Ubuntu, `sudo dnf install sqlite-libs` on Fedora. It gets its updates with the system.

## Columns

SQLite itself knows whole numbers, floats, text and bytes. The driver goes by what the table calls the column:

| The column says | In Ziro | In the file |
|---|---|---|
| `INTEGER`, `INT` | `int` | a number |
| `REAL`, `DOUBLE` | `float` | a number |
| `TEXT`, `VARCHAR(50)` | `string` | text |
| `BLOB` | `Bytes` | bytes |
| `BOOLEAN`, `TINYINT(1)` | `bool` | 0 or 1 |
| `DATETIME`, `TIMESTAMP` | `DateTime` | text in UTC: `2026-12-30 09:15:00` |
| `DATE` | `Date` | text: `2026-12-30` |
| `DECIMAL(10,2)`, `NUMERIC` | `decimal` | a number, exact up to 15 digits |

**Prices.** In a `TEXT` column a `decimal` is kept digit for digit, `19.90` included, and fills a `decimal` field again. In a `DECIMAL` column SQLite makes a number of it: it can sort and add then, but keeps only the first 15 digits, and `19.90` comes back as `19.9`. Either way `SUM(price)` counts in floats. For a sum that is exact, add in Ziro, or let SQL round and give text: `CAST(ROUND(SUM(price), 2) AS TEXT)`.

**Keys.** `id INTEGER PRIMARY KEY`, with exactly these words, is a number SQLite counts by itself. `INT PRIMARY KEY` is not: rows get no key.

## Reading and writing at the same time

`Sqlite::open` turns on what SQLite leaves off for old programs' sake:

- **WAL:** readers and a writer do not wait for each other. For it, `shop.db-wal` and `shop.db-shm` lie beside the database until `db.close()`. They belong to it, also after a crash, so copy the three together. To copy a database that is in use: `db.execute("VACUUM INTO 'copy.db'")`.
- **Foreign keys** are checked.

One connection writes at a time. The tasks of your program take turns by themselves. When another program is writing, a write waits up to 5 seconds and is then an `Err`.

- Many changes belong in one `db.transaction`. Each change outside of one waits until the disk has it, which takes far longer than the change itself.
- Inside `db.transaction(fn(tx) { ... })` write through `tx`. Writing through `db` would wait for the transaction that it is in, and is an `Err` after 5 seconds.
- A time limit for a request takes effect once SQLite has given back the query it is at.

## Errors

A `DbError` has SQLite's [result code](https://sqlite.org/rescode.html) in `code`. Its `state` is `23000` when a row breaks a rule of the table, such as `UNIQUE`, as with MySQL.

## Permissions

It asks for `native`, since it calls a library written in C.

## Licence

Apache 2.0, see [LICENSE](LICENSE). SQLite itself is in the public domain.
