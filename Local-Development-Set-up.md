# Guide to setting up a local development server in Windows or Unix (Mac/linux)

How to set up a local copy of the website and database from scratch.

## Requirements:
* Python 2.7
* Apache
* php
* phpMyAdmin
* mySQL

> Apache, php, phpMyAdmin and mySQL can all set up in Windows using [AppServ](https://www.appservnetwork.com/en/)

## Setting up Python and virtualenv in Windows
1. [Download and install Python 2.7](https://www.python.org/downloads/)
2. Add python to path (My Computer -> Properties -> Advanced system settings -> Environment variables -> Edit... and add the path of your python install)
3. Install setuptools by downloading a script called ez_setup.py from [here](https://bootstrap.pypa.io/ez_setup.py) (save it locally then navigate to the directory where you saved in and run the script then install virtualenv.)
```
cd C:\Python27
python ez_setup.py
easy_install virtualenv
```

## Setting up Python and virtualenv in Unix
1. [Download and install Python 2.7](https://www.python.org/downloads/)


## Setting up the virtual environment in Windows

1. Get repository from Github by either downloading it as a zip, using Github desktop or through git on the command line.
2. In command prompt navigate into the directory, create virtual environment and start the virtual environment:
```
cd C:\Users\Simon\Documents\GitHub\demography_database-master
virtualenv venv
venv\Scripts\activate
```
3. Use pip to install the common requirements:
```
pip install -r requirements\common.txt.
```

> NOTE: If you get an error about being unable to construct wheels for MarkupSafe and SQLalchemy then you must download the wheels manually from these links;
> * [SQLAlchemy-1.0.14-cp27-cp27m-win32.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#sqlalchemy)
> * [MarkupSafe-0.23-cp27-none-win32.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#markupsafe)
>
> Then install them (from within the virtual environment)
> ```
> pip install SQLAlchemy-1.0.14-cp27-cp27m-win32.whl
> pip install MarkupSafe-0.23-cp27-none-win32.whl
> ```
> Also change the requirements in requirements\common.txt to match the download the installed wheels
> * SQLAlchemy==1.0.14
> * MarkupSafe==0.23
> Now rerun the code to install requirements and it should all be ok. However I am still getting error later in set-up due to SQLAlchemy.

## Setting up the virtual environment in Unix

## Setting up the SQL database

1. Install mySQL, php and phpMyAdmin
2. Run all of the above on a local apache server
3. In phpMyAdmin go to _'User Accounts'_, click _'Add user account'_

![create_database](http://i.imgur.com/nx87k15.png)

## Make the Flask app talk to the SQL database
1. Change the config.py file so that the flask app connects to the mySQL database, changing 'password' to the password you set when creating the mySQL database.
```
class DevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = os.environ.get('DEV_DATABASE_URL') or \
        'mysql://demog_compadre:password@localhost/demog_compadre'
```

2. In the console run these scripts:
```
python manage.py db migrate
python manage.py db upgrade
python manage.py db migrate
```
3. Edit the manage.py file so that it loads the correct file to import then run script to import the CSV
```
input_file = UnicodeDictReader(open("app/compadre/compadreFlat3.csv", "rU"))
```
4. In the console run this script
```
python manage.py csv_migrate
```
5. In the python manage.py shell
```
>>> Role.insert_roles
```

6. Go into the Flask app web page and create a user on the website
7. Go onto phpMyAdmin and for the account you have just created change these variables
Role = 2 (to make the account an administrator)
Confirmed = 1 (to act as if you have confirmed your email address whilst the server does not currently send out confirmations emails)

et voila! You should be done and ready to develop!
