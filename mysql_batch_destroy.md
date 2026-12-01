Forget a batch without sending it.

```pawn
native bool:mysql_batch_destroy(Batch:batch);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_DestroyBatch(Batch:batch);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Batch:batch` | The batch. |

## Returns

- `true` when it was forgotten.
- `false` when it does not exist.
