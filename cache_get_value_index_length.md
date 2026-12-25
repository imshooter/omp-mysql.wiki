The length of a cell of the active cache as a string, by the index of its field, for an array made to its size.

```pawn
native cache_get_value_index_length(row_idx, column_idx);
```

With open.mp names, from the same include:

```pawn
native Cache_GetValueIndexLength(row_idx, column_idx);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `column_idx` | The field, from `0`. |

## Returns

- The characters of the string, without its end.
- `-1` when no cache is active, the row or field does not exist, or the cell is NULL.
