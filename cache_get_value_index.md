Read a cell of the active cache as a string, by the index of its field.

A NULL cell reads as `NULL`.

```pawn
native bool:cache_get_value_index(
    row_idx,
    column_idx,
    destination[],
    max_len = sizeof (destination)
);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetValueIndex(row_idx, column_idx, destination[], max_len = sizeof (destination));
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `column_idx` | The field, from `0`. |
| `destination[]` | Array for the value. |
| `max_len = sizeof (destination)` | Size of the array. |

## Returns

- `true` when it was written.
- `false` when no cache is active, or the row or field does not exist.
