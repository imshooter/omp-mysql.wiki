Forget a transaction without running it.

```pawn
native bool:mysql_transaction_destroy(Transaction:transaction);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_TransactionDestroy(Transaction:transaction);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Transaction:transaction` | The transaction. |

## Returns

- `true` when it was forgotten.
- `false` when it does not exist.
