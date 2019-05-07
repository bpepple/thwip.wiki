#### Install Postgresql and Redis ####

1. Run the following commands in Terminal:
    1. Install redis and postgresql: `sudo dnf install postgresql-server postgresql-contrib redis `
    2. Initialize postgresql: `sudo postgresql-setup --initdb --unit postgresql` **Note:** If you're using Ubuntu, you can skip this step.
    3. Start postgresql: `sudo systemctl start postgresql`
    4. Change to the postgres user: `sudo su - postgres`
    5. Log into a Postgres session by typing: `psql`
    6. Create a database for our Django project (substitute something more descriptive than 'myproject'): `CREATE DATABASE myproject;`
    7. Create a database user which we will use to connect to and interact with the database: `CREATE USER myprojectuser WITH PASSWORD 'password';`
    8. We are setting the default encoding to UTF-8, which Django expects. We are also setting the default transaction isolation scheme to "read committed", which blocks reads from uncommitted transactions. Lastly, we are setting the timezone. By default, our Django projects will be set to use UTC:
        * `ALTER ROLE myprojectuser SET client_encoding TO 'utf8';`
        * `ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';`
        * `ALTER ROLE myprojectuser SET timezone TO 'UTC';`
    9. Give our database user access rights to the database we created: `GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;`
    10. Exit the SQL prompt to get back to the postgres user's shell session: `\q`
    11. Exit out of the postgres user's shell session to get back to your regular user's shell session: `exit`

#### Install Thwip (for development) ####
1. Run the following commands in Terminal:
    1. Install pipenv: `sudo dnf install pipenv`
    2. Git clone the repo: `git clone git@github.com:bpepple/thwip.git`
    3. Change to the directory where you cloned Thwip. For example, if you want to install this in your Documents folder: `cd ~/Documents/thwip`
    4. Activate the pipenv shell: `pipenv shell`
    5. Install the thwip dependencies: `pipenv install --dev`. **Note**: Refer to [this](http://initd.org/psycopg/docs/install.html#install-from-source) to install the prerequisites for psycopg2.
    6. Edit thwip/settings.py, and find the `DATABASES` section and edit the values for the `NAME`, `USER`, `PASSWORD`, with the information from when you set-up the postgresql database in Section 1.
    7. Generate a secret key (for Django security) at [Django-Secret-Key](https://www.miniwebtool.com/django-secret-key-generator/), and add this value to your setting.py file.
    8. Create your database: `python manage.py migrate`
    9. Create your admin user: `python manage.py createsuperuser`
2. Open a second terminal window and run the following commands:
    1. Change into your clone thwip directory: `cd ~/Documents/thwip`
    2. Activate pipenv shell: `pipenv shell`
    3. Start the redis server: `sudo systemctl start redis`
    4. Start up celery for task management: `celery -A thwip worker --loglevel=info`
    5. Keep redis & Celery running!

#### Add Comic Vine api key & Comic Archives Directory ####
1. Run the following commands in Terminal
    1. Run the django interactive shell:`python manage.py shell`
    2. From the django shell import the settings model: `from comics.models import Settings`
    3. Create the settings in the db: ` Settings.objects.create(api_key=<your-api-key>,comics_directory=<your-comic-archives-directory>)`
    4. Exit the shell: `exit`

#### Get Running! ####

1. Start your local server: `python manage.py runserver`
    * For example: `python manage.py runserver`
1. In your browser, go to `http://[YOUR IP ADDRESS]:8000/api/`
    * For example: `http://192.168.1.30:8000/api/` 