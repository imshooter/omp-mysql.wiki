Start a transaction, queries and statements that apply all together or not at all.

```pawn
native Transaction:mysql_transaction_create(MySQL:handle);
```

With open.mp names, from the same include:

```pawn
native Transaction:MySQL_CreateTransaction(MySQL:handle);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle` | Handle to run it through. |

## Returns

- The transaction.
- `MYSQL_INVALID_TRANSACTION` when the handle does not exist.
