A query failed. Its public is not called, unless its handle has `ERROR_CALLBACK`.

```pawn
public OnQueryError(errorid, const error[], const callback[], const query[], MySQL:handle)
```

## Parameters

| Parameter | Description |
| --- | --- |
| `errorid` | Error number of MySQL. |
| `const error[]` | Message of the error. |
| `const callback[]` | Public of the query, empty when it has none. |
| `const query[]` | Start of the query, up to 1024 characters. |
| `MySQL:handle` | Handle it was sent through. |
