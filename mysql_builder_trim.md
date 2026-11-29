Remove characters from the end of a built query, as the last comma of a list.

```pawn
native bool:mysql_builder_trim(Builder:builder, characters);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_BuilderTrim(Builder:builder, characters);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Builder:builder` | The builder. |
| `characters` | How many characters. |

## Returns

- `true` when they were removed.
- `false` when the builder does not exist.
