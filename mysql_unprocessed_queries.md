The queries of a handle that are waiting or running.

```pawn
native mysql_unprocessed_queries(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

With open.mp names, from the same include:

```pawn
native MySQL_GetUnprocessedQueries(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- The number of queries.
- `-1` when the handle does not exist.
