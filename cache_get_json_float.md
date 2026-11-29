Read a value inside a JSON cell of the active cache as a float.

```pawn
native bool:cache_get_json_float(row_idx, const column_name[], const key[], &Float:destination);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetJSONFloat(row_idx, const column_name[], const key[], &Float:destination);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `const column_name[]` | The name of the field. |
| `const key[]` | The key, or `""` for the whole cell. |
| `&Float:destination` | Variable for the value, left as it was when it is not read. |

## Returns

- `true` when it was written.
- `false` when the value is missing, or is no number, bool nor string.
