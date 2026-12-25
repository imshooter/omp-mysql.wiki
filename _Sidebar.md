**[Home](Home)**

**Guides**

- [Installation](Installation)
- [Configuration](Configuration)
- [Queries](Queries)
- [The cache](The-Cache)
- [JSON cells](JSON-Cells)
- [Prepared statements](Prepared-Statements)
- [Transactions](Transactions)
- [The ORM](The-ORM)
- [Passwords](Passwords)
- [Errors](Errors)
- [TLS](TLS)
- [Coming from another plugin](Coming-from-Another-Plugin)
- [Performance](Performance)

**Reference**

- [Functions](Functions)
- [Specifiers](Specifiers)
- [Callback formats](Callback-Formats)

**Functions**

<details>
<summary>Connections</summary>

- [mysql_connect](mysql_connect)
- [mysql_connect_file](mysql_connect_file)
- [mysql_close](mysql_close)
- [mysql_unprocessed_queries](mysql_unprocessed_queries)
- [mysql_global_options](mysql_global_options)
- [mysql_init_options](mysql_init_options)
- [mysql_set_option](mysql_set_option)
- [mysql_log](mysql_log)
- [mysql_errno](mysql_errno)
- [mysql_error](mysql_error)
- [mysql_set_charset](mysql_set_charset)
- [mysql_get_charset](mysql_get_charset)
- [mysql_stat](mysql_stat)
- [mysql_is_connected](mysql_is_connected)
- [mysql_get_tls](mysql_get_tls)
- [mysql_stats](mysql_stats)

</details>

<details>
<summary>Queries</summary>

- [mysql_escape_string](mysql_escape_string)
- [mysql_format](mysql_format)
- [mysql_tquery](mysql_tquery)
- [mysql_pquery](mysql_pquery)
- [mysql_query](mysql_query)
- [mysql_tquery_format](mysql_tquery_format)
- [mysql_pquery_format](mysql_pquery_format)
- [mysql_query_format](mysql_query_format)
- [mysql_send](mysql_send)
- [mysql_tquery_file](mysql_tquery_file)
- [mysql_query_file](mysql_query_file)

</details>

<details>
<summary>Cache</summary>

- [cache_get_row_count](cache_get_row_count)
- [cache_get_field_count](cache_get_field_count)
- [cache_get_result_count](cache_get_result_count)
- [cache_get_field_name](cache_get_field_name)
- [cache_get_field_type](cache_get_field_type)
- [cache_get_field_index](cache_get_field_index)
- [cache_set_result](cache_set_result)
- [cache_get_value_index](cache_get_value_index)
- [cache_get_value_index_int](cache_get_value_index_int)
- [cache_get_value_index_float](cache_get_value_index_float)
- [cache_get_value_index_bool](cache_get_value_index_bool)
- [cache_is_value_index_null](cache_is_value_index_null)
- [cache_get_value_index_length](cache_get_value_index_length)
- [cache_get_value_name](cache_get_value_name)
- [cache_get_value_name_int](cache_get_value_name_int)
- [cache_get_value_name_float](cache_get_value_name_float)
- [cache_get_value_name_bool](cache_get_value_name_bool)
- [cache_is_value_name_null](cache_is_value_name_null)
- [cache_get_value_name_length](cache_get_value_name_length)
- [cache_get_row](cache_get_row)
- [cache_save](cache_save)
- [cache_delete](cache_delete)
- [cache_set_active](cache_set_active)
- [cache_unset_active](cache_unset_active)
- [cache_is_any_active](cache_is_any_active)
- [cache_is_valid](cache_is_valid)
- [cache_affected_rows](cache_affected_rows)
- [cache_insert_id](cache_insert_id)
- [cache_warning_count](cache_warning_count)
- [cache_get_query_exec_time](cache_get_query_exec_time)
- [cache_get_query_string](cache_get_query_string)
- [cache_get_errno](cache_get_errno)

</details>

<details>
<summary>JSON cells</summary>

- [cache_get_json_type](cache_get_json_type)
- [cache_get_json_count](cache_get_json_count)
- [cache_get_json_key](cache_get_json_key)
- [cache_get_json_value](cache_get_json_value)
- [cache_get_json_int](cache_get_json_int)
- [cache_get_json_float](cache_get_json_float)
- [cache_get_json_bool](cache_get_json_bool)

</details>

<details>
<summary>ORM</summary>

- [orm_create](orm_create)
- [orm_destroy](orm_destroy)
- [orm_errno](orm_errno)
- [orm_apply_cache](orm_apply_cache)
- [orm_select](orm_select)
- [orm_update](orm_update)
- [orm_insert](orm_insert)
- [orm_delete](orm_delete)
- [orm_load](orm_load)
- [orm_save](orm_save)
- [orm_addvar_int](orm_addvar_int)
- [orm_addvar_float](orm_addvar_float)
- [orm_addvar_string](orm_addvar_string)
- [orm_clear_vars](orm_clear_vars)
- [orm_delvar](orm_delvar)
- [orm_setkey](orm_setkey)

</details>

<details>
<summary>Queries built in pieces</summary>

- [mysql_builder_create](mysql_builder_create)
- [mysql_builder_append](mysql_builder_append)
- [mysql_builder_trim](mysql_builder_trim)
- [mysql_builder_length](mysql_builder_length)
- [mysql_builder_clear](mysql_builder_clear)
- [mysql_builder_destroy](mysql_builder_destroy)
- [mysql_builder_tquery](mysql_builder_tquery)
- [mysql_builder_pquery](mysql_builder_pquery)
- [mysql_builder_query](mysql_builder_query)

</details>

<details>
<summary>Prepared statements</summary>

- [mysql_stmt_prepare](mysql_stmt_prepare)
- [mysql_stmt_execute](mysql_stmt_execute)
- [mysql_stmt_query](mysql_stmt_query)
- [mysql_stmt_close](mysql_stmt_close)

</details>

<details>
<summary>Batches</summary>

- [mysql_batch_create](mysql_batch_create)
- [mysql_batch_add_row](mysql_batch_add_row)
- [mysql_batch_rows](mysql_batch_rows)
- [mysql_batch_execute](mysql_batch_execute)
- [mysql_batch_query](mysql_batch_query)
- [mysql_batch_destroy](mysql_batch_destroy)

</details>

<details>
<summary>Transactions</summary>

- [mysql_transaction_create](mysql_transaction_create)
- [mysql_transaction_add](mysql_transaction_add)
- [mysql_transaction_add_stmt](mysql_transaction_add_stmt)
- [mysql_transaction_steps](mysql_transaction_steps)
- [mysql_transaction_execute](mysql_transaction_execute)
- [mysql_transaction_query](mysql_transaction_query)
- [mysql_transaction_destroy](mysql_transaction_destroy)

</details>

<details>
<summary>Passwords</summary>

- [mysql_hash_argon2](mysql_hash_argon2)
- [mysql_hash_bcrypt](mysql_hash_bcrypt)
- [mysql_verify_password](mysql_verify_password)
- [mysql_argon2_costs](mysql_argon2_costs)
- [mysql_bcrypt_cost](mysql_bcrypt_cost)

</details>

<details>
<summary>Callbacks</summary>

- [OnQueryError](OnQueryError)

</details>
