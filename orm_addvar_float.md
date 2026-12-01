Map a float variable to a field of an ORM.

```pawn
native bool:orm_addvar_float(ORM:id, &Float:var, const columnname[]);
```

With open.mp names, from the same include:

```pawn
native bool:ORM_AddVariableFloat(ORM:id, &Float:var, const columnname[]);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `ORM:id` | The ORM. |
| `&Float:var` | The variable, which must outlive the ORM. |
| `const columnname[]` | The field. |

## Returns

- `true` when it was mapped.
- `false` when the ORM does not exist, or the field is mapped already.
