The value an `AUTO_INCREMENT` column took in the query of the active cache.

```pawn
native cache_insert_id();
```

With open.mp names, from the same include:

```pawn
native Cache_GetInsertID();
```

## Returns

- The value.
- `0` when the query inserted no such value.
- `-1` when no cache is active.
