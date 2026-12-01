The queries and statements added to a transaction.

```pawn
native mysql_transaction_steps(Transaction:transaction);
```

With open.mp names, from the same include:

```pawn
native MySQL_GetTransactionSteps(Transaction:transaction);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Transaction:transaction` | The transaction. |

## Returns

- The number of them.
- `-1` when the transaction does not exist.
