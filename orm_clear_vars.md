Set every variable of an ORM, the key included, to `0` or an empty string.

```pawn
native bool:orm_clear_vars(ORM:id);
```

With open.mp names, from the same include:

```pawn
native bool:ORM_ClearVariables(ORM:id);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `ORM:id` | The ORM. |

## Returns

- `true` when they were cleared.
- `false` when the ORM does not exist.
