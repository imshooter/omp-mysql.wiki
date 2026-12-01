Forget a built query without sending it.

```pawn
native bool:mysql_builder_destroy(Builder:builder);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_DestroyBuilder(Builder:builder);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Builder:builder` | The builder. |

## Returns

- `true` when it was forgotten.
- `false` when it does not exist.
