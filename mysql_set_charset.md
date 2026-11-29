Change the character set of a handle, for the queries sent after it.

```pawn
native bool:mysql_set_charset(const charset[], MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_SetCharset(const charset[], MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `const charset[]` | The character set, as `utf8mb4`. |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | The handle. |

## Returns

- `true` when it was changed.
- `false` when the handle does not exist, or the character set cannot be escaped safely.
