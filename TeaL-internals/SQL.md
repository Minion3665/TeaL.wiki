# SQL

TeaL stores its data in a SQLite database. SQLite avoids users needing to
install a SQL server while still keeping data in a standard and relational
format. It achieves this by keeping data in a file which is read by SQL clients.

For accessing SQLite, I'm using sqlx: 
