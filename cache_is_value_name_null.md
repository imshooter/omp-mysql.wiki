Whether a cell of the active cache is NULL, by the name of its field.

```pawn
native bool:cache_is_value_name_null(row_idx, const column_name[], &bool:destination);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_IsValueNameNull(row_idx, const column_name[], &bool:destination);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `const column_name[]` | The name of the field, in any case. |
| `&bool:destination` | Variable for the answer. |

## Returns

- `true` when it was written.
- `false` when no cache is active, or the row or field does not exist.
