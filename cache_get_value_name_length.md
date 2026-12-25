The length of a cell of the active cache as a string, by the name of its field, for an array made to its size.

```pawn
native cache_get_value_name_length(row_idx, const column_name[]);
```

With open.mp names, from the same include:

```pawn
native Cache_GetValueNameLength(row_idx, const column_name[]);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `const column_name[]` | The name of the field, in any case. |

## Returns

- The characters of the string, without its end.
- `-1` when no cache is active, the row or field does not exist, or the cell is NULL.
