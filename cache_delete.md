Free a saved cache. When it is active, no cache is active after it.

```pawn
native bool:cache_delete(Cache:cache_id);
```

With open.mp names, from the same include:

```pawn
native bool:Cache_Delete(Cache:cache_id);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Cache:cache_id` | The cache. |

## Returns

- `true` when it was freed.
- `false` when it does not exist.
