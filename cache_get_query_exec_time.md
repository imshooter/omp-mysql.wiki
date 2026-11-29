The time the query of the active cache took to run.

```pawn
native cache_get_query_exec_time(E_MYSQL_EXECTIME_UNIT:unit = MICROSECONDS);
```

With open.mp names, from the same include:

```pawn
native Cache_GetQueryExecTime(E_MYSQL_EXECTIME_UNIT:unit = MICROSECONDS);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `E_MYSQL_EXECTIME_UNIT:unit = MICROSECONDS` | `MILLISECONDS` or `MICROSECONDS`. |

## Returns

- The time.
- `-1` when no cache is active.
