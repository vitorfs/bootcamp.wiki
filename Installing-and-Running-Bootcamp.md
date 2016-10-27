### 1 Install Python 2.7 and Django Framework 1.9

**Python 2.7.x**
https://www.python.org/downloads/

**Django 1.9.x**
https://docs.djangoproject.com/en/1.9/intro/install/

### 2 Clone the repository

Via https

    git clone https://github.com/vitorfs/bootcamp.git

or via ssh

    git clone git@github.com:vitorfs/bootcamp.git

### 3 Install dependencies
On the project root there is a requirements.pip file. Make sure you install all the required dependencies before running Bootcamp

    pip install -U -r requirements.txt

**Note:** If you are having problems with Pillow installation please take a look on a detailed installation guide at: http://pillow.readthedocs.org/en/latest/installation.html

### 4 Python Decouple
As the project uses **[python-decouple][0]** you will need to create a file named **.env** on the root of the project with three values, as following:

    DEBUG=True
    SECRET_KEY='mys3cr3tk3y'


### 5 Update database credentials in the settings.py file and run the following
 
    DATABASES = {
        'default': {
             'ENGINE': 'sql_server.pyodbc',
             'NAME': 'django',
             'USER': 'sa',
             'PASSWORD': 'avengersA1',
             'HOST': '10.211.55.27',
             'PORT': '1433',

             'OPTIONS': {
                 'driver': 'ODBC Driver 13 for SQL Server',
             },
         },
    }

    python manage.py migrate

### 6 Run

    python manage.py runserver

[0]: https://github.com/henriquebastos/python-decouple