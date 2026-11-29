The index of a field of the active cache.

```pawn
native cache_get_field_index(const column_name[]);
```

With open.mp names, from the same include:

```pawn
native Cache_GetFieldIndex(const column_name[]);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `const column_name[]` | The name of the field, in any case. |

## Returns

- The field, from `0`.
- `-1` when no cache is active, or the field does not exist.
