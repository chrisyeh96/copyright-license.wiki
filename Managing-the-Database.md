### Accessing the database through a python shell

1. Open Terminal / Command Prompt in the project folder
2. Start a Heroku python shell: `heroku run python`
3. Import the database and its tables. e.g.:
  * `from copyright import app, db`
  * `from copyright.models import Image, User, License, Receipt`
4. Run the appropriate database commands, e.g.:
  * `someItemToDelete = License.query.get(1)`
  * `db.session.delete(someItemToDelete)`
5. To commit any changes to the database: `db.session.commit()`

### Accessing the database through a GUI (Windows or Mac)
1. Open pgAdmin, which should have been installed with PostgreSQL
2. File -> Add server...
3. Enter the database connection information
  * Option 1: Login to Heroku in your web browser
    * Choose the `copyright-license` app
    * Click on the `Heroku Postgres :: Database` add-on
  * Option 2: Use Terminal / command line
    * `heroku pg:credentials DATABASE_URL`
4. Look for the correct database in the sidebar
5. To view and edit the actual data in the database:
  * Go to `Schemas -> public -> Tables` and choose the table you want to view
  * Click the icon in the toolbar for viewing table data

### Database Migrations
1. Make sure you are in the virtual environment
2. Make appropriate changes to the `models.py` file, which defines the database structure
3. Run the migration: `python manage.py db migrate`
  * You may need to set `SQLALCHEMY_DATABASE_URI` in `config.py` to the actual database URL `postgres://...` which you can find in the `.env` file. Just remember to set `SQLALCHEMY_DATABASE_URI` back to `os.environ.get('DATABASE_URL')` before you commit.
4. Apply the upgrades to the actual database: `python manage.py db upgrade`
5. You may need to run the migration on Heroku as well: `heroku run python manage.py db upgrade`

### Using a local database
1. Create a local database in postgres: [https://youtu.be/fD7x8hd9yE4](https://youtu.be/fD7x8hd9yE4)
2. Change `SQLALCHEMY_DATABASE_URI` in `config.py` to  `postgresql://postgres:PASSWORD@localhost/NAME_OF_LOCAL_DB`
3. Make sure you are in the virtual environment
4. run `python`
5. In python, run the following commands:
  * `from copyright import db`
  * `db.create_all()`
  * If you want to reset the database, you can also run `db.drop_all()`
6. You should be good to go! Try running `heroku local`
7. Remember to revert back to the original config variables before committing to git.