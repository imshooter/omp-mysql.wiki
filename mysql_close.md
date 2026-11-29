Close a handle after the queries it is running.

```pawn
native bool:mysql_close(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_Close(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- `true` when it was closed.
- `false` when it does not exist.
