The PostgreSQL cheat sheet page provides you with the common PostgreSQL commands and statements that enable you to work with PostgreSQL quickly and effectively.

# PostgreSQL commands
## Connect to a specific database
```
\c databaseName
```
For example, the following command connects to the "employees" database:
```
mydb=# \c employees
You are now connected to database "employees" as user "postgres".
employees=#
```
## To quit the psql shell
```	
\q
```
## List all databases in the PostgreSQL database server
```
\l
```
For example:
```
mydb=# \l
                                         List of databases
   Name    |  Owner   | Encoding |      Collate       |       Ctype        |   Access privileges
-----------+----------+----------+--------------------+--------------------+-----------------------
 employees | postgres | UTF8     | English_India.1252 | English_India.1252 |
 mydb      | postgres | UTF8     | English_India.1252 | English_India.1252 |
 postgres  | postgres | UTF8     | English_India.1252 | English_India.1252 |
 template0 | postgres | UTF8     | English_India.1252 | English_India.1252 | =c/postgres          +
           |          |          |                    |                    | postgres=CTc/postgres
 template1 | postgres | UTF8     | English_India.1252 | English_India.1252 | =c/postgres          +
           |          |          |                    |                    | postgres=CTc/postgres
(5 rows)
```
## List all schemas
```
\dn
```
Example:
```
employees=# \dn
  List of schemas
  Name  |  Owner
--------+----------
 public | postgres
(1 row)
```
## Lists all tables in a current database
```
\dt
```
Example:
```
mydb=# \dt
         List of relations
 Schema | Name  | Type  |  Owner
--------+-------+-------+----------
 public | users | table | postgres
(1 row)
```
## Get detailed information on a table
```
\d+ table_name
```
Example:
```
mydb=# \d+ users
                                           Table "public.users"
  Column  |         Type          | Collation | Nullable | Default | Storage  | Stats target | Description
----------+-----------------------+-----------+----------+---------+----------+--------------+-------------
 id       | integer               |           | not null |         | plain    |              |
 name     | text                  |           | not null |         | extended |              |
 email    | character varying(50) |           |          |         | extended |              |
 country  | character varying(50) |           |          |         | extended |              |
 password | character varying(50) |           |          |         | extended |              |
Indexes:
    "users_pkey" PRIMARY KEY, btree (id)
```
## Show query output in the pretty-format
```
\x
```
Example: Execute the below command to expand query result:
```
mydb=# \x
Expanded display is on.
mydb=# select * from users;
-[ RECORD 1 ]--------------
id       | 1
name     | Tony
email    | tony@gmail.com
country  | US
password | secret
-[ RECORD 2 ]--------------
id       | 2
name     | Ramesh
email    | ramesh@gmail.com
country  | India
password | password123
-[ RECORD 3 ]--------------
id       | 3
name     | John
email    | john@gmail.com
country  | US
password | password123
```
Execute "\x" command to disable expand like:
```
mydb=# \x
Expanded display is off.
mydb=# select * from users;
 id |  name  |      email       | country |  password
----+--------+------------------+---------+-------------
  1 | Tony   | tony@gmail.com   | US      | secret
  2 | Ramesh | ramesh@gmail.com | India   | password123
  3 | John   | john@gmail.com   | US      | password123
(3 rows)
```
## List all stored procedures and functions
```
\df
```
## List all views
```
\dv
```
## List all users
```
\du
```
Example:
```
mydb=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```
