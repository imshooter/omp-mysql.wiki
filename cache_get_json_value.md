Read a value inside a JSON cell of the active cache as a string. Objects and arrays read as their JSON.

```pawn
native bool:cache_get_json_value(
    row_idx,
    const column_name[],
    const key[],
    destination[],
    max_len = sizeof (destination)
);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetJSONValue(
    row_idx,
    const column_name[],
    const key[],
    destination[],
    max_len = sizeof (destination)
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `row_idx` | The row, from `0`. |
| `const column_name[]` | The name of the field. |
| `const key[]` | The key, or `""` for the whole cell. |
| `destination[]` | Array for the value. |
| `max_len = sizeof (destination)` | Size of the array. |

## Returns

- `true` when it was written.
- `false` when the value is missing or JSON null, and the array is left as it was.
