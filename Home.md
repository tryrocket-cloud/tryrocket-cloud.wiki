Welcome to the tryrocket-cloud wiki!

## Database

```sql
-- Create app user
CREATE ROLE "u-gitea" WITH
    LOGIN
    NOSUPERUSER 
    NOCREATEDB 
    NOCREATEROLE 
    NOINHERIT 
    NOREPLICATION 
    NOBYPASSRLS 
    CONNECTION LIMIT -1 
    PASSWORD 'test12132';

-- Create a database
CREATE DATABASE gitea OWNER "u-gitea";

-- Create vault user
CREATE ROLE "v-gitea" WITH 
    LOGIN 
    NOSUPERUSER 
    NOCREATEDB 
    CREATEROLE 
    NOINHERIT 
    NOREPLICATION 
    NOBYPASSRLS 
    CONNECTION LIMIT -1 
    PASSWORD 'test12132';
GRANT CONNECT ON DATABASE gitea TO "v-gitea";
GRANT "u-gitea" TO "v-gitea" WITH ADMIN OPTION;
```
