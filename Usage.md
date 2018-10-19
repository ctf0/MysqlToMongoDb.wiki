**1-** `mongo:migrate <MysqlDb> --keep_id`
>  - drop the db on mongo if already exist, to avoid issues
>  - clone tables one by one from mysql to mongodb
>  - choose to remove the `id` column or not.
<br>

**2-** `mongo:migrate:pivot <modelOne> <modelTwo> <pivotTable> <relation_method> --keep_pivot`
>  - resolve the relation foreign ids
>  - choose to remove the `pivot collection` or not.
<br>

**3-** `mongo:migrate:relation <fields>`
>  - add the fields you want to resolve ex.`post_id user_id etc_id`
>  - go through each collection/table and resolve the foreign ids through its corresponding table name. `posts users etcs`
<br>

**4-** `mongo:migrate:cleanup <items> --field --collection`
> - if `--field` then remove it from all collections
> - if `--collection` then drop it
<br>

**5-** `mongo:migrate:maintain <auth_db> <auth_user> <auth_pass> <db_name> --show_output --backup --restore`
> - if `--backup` file is saved at "storage/app/db-backups/"
    - file is gzipped and archived for easier maintainability
> - if `--restore` file is restored from "storage/app/db-restore/"
    - the collection is dropped b4 restoring