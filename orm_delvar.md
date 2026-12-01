Forget the variable of a field of an ORM.

```pawn
native bool:orm_delvar(ORM:id, const columnname[]);
```

With open.mp names, from the same include:

```pawn
native bool:ORM_RemoveVariable(ORM:id, const columnname[]);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `ORM:id` | The ORM. |
| `const columnname[]` | The field. |

## Returns

- `true` when it was forgotten.
- `false` when the ORM does not exist, or the field is not mapped.
