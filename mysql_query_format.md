Format a query, run it and wait for it, after the queries sent before it.

```pawn
native Cache:mysql_query_format(MySQL:handle, const query[], bool:use_cache, MYSQL_TAGS:...);
```

With open.mp names, from the same include:

```pawn
native Cache:MySQL_Query(MySQL:handle, const query[], bool:use_cache, MYSQL_TAGS:...);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle` | Handle to run it through. |
| `const query[]` | The query, formatted with the values after it, or taken as it is without any. |
| `bool:use_cache` | Whether to keep its result. |
| `MYSQL_TAGS:...` | The values of the query. |

## Returns

- The result.
- `MYSQL_INVALID_CACHE` when it failed, or `use_cache` is `false`.
