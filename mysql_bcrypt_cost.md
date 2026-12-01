Set the cost of the bcrypt hashes started after it.

```pawn
native bool:mysql_bcrypt_cost(cost = MYSQL_BCRYPT_COST);
```

With open.mp names, from the same include:

```pawn
native bool:MySQL_SetBcryptCost(cost = MYSQL_BCRYPT_COST);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `cost = MYSQL_BCRYPT_COST` | Cost, from `4` to `20`, each step doubling the time. |

## Returns

- `true` when it was set.
- `false` when it is out of range.
