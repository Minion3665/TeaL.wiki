# SQL

TeaL stores its data in a [SQLite](https://sqlite.org/index.html) database. SQLite avoids users needing to
install a SQL server while still keeping data in a standard and relational
format. It achieves this by keeping data in a file which is read by SQL clients.

For accessing SQLite, I'm using [SQLx](https://github.com/launchbadge/sqlx). It lets me write queries in SQL while having checks on the level of [ORMs](https://stackoverflow.com/a/1279678/12293760): if I write a query that doesn't run or isn't typed correctly [SQLx will tell me about the error and prevent compilation until I fix it](https://github.com/launchbadge/sqlx#sqlx-is-not-an-orm).

![SQLx refusing to compile a broken query](https://user-images.githubusercontent.com/34243578/212664442-1e28cfdb-3248-407f-98a8-27d4ab8649f0.png)
