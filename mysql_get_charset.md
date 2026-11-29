The character set of a handle.

```pawn
native bool:mysql_get_charset(
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_GetCharset(
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `destination[]` | Array for the name. |
| `max_len = sizeof (destination)` | Size of the array. |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- `true` when it was written.
- `false` when the handle does not exist.
