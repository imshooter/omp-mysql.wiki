The text of the query of the active cache.

```pawn
native bool:cache_get_query_string(destination[], max_len = sizeof (destination));
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetQueryString(destination[], max_len = sizeof (destination));
```

## Parameters

| Parameter | Description |
| --- | --- |
| `destination[]` | Array for the query. |
| `max_len = sizeof (destination)` | Size of the array. |

## Returns

- `true` when it was written.
- `false` when no cache is active.
