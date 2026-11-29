The fields of the active cache.

```pawn
native bool:cache_get_field_count(&destination);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetFieldCount(&destination);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `&destination` | Variable for the number of fields. |

## Returns

- `true` when it was written.
- `false` when no cache is active.
