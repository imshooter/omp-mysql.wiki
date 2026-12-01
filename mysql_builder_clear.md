Empty a built query to build another with the same builder.

```pawn
native bool:mysql_builder_clear(Builder:builder);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_ClearBuilder(Builder:builder);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Builder:builder` | The builder. |

## Returns

- `true` when it was emptied.
- `false` when the builder does not exist.
