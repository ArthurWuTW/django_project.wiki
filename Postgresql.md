## Installation
```sh
$ sudo apt-get install -y \
    postgresql \
    postgresql-contrib
$ sudo pip3 install psycopg2-binary
```

## Initialize Db and user for django
```sh
$ sudo -u postgres psql
```
```sh
postgres=# CREATE DATABASE myproject;
postgres=# CREATE USER myprojectuser WITH PASSWORD '<PASSWORD>';
postgres=# ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
postgres=# ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
postgres=# ALTER ROLE myprojectuser SET timezone TO 'UTC';
postgres=# GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;

```
## Copy the postgresql files to custom directory
See [Readme](https://github.com/ArthurWuTW/django_project/blob/master/data_directory/README.MD)