Add a piece to a built query.

```pawn
native bool:mysql_builder_append(Builder:builder, const text[], MYSQL_TAGS:...);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_AppendBuilder(Builder:builder, const text[], MYSQL_TAGS:...);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Builder:builder` | The builder. |
| `const text[]` | The piece, formatted with the values after it, or taken as it is without any. |
| `MYSQL_TAGS:...` | The values of the piece. |

## Returns

- `true` when it was added.
- `false` when the builder does not exist, or the format is not valid, and nothing is added.
