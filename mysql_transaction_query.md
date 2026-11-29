Run a transaction and wait for it, as [`mysql_query`](mysql_query) does, and forget it.

```pawn
native Cache:mysql_transaction_query(Transaction:transaction, bool:use_cache = true);
```

With open.mp names, from the same include:

```pawn
native Cache:MySQL_TransactionQuery(Transaction:transaction, bool:use_cache = true);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Transaction:transaction` | The transaction. |
| `bool:use_cache = true` | Whether to keep its result. |

## Returns

- The result.
- `MYSQL_INVALID_CACHE` when it failed, or `use_cache` is `false`.
