Add a row of values to a batch. The values are copied at once.

```pawn
native bool:mysql_batch_add_row(Batch:batch, MYSQL_TAGS:...);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_AddBatchRow(Batch:batch, MYSQL_TAGS:...);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Batch:batch` | The batch. |
| `MYSQL_TAGS:...` | A value for each specifier of its statement. |

## Returns

- `true` when the row was added.
- `false` when the batch does not exist, or the values do not match its statement.
