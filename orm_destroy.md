Destroy an ORM.

```pawn
native bool:orm_destroy(ORM:id);
```

With open.mp names, from the same include:

```pawn
native bool:ORM_Destroy(ORM:id);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `ORM:id` | The ORM. |

## Returns

- `true` when it was destroyed.
- `false` when it does not exist.
