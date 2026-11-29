Create an ORM, a row of a table mapped to variables of the script.

```pawn
native ORM:orm_create(const table[], MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

With open.mp names, from the same include:

```pawn
native ORM:ORM_Create(const table[], MySQL:handle = MYSQL_DEFAULT_HANDLE);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `const table[]` | The table. |
| `MySQL:handle = MYSQL_DEFAULT_HANDLE` | Handle its queries go through. |

## Returns

- The ORM.
- `MYSQL_INVALID_ORM` when the handle does not exist, or the table has no name.
