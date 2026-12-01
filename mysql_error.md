The message of the error [`mysql_errno`](mysql_errno) gives.

```pawn
native bool:mysql_error(
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_GetError(
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `destination[]` | Array for the message. |
| `max_len = sizeof (destination)` | Size of the array. |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- `true` when it was written.
- `false` when the handle does not exist.
