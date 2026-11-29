Run a query and wait for it, after the queries sent before it.

The server stops while it waits, so it suits the tables made at start up. A saved result is the active cache until another one is chosen, and stays until [`cache_delete`](cache_delete).

```pawn
native Cache:mysql_query(MySQL:handle, const query[], bool:use_cache = true);
```

With open.mp names, from the same include:

```pawn
native Cache:MySQL_Query(MySQL:handle, const query[], bool:use_cache = true);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle` | Handle to run it through. |
| `const query[]` | The query. |
| `bool:use_cache = true` | Whether to keep its result. |

## Returns

- The result.
- `MYSQL_INVALID_CACHE` when it failed, or `use_cache` is `false`.
