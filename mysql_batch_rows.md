The rows added to a batch.

```pawn
native mysql_batch_rows(Batch:batch);
```

With open.mp names, from the same include:

```pawn
native MySQL_GetBatchRows(Batch:batch);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Batch:batch` | The batch. |

## Returns

- The number of rows.
- `-1` when the batch does not exist.
