Send the rows of a batch and wait for them, as [`mysql_query`](mysql_query) does, and forget the batch.

```pawn
native Cache:mysql_batch_query(Batch:batch, bool:use_cache = true);
```

With open.mp names, from the same include:

```pawn
native Cache:MySQL_BatchQuery(Batch:batch, bool:use_cache = true);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Batch:batch` | The batch. |
| `bool:use_cache = true` | Whether to keep its result. |

## Returns

- The result.
- `MYSQL_INVALID_CACHE` when it failed, or `use_cache` is `false`.
