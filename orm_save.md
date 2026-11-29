Update the row of an ORM when its key is set, or insert one when the key is `0` or empty, then call a public.

```pawn
native bool:orm_save(ORM:id, const callback[] = "", const format[] = "", {Float, _}:...);
```

With open.mp names, from the same include:

```pawn
native bool:ORM_Save(ORM:id, const callback[] = "", const format[] = "", {Float, _}:...);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `ORM:id` | The ORM. |
| `const callback[] = ""` | Public to call, or none. |
| `const format[] = ""` | Letters of the values the public receives. |
| `{Float, _}:...` | The values. |

## Returns

- `true` when it was sent.
- `false` when the ORM does not exist, it has no key or no variables, the callback is not a public of the script, or the format does not match the values.
