A failed query calls [OnQueryError](OnQueryError) in the script that sent it, with the error of MySQL, its message, the public of the query and the start of the query. The public of the query is not called.

```pawn
public OnQueryError(errorid, const error[], const callback[], const query[], MySQL:handle) {
    printf("Error %i in %s: %s", errorid, callback, error);

    return 1;
}
```

With `ERROR_CALLBACK`, an option of the connection, the public of a failed query is called too, after `OnQueryError`, with an empty cache. [mysql_errno](mysql_errno) and [cache_get_errno](cache_get_errno) give the error inside it. Code that waits for a public, such as an inline, then always hears back.

[mysql_errno](mysql_errno) and [mysql_error](mysql_error) give the last error of a handle, also of its connection after [mysql_connect](mysql_connect).

## Lost connections

Every connection connects again when it is lost, half a second after the first failure and twice as long after each next one, up to five seconds. A query that runs while it cannot connect fails with the error of the connection.

A connection the server closed while it was idle is noticed before the next query, which runs on a new one.

## Publics that cannot run

A public whose values do not fit in the memory of the script is not called, and a line is logged. `#pragma dynamic` gives a script more. A run time error inside a public of a query is logged with the name of the public.

## Results too large

A result that does not fit in the memory of the server fails with error `2008`.

## Refused queries

A query past `MAX_QUERY_LENGTH`, `MAX_PENDING` or `MAX_QUERIES_PER_SECOND` is not sent, and the native returns `false`. A public that is not in the script, or a format that does not match the values, also makes the native return `false`, and a line is logged.
