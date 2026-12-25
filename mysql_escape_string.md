Escape a string for a string literal.

```pawn
native mysql_escape_string(
    const source[],
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

With open.mp names, from the same include:

```pawn
native MySQL_EscapeString(
    const source[],
    destination[],
    max_len = sizeof (destination),
    MySQL:handle = MYSQL_DEFAULT_HANDLE
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `const source[]` | The string. |
| `destination[]` | Array for the escaped string. |
| `max_len = sizeof (destination)` | Size of the array. |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | Handle whose escaping is used. |

## Returns

- The length of the escaped string.
- `-1` when it does not fit, and the array is left as it was, or the handle is not connected.
