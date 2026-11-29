Choose the result of the active cache that is read.

```pawn
native bool:cache_set_result(result_index);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_SetResult(result_index);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `result_index` | The result, from `0`. |

## Returns

- `true` when it was chosen.
- `false` when no cache is active, or the result does not exist.
