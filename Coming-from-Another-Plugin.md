Scripts written with the usual MySQL natives compile and run with `#include <mysql>`, in place of the include they had. The names, signatures, enums, `mysql.ini` keys and the behaviour of the cache, the ORM and `OnQueryError` are the same.

What may differ:

- `POOL_SIZE` is `4` by default, and the connections of the pool open when they first have work.
- `%f` writes a float with as many digits as it needs, and `%.4f` with four decimals.
- [cache_delete](cache_delete) of the active cache makes the one before it active again, as the answer of the public that runs.
- `ERROR_CALLBACK` calls the public of a failed query too, with [mysql_errno](mysql_errno) and [cache_get_errno](cache_get_errno) giving its error.
- [mysql_tquery_file](mysql_tquery_file) and [mysql_query_file](mysql_query_file) split the file at semicolons outside quotes and comments, or at what a `DELIMITER` line sets, and stop at the first query that fails.

What is new: [mysql_tquery_format](mysql_tquery_format) and its siblings, [queries built in pieces](Queries#built-in-pieces), [prepared statements and batches](Prepared-Statements), [transactions](Transactions), [JSON cells](JSON-Cells), [cache_get_row](cache_get_row), [passwords](Passwords), limits, [TLS](TLS) options and the open.mp names of every native.
