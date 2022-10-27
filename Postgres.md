Before you start: Start your virtual env!
```
source venv/bin/activate

pip install -r requirements.txt
```
<hr>

Switching to PostgresDB (MACOS)
https://daily-dev-tips.com/posts/installing-postgresql-on-a-mac-with-homebrew/

Installing postgres:

```
brew update

brew install postgresql
```

To start the database:
```
brew services start postgresql

psql postgres

CREATE DATABASE mysocialdb;

CREATE ROLE mysocialuser WITH LOGIN PASSWORD 'password';

ALTER ROLE mysocialuser CREATEDB;
```

Exit out of psql:  <kbd>Cmd</kbd> + <kbd>z</kbd>
```
python manage.py makemigrations

python manage.py migrate

python manage.py createsuperuser
```

To start the database:
```brew services start postgresql```

To stop the database:
```brew services stop postgresql```

You must run the postgres database as you're running the server!