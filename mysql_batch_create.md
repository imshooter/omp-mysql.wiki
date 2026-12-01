Start a batch of rows for a statement.

On MariaDB 10.2 or later the rows go to the server as arrays in one command, split to fit `max_allowed_packet`, and on other servers they run one by one. A batch sent in more than one command runs in a transaction of its own, unless one is open already.

```pawn
native Batch:mysql_batch_create(Statement:statement);
```

With open.mp names, from the same include:

```pawn
native Batch:MySQL_CreateBatch(Statement:statement);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Statement:statement` | The statement. |

## Returns

- The batch.
- `MYSQL_INVALID_BATCH` when the statement does not exist.
