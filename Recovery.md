## 1. Postgres recovery steps
1. Choose db and drop all tables
````sh
sudo -u postgres psql
postgres=# \c <db>
postgres=# DROP TABLE <table1>, <table2>, ...
````
2. Run .sql file to recover db
````sh
postgres=# \i <path>/<file>.sql
````