Close a statement after what was sent before it, and forget its batches.

```pawn
native bool:mysql_stmt_close(Statement:statement);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_CloseStatement(Statement:statement);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Statement:statement` | The statement. |

## Returns

- `true` when it was closed.
- `false` when it does not exist.
