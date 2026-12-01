Choose what the plugin logs.

`ERROR` logs failed queries, `WARNING` refused queries, slow queries, missing fields and natives given values that are not valid, `INFO` connections, and `DEBUG` every query with its time.

```pawn
native bool:mysql_log(E_LOGLEVEL:loglevel = ERROR | WARNING);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_SetLogLevel(E_LOGLEVEL:loglevel = ERROR | WARNING);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `E_LOGLEVEL:loglevel = ERROR | WARNING` | The levels, joined with `|`. |

## Returns

- `true`.
