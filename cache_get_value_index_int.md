Read a cell of the active cache as an integer, by the index of its field.

```pawn
native bool:cache_get_value_index_int(row_idx, column_idx, &destination);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetValueIndexInt(row_idx, column_idx, &destination);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `column_idx` | The field, from `0`. |
| `&destination` | Variable for the value, left as it was when the cell is not read. |

## Returns

- `true` when it was written.
- `false` when no cache is active, the row or field does not exist, or the cell is NULL.
