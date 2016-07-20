# Guide to setting up a local development server (Windows)

## Requirements:
* Python 2.7
* Apache
* php
* phpMyAdmin
* mySQL
* Apache, php, phpMyAdmin and mySQL can all set up in windows using [AppServ](https://www.appservnetwork.com/en/)

## Setting up Python and virtualenv
1. [Download and install Python 2.7](https://www.python.org/downloads/)
2. Add python to path (My Computer -> Properties -> Advanced system settings -> Environment variables -> Edit... and add the path of your python install)
3. Install setuptools by downloading a script called ez_setup.py from [here](https://bootstrap.pypa.io/ez_setup.py) (save it locally then navigate to the directory where you saved in and run the script then install virtualenv.
```
cd C:\Python27
python ez_setup.py
easy_install virtualenv
```

## Setting up the virtual environment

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

## Setting up the SQL database

4. Install mySQL
5. Install my php
6. Install phpmyadmin
7. Create user in phpmyadmin called demog_compadre, tick boxes for create database and grand permissions

## Make the Flask app talk to the SQL database
8. In command line:
```
python manage.py db migrate
python manage.py db upgrade
python manage.py db migrate
```
9. make sure that in the manage.py file importing the csv correlates with the code (currently compadreflat3)

10. python manage.py csv_migrate

11. python manage.py shell
>>> Role.insert_roles

12. Go into the Flask app
13. Go onto phpmyadmin
Role = 2
Confirmed = 1
