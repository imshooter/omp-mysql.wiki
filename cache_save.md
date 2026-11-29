Keep the active cache after its public returns.

```pawn
native Cache:cache_save();
```

With open.mp names, from the same include:

```pawn
native Cache:Cache_Save();
```

## Returns

- The saved cache, which [`cache_set_active`](cache_set_active) reads again and [`cache_delete`](cache_delete) frees.
- `MYSQL_INVALID_CACHE` when no cache is active.
