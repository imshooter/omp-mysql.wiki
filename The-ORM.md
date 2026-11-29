An ORM maps a row of a table to variables of the script. One variable is the key that finds the row.

```pawn
new
    MySQL:gDatabase,
    ORM:gPlayerOrm[MAX_PLAYERS],
    gPlayerId[MAX_PLAYERS],
    gPlayerName[MAX_PLAYERS][MAX_PLAYER_NAME + 1],
    gPlayerMoney[MAX_PLAYERS],
    Float:gPlayerHealth[MAX_PLAYERS]
;

forward OnPlayerLoaded(playerid);

stock LoadPlayer(playerid) {
    new const
        ORM:orm = orm_create("players", gDatabase)
    ;

    orm_addvar_int(orm, gPlayerId[playerid], "id");
    orm_addvar_string(orm, gPlayerName[playerid], MAX_PLAYER_NAME + 1, "name");
    orm_addvar_int(orm, gPlayerMoney[playerid], "money");
    orm_addvar_float(orm, gPlayerHealth[playerid], "health");
    orm_setkey(orm, "name");
    GetPlayerName(playerid, gPlayerName[playerid], MAX_PLAYER_NAME + 1);
    gPlayerOrm[playerid] = orm;
    orm_select(orm, "OnPlayerLoaded", "i", playerid);
}

public OnPlayerLoaded(playerid) {
    if (orm_errno(gPlayerOrm[playerid]) == ERROR_NO_DATA) {
        orm_insert(gPlayerOrm[playerid]);
    }

    return 1;
}
```

| Native | Query |
| --- | --- |
| [orm_select](orm_select) | reads the row with the key into the variables |
| [orm_update](orm_update) | writes the variables into the row with the key |
| [orm_insert](orm_insert) | inserts the variables, and sets an integer key to the new `AUTO_INCREMENT` value |
| [orm_delete](orm_delete) | deletes the row with the key |
| [orm_save](orm_save) | updates when the key is set, inserts when it is `0` or empty |

[orm_errno](orm_errno) tells whether the last select found a row. [orm_apply_cache](orm_apply_cache) writes a row of the active cache into the variables by the names of their fields. The variables must outlive the ORM.
