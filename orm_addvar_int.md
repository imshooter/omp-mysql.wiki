Map an integer variable to a field of an ORM.

```pawn
native bool:orm_addvar_int(ORM:id, &var, const columnname[]);
```

With open.mp names, from the same include:

```pawn
native bool:ORM_AddVariableInt(ORM:id, &var, const columnname[]);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `ORM:id` | The ORM. |
| `&var` | The variable, which must outlive the ORM. |
| `const columnname[]` | The field. |

## Returns

- `true` when it was mapped.
- `false` when the ORM does not exist, or the field is mapped already.
