Read a cell of the active cache as a string, by the name of its field.

A NULL cell reads as `NULL`.

```pawn
native bool:cache_get_value_name(
    row_idx,
    const column_name[],
    destination[],
    max_len = sizeof (destination)
);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetValueName(
    row_idx,
    const column_name[],
    destination[],
    max_len = sizeof (destination)
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `const column_name[]` | The name of the field, in any case. |
| `destination[]` | Array for the value. |
| `max_len = sizeof (destination)` | Size of the array. |

## Returns

- `true` when it was written.
- `false` when no cache is active, or the row or field does not exist.
