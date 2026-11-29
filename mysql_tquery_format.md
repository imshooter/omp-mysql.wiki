Format and send a query that runs after the queries sent before it, and call a public when it is done.

The values of the public come first, as many as `format` has letters, then the values of the query.

```pawn
mysql_tquery_format(handle, "SELECT * FROM players WHERE id = %i", "OnPlayerLoad", "i", playerid, id);
```

```pawn
native bool:mysql_tquery_format(
    MySQL:handle,
    const query[],
    const callback[],
    const format[],
    MYSQL_TAGS:...
);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_TQueryFormat(
    MySQL:handle,
    const query[],
    const callback[],
    const format[],
    MYSQL_TAGS:...
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle` | Handle to send it through. |
| `const query[]` | The query, formatted with the values after those of the public. |
| `const callback[]` | Public to call, or `""`. |
| `const format[]` | Letters of the values the public receives, or `""`. |
| `MYSQL_TAGS:...` | The values of the public, then those of the query. |

## Returns

- `true` when it was sent.
- `false` when the handle does not exist, the callback is not a public of the script, the values do not match the formats, or a limit of the handle refused it.
