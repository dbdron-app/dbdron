<div align="center">

<img src="assets/cover.webp" width="100%" alt="DBDron, a native database client for macOS. MySQL, MariaDB, PostgreSQL, pgvector, SQLite, Redis, Valkey, MongoDB, Qdrant, Cassandra and ScyllaDB.">

<img src="assets/icon.png" width="104" alt="DBDron app icon">

<h1>DBDron: Free Database Client for macOS</h1>

<p><b>Ten databases. One fast, native Mac app.</b><br>
Connect, query and manage MySQL, MariaDB, PostgreSQL (+pgvector), SQLite, Redis, Valkey,<br>
MongoDB, Qdrant, Apache Cassandra and ScyllaDB.</p>

<a href="https://github.com/dbdron-app/dbdron/releases/latest/download/DBDron.dmg"><img src="assets/download.webp" width="420" alt="Download DBDron for macOS, free, for Apple silicon and Intel"></a>

<p><a href="#why-dbdron">Why DBDron</a> &nbsp;·&nbsp; <a href="#supported-databases">Databases</a> &nbsp;·&nbsp; <a href="#install-dbdron-on-your-mac">Install</a> &nbsp;·&nbsp; <a href="#faq">FAQ</a> &nbsp;·&nbsp; <a href="https://github.com/dbdron-app/dbdron/releases">All releases</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/start-dark.webp">
  <img src="assets/start-light.webp" width="100%" alt="The start page of DBDron on macOS with connections to PostgreSQL, MySQL, Redis, MongoDB, Qdrant and Cassandra">
</picture>

</div>

## Why DBDron

One app for MySQL, another for MongoDB, a third for Redis, a browser tab for Qdrant. DBDron puts them in one window that opens fast, stays out of your way and feels like a Mac app, because it is one.

<table>
<tr>
<td width="50%" valign="top">
<h3>⚡ Performance first</h3>
Written in Swift and SwiftUI, not a web page in a window. DBDron speaks the protocol of each database directly, with no Java and no drivers to install. Big tables open page by page. The whole app is a 14 MB download.<br><br>
</td>
<td width="50%" valign="top">
<h3>🔒 Security first</h3>
Your data travels between your server and your Mac, and nowhere else. No account, no cloud. Passwords stay in the macOS Keychain, and any connection can be read-only.<br><br>
</td>
</tr>
<tr>
<td valign="top">
<h3>✨ Light, clean design</h3>
Databases on the left, data on the right, and only the buttons you need. Light and dark mode. If you have used a Mac before, you already know how it works.<br><br>
</td>
<td valign="top">
<h3>🔌 Connects your way</h3>
Directly, through an SSH tunnel, or over SSL/TLS with your own certificates. Works with private keys, the SSH agent and your SSH config file.<br><br>
</td>
</tr>
<tr>
<td valign="top">
<h3>⌨️ A SQL editor that helps</h3>
Autocomplete that knows your tables, columns and aliases. Syntax highlighting. Run everything or only the selected part, then export the result.<br><br>
</td>
<td valign="top">
<h3>💻 Apple silicon and Intel</h3>
One universal download that runs natively on M-series and Intel Macs, from macOS 14 Sonoma up.<br><br>
</td>
</tr>
</table>

## See every change before it happens

Edit values right in the table. Nothing is sent yet: changed cells turn orange, deleted rows turn red. Press **Save Changes** and DBDron shows the exact statements it is going to run. If somebody else changed the same value in the meantime, it tells you.

<table>
<tr>
<td width="50%"><img src="assets/data.webp" alt="Editing a PostgreSQL table in DBDron: changed cells are orange, a deleted row is red"></td>
<td width="50%"><img src="assets/review.webp" alt="DBDron shows the UPDATE and DELETE statements before it saves the changes"></td>
</tr>
</table>

## Write SQL faster

Type `c.` and the columns of `customers` are there, with their types. Autocomplete works in the query editor of every database, from SQL and CQL to MongoDB, Redis and Qdrant.

<img src="assets/sql.webp" width="100%" alt="The SQL editor of DBDron with syntax highlighting and autocomplete for the columns of a table">

## Change the structure without memorizing ALTER TABLE

Add a column, change `varchar(200)` to `varchar(255)`, create an index or a foreign key. DBDron writes the statement, warns you when values would not fit, and waits for your OK.

<img src="assets/structure.webp" width="100%" alt="Columns, indexes and foreign keys of a PostgreSQL table in DBDron">

