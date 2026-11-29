The results of the active cache, one for each statement that ran.

```pawn
native bool:cache_get_result_count(&destination);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_GetResultCount(&destination);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `&destination` | Variable for the number of results. |

## Returns

- `true` when it was written.
- `false` when no cache is active.
