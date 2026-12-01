The error of the last query of a handle given to the script, or of its connection.

Inside the public of a query with `ERROR_CALLBACK`, it is the error of that query.

```pawn
native mysql_errno(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

With open.mp names, from the same include:

```pawn
native MySQL_GetErrorNumber(MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- The error number of MySQL.
- `0` when there was no error.
- `-1` when the handle does not exist.
