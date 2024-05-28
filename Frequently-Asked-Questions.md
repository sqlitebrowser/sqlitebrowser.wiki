We haven't compiled much of a FAQ yet, but please feel welcome to contribute it in this wiki page.

Meanwhile, taking a look at the list of answered questions in [issues](https://github.com/sqlitebrowser/sqlitebrowser/issues?q=is%3Aclosed+is%3Aissue+label%3Aquestion) or [discussions](https://github.com/sqlitebrowser/sqlitebrowser/discussions/categories/q-a?discussions_q=is%3Aopen+category%3AQ%26A+is%3Aanswered) could solve your doubt. Otherwise, you could ask a [new question](https://github.com/sqlitebrowser/sqlitebrowser/discussions/new?category=q-a) to our community.

# How do I copy/duplicate a table and its contents?
Paste the following into the "Execute SQL" tab, changing Destination and Source to match the relevant tables.

`INSERT INTO Destination SELECT * FROM Source;`

# How do I load a .db file that lives in a WSL - ubuntu network path (e.g. \\wsl$\Ubuntu\home\<my wsl username>\mysqlite3.db)
Please edit a solution to this question here.

