Run the queries of a file in `scriptfiles` and wait for them.

```pawn
native Cache:mysql_query_file(MySQL:handle, const file_path[], bool:use_cache = false);
```

With open.mp names, from the same include:

```pawn
native Cache:MySQL_QueryFile(MySQL:handle, const file_path[], bool:use_cache = false);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `MySQL:handle` | Handle to run them through. |
| `const file_path[]` | Path of the file inside `scriptfiles`. |
| `bool:use_cache = false` | Whether to keep their results. |

## Returns

- The results.
- `MYSQL_INVALID_CACHE` when one failed, or `use_cache` is `false`.
