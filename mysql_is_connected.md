Whether the connection of a handle that runs ordered queries is open.

```pawn
native bool:mysql_is_connected(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_IsConnected(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- `true` when it is open.
- `false` when it is not, or the handle does not exist.
