### 1 Install Python 2.7/3.5 and Django Framework > 1.10

Python 2.7.x/3.5.x https://www.python.org/downloads/

Django 1.10.x https://docs.djangoproject.com/en/1.10/intro/install/

### 2 Clone the repository

via HTTPS

    git clone https://github.com/vitorfs/bootcamp.git

or via SSH

    git clone git@github.com:vitorfs/bootcamp.git

### 3 Install dependencies
At the project root there is a requirements folder which contains three `.txt` files.

For development, install the file named `local.txt`:

    pip install -U -r requirements/local.txt

For deployment, install the file named `production.txt`:

    pip install -U -r requirements/production.txt

**Note:** If you are having problems with Pillow installation please take a look at a detailed installation guide at: http://pillow.readthedocs.org/en/latest/installation.html

### 4 Python Decouple
As the project uses **[python-decouple][0]** you will need to create a file named **.env** at the root of the project with at least the three following values:

    DEBUG=True
    SECRET_KEY=mys3cr3tk3y
    DATABASE_URL=postgres://u_bootcamp:p4ssw0rd@localhost:5432/bootcamp

**Note:** You can use Django methods to create a new SECRET_KEY https://github.com/django/django/blob/master/django/core/management/commands/startproject.py

**Note 2:** To use sqlite on a development environment, you can change the DATABASE_URL to something like 'sqlite:////path/to/root/folder/random_name.sqlite3

**Note 3:** For additional help, we added to the repository the file `.env.example` which contains a list of variable values to be elevated to environmental values, and then, you can use it as a template to create the `.env` file required by the project.

### 5 Syncdb
 
    python manage.py migrate

### 6 Run

    python manage.py runserver

[0]: https://github.com/henriquebastos/python-decouple