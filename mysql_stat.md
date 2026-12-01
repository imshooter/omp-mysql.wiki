The status line of the server, waiting for the queries sent before it.

```pawn
native bool:mysql_stat(
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_GetStatus(
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `destination[]` | Array for the status. |
| `max_len = sizeof (destination)` | Size of the array. |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- `true` when it was written.
- `false` when the handle does not exist, or the server did not answer.
