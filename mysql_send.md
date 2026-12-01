Format and send a query that needs no answer, after the queries sent before it.

```pawn
native bool:mysql_send(MySQL:handle, const query[], MYSQL_TAGS:...);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_SendQuery(MySQL:handle, const query[], MYSQL_TAGS:...);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle` | Handle to send it through. |
| `const query[]` | The query, formatted with the values after it, or taken as it is without any. |
| `MYSQL_TAGS:...` | The values of the query. |

## Returns

- `true` when it was sent.
- `false` when the handle does not exist, the format is not valid, or a limit of the handle refused it.
