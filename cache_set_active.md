Make a saved cache the active one, until the public that runs returns, or until another is chosen.

```pawn
native bool:cache_set_active(Cache:cache_id);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_SetActive(Cache:cache_id);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Cache:cache_id` | The cache. |

## Returns

- `true` when it is active.
- `false` when it does not exist.
