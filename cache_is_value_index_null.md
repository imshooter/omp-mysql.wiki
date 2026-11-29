Whether a cell of the active cache is NULL, by the index of its field.

```pawn
native bool:cache_is_value_index_null(row_idx, column_idx, &bool:destination);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_IsValueIndexNull(row_idx, column_idx, &bool:destination);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `column_idx` | The field, from `0`. |
| `&bool:destination` | Variable for the answer. |

## Returns

- `true` when it was written.
- `false` when no cache is active, or the row or field does not exist.
