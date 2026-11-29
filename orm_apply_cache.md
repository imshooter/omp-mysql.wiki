Write a row of the active cache into the variables of an ORM, the key included, by the names of their fields.

```pawn
native bool:orm_apply_cache(ORM:id, row_idx, result_idx = 0);
```

With open.mp names, from the same include:

```pawn
native bool:ORM_ApplyCache(ORM:id, row_idx, result_idx = 0);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `ORM:id` | The ORM. |
| `row_idx` | The row, from `0`. |
| `result_idx = 0` | The result, from `0`. |

## Returns

- `true` when it was written.
- `false` when the ORM does not exist, no cache is active, or the row does not exist.
