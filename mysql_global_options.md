Set an option of the plugin.

```pawn
native bool:mysql_global_options(E_MYSQL_GLOBAL_OPTION:type, value);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_SetGlobalOption(E_MYSQL_GLOBAL_OPTION:type, value);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `E_MYSQL_GLOBAL_OPTION:type` | `DUPLICATE_CONNECTIONS` lets [`mysql_connect`](mysql_connect) open a second handle with the same settings, and `DUPLICATE_CONNECTION_WARNING` logs when it gives one again. |
| `value` | `true` or `false`. |

## Returns

- `true` when it was set.
- `false` when the option does not exist.
