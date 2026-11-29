Run a built query and wait for it, as [`mysql_query`](mysql_query) does, and forget the builder.

```pawn
native Cache:mysql_builder_query(Builder:builder, bool:use_cache = true);
```

With open.mp names, from the same include:

```pawn
native Cache:MySQL_BuilderQuery(Builder:builder, bool:use_cache = true);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Builder:builder` | The builder. |
| `bool:use_cache = true` | Whether to keep its result. |

## Returns

- The result.
- `MYSQL_INVALID_CACHE` when it failed, or `use_cache` is `false`.