## Supported databases

| Database | Browse and edit | Query editor | Also in DBDron |
| :-- | :-- | :-- | :-- |
| **MySQL** and **MariaDB** | Tables | SQL | Structure, import, export to CSV, JSON and SQL |
| **PostgreSQL** | Tables and schemas | SQL | Structure, import, export to CSV, JSON and SQL |
| **pgvector** | Vector columns | SQL | *Find Similar*: right-click a row to see the nearest ones |
| **SQLite** | Any database file | SQL | Structure, import, export to CSV, JSON and SQL |
| **Redis** and **Valkey** | Strings, hashes, lists, sets, sorted sets, streams | Commands | Import, export to CSV, JSON and commands |
| **MongoDB** | Documents | Shell-style queries | Indexes, import, export to CSV and JSON |
| **Qdrant** | Points and payloads | REST requests | *Find Similar*, import, export to CSV, JSON and snapshots |
| **Apache Cassandra** and **ScyllaDB** | Tables | CQL | Structure, import, export to CSV, JSON and CQL |

**Moving from another app?** DBDron imports your saved connections from MySQL Workbench, Sequel Ace, Sequel Pro, DBeaver and MongoDB Compass.

## Install DBDron on your Mac

1. **[Download DBDron.dmg](https://github.com/dbdron-app/dbdron/releases/latest/download/DBDron.dmg)** and open it.
2. Drag **DBDron** to **Applications**.
3. Open it and add your first connection.

<!-- Delete this note when the app is notarized by Apple. -->
> [!NOTE]
> **The first time, macOS asks you to confirm.** Open DBDron once, close the message, then go to **System Settings → Privacy & Security** and click **Open Anyway**. You do this only once.

Needs macOS 14 Sonoma or newer.

## FAQ

### What is DBDron?

DBDron is a free, native database client (GUI) for macOS. It connects to MySQL, MariaDB, PostgreSQL with pgvector, SQLite, Redis, Valkey, MongoDB, Qdrant, Apache Cassandra and ScyllaDB, so you can browse, query and edit all of them in one app.

### Is DBDron free?

Yes. You download it and use it. There is no account, no trial and no limit on connections.

### Is DBDron an alternative to TablePlus, Sequel Ace, DBeaver or MongoDB Compass?

Yes, if you work on a Mac and want one native app instead of several. DBDron covers SQL, document, key-value, wide-column and vector databases. It does not run on Windows or Linux.

### Which Mac app works with Qdrant and pgvector?

DBDron works with both. You can browse vectors, filter by payload or column, and use *Find Similar* to see the nearest points or rows.

### Can I connect through an SSH tunnel?

Yes, with a private key, a password, the SSH agent or your SSH config file. DBDron uses the SSH that comes with macOS and never opens your key files itself.

### Does DBDron support SSL/TLS?

Yes. You can require encryption, check the server certificate and use your own CA and client certificates.

### Does it run on Intel Macs?

Yes. The download is a universal app for Apple silicon and Intel, on macOS 14 or newer.

### Can DBDron change my data by accident?

Your edits and deletes wait until you have seen the statements and pressed Save, and a query runs only when you press Run. For servers where nothing may change, turn on *Read-only* for the connection.

## Feedback

DBDron is young and moves fast. Found a bug, or missing something? **[Open an issue](https://github.com/dbdron-app/dbdron/issues)**. If DBDron saves you time, a ⭐ helps other people find it.

## Privacy

**Your databases are none of our business.** Your connections, queries, results and passwords never reach us.

To know if DBDron is useful and worth improving, the app counts installations and the days it is used, anonymously. Once a day it sends two things: a random code made on the first start, and the version of the app. No name, no email, nothing about your Mac or your databases, and nothing that says who you are. The answer can bring a short notice for the start page, like news about a new version.

<sub>The counter runs on Cloudflare Workers. It keeps the random code, the version, and the first and last day it was seen, and forgets codes that were not used for a year. Against fake numbers, a new installation also leaves a scrambled form of its IP address, which is deleted the same night.</sub>

<br>

<div align="center">
<a href="https://github.com/dbdron-app/dbdron/releases/latest/download/DBDron.dmg"><img src="assets/download.webp" width="340" alt="Download DBDron, the free database client for Mac"></a>
<br>
<sub>The names of the databases and other apps belong to their owners. DBDron is not connected with them.</sub>
</div>
