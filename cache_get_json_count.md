The members of an object or the items of an array inside a JSON cell of the active cache.

```pawn
native cache_get_json_count(row_idx, const column_name[], const key[] = "");
```

With open.mp names, from the same include:

```pawn
native Cache_GetJSONCount(row_idx, const column_name[], const key[] = "");
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `const column_name[]` | The name of the field. |
| `const key[] = ""` | The key, or `""` for the whole cell. |

## Returns

- The number of members or items.
- `0` when the value is no object nor array, or it is missing.
