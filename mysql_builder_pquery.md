Send a built query that any connection of the pool runs, call a public when it is done, and forget the builder.

```pawn
native bool:mysql_builder_pquery(
    Builder:builder,
    const callback[] = "",
    const format[] = "",
    {Float, _}:...
);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_ParallelQueryBuilder(
    Builder:builder,
    const callback[] = "",
    const format[] = "",
    {Float, _}:...
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Builder:builder` | The builder. |
| `const callback[] = ""` | Public to call, or none. |
| `const format[] = ""` | Letters of the values the public receives. |
| `{Float, _}:...` | The values. |

## Returns

- `true` when it was sent.
- `false` when the builder does not exist, the callback is not a public of the script, the format does not match the values, or a limit of the handle refused it.
