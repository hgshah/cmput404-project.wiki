Before you start: Start your virtual env!
```
source venv/bin/activate

pip install -r requirements.txt
```
Windows: ```venv\Scripts\activate```

<hr>

Installing postgres (MAC/Linux):

```
brew update

brew install postgresql
```
### On Ubuntu:
```
sudo apt update

sudo apt install postgresql postgresql-contrib

sudo systemctl start postgresql.service
```
To start the database:
```
brew services start postgresql

psql postgres

CREATE DATABASE mysocialdb;

CREATE ROLE mysocialuser WITH LOGIN PASSWORD 'password';

ALTER ROLE mysocialuser CREATEDB;
```

Migrate data Django:
```
python manage.py makemigrations

python manage.py migrate

python manage.py createsuperuser
```

To start the database:
```brew services start postgresql``` or ```pg_ctl -D /usr/local/var/postgres start```

To stop the database:
```brew services stop postgresql``` or ```pg_ctl -D /usr/local/var/postgres stop```

<hr>

### On Windows:

First, you need to find the PostgreSQL database directory, it can be something like C:\Program Files\PostgreSQL\10.4\data. Then open Command Prompt and execute this command:

```pg_ctl -D "C:\Program Files\PostgreSQL\9.6\data" start```

To stop the server

```pg_ctl -D "C:\Program Files\PostgreSQL\9.6\data" stop```

To restart the server:

```pg_ctl -D "C:\Program Files\PostgreSQL\9.6\data" restart```

<hr>
Exit out of psql:  <kbd>Cmd</kbd> + <kbd>C</kbd>
<hr>

You must run the postgres database as you're running the server!

References:

<cite>
https://daily-dev-tips.com/posts/installing-postgresql-on-a-mac-with-homebrew/

https://tableplus.com/blog/2018/10/how-to-start-stop-restart-postgresql-server.html

https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart
</cite>