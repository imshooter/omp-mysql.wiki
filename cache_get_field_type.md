The type of a field of the active cache.

```pawn
native E_MYSQL_FIELD_TYPE:cache_get_field_type(field_index);
```

With open.mp names, from the same include:

```pawn
native E_MYSQL_FIELD_TYPE:Cache_GetFieldType(field_index);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `field_index` | The field, from `0`. |

## Returns

- The type.
- `MYSQL_TYPE_INVALID` when no cache is active, or the field does not exist.
