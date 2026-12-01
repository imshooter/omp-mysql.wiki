Start a query built a piece at a time.

A statement made of parts that grow together, such as the rows of several tables, keeps each part in a builder of its own and joins them with `%Q`.

```pawn
native Builder:mysql_builder_create(MySQL:handle, const text[] = "", MYSQL_TAGS:...);
```

With open.mp names, from the same include:

```pawn
native Builder:MySQL_CreateBuilder(MySQL:handle, const text[] = "", MYSQL_TAGS:...);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle` | Handle whose escaping is used and which runs it. |
| `const text[] = ""` | The first piece, formatted with the values after it, or taken as it is without any. |
| `MYSQL_TAGS:...` | The values of the piece. |

## Returns

- The builder.
- `MYSQL_INVALID_BUILDER` when the handle does not exist, or the format is not valid.
