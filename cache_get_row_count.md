The rows of the active cache.

```pawn
native bool:cache_get_row_count(&destination);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetRowCount(&destination);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `&destination` | Variable for the number of rows. |

## Returns

- `true` when it was written.
- `false` when no cache is active.
