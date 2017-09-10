https://www.postgresql.org/docs/current/static/app-psql.html#APP-PSQL-META-COMMANDS

```
docker-compose exec postgres psql --user postgres
```

```
\l            List databases
\c <dbname>   Select database
\dt           List tables in database
\d+ <tname>   Describe table
```