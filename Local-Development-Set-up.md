# Quick set-up
(if you've already got everything installed)

Windows:
If using appserv you may need to press the windows key, type "apache start" and press enter
Command prompt
```
cd demography_database
venv\Scripts\activate
python manage.py runserver
```
deactivate venv with `deactivate`

Unix:
```
cd demography_database
source venv\bin\activate
python manage.py runserver
```
deactivate venv with `deactivate`

# Guide to setting up a local development server

> Quoted sections like these are for clarification or troubleshooting if errors occur.

## Requirements:
* Python 2.7
* Apache
* php
* phpMyAdmin
* mySQL

Apache, php, phpMyAdmin and mySQL can all set up in Windows using [AppServ](https://www.appservnetwork.com/en/), it's super easy.

Apache, php and mySQL installation information for Linux [here](http://howtoubuntu.org/how-to-install-lamp-on-ubuntu) and phpMyAdmin [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-16-04)

If you have a Mac, installation information is [here](https://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/)

## Setting up Python and virtualenv in *Windows*
* [Download and install Python 2.7](https://www.python.org/downloads/)
* Add python to path (My Computer -> Properties -> Advanced system settings -> Environment variables -> Edit... and add the path of your python install)
* Install setuptools by downloading a script called ez_setup.py from [here](https://bootstrap.pypa.io/ez_setup.py) (save it locally then navigate to the directory where you saved in and run the script then install virtualenv.)
```
cd C:\Python27
python ez_setup.py
easy_install virtualenv
```

## Setting up Python and virtualenv in *Unix*

* Install  dependencies:
```
sudo apt-get install build-essential checkinstall
sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
```
* Then download using the following command:
```
cd ~/Downloads/
wget http://python.org/ftp/python/2.7.5/Python-2.7.5.tgz
```
* Extract and go to the dirctory:
```
tar -xvf Python-2.7.5.tgz
cd Python-2.7.5
```
* Install:
```
./configure
make
sudo checkinstall
```

## Setting up the virtual environment in *Windows* 

* Clone repository from Github by either downloading it as a zip, using Github desktop or through git on the command line.
* In command prompt navigate into the directory (adapt code below navigate to where you cloned the repo to), create virtual environment and start the virtual environment:
```
cd C:\Users\Simon\Documents\GitHub\demography_database-master
virtualenv venv
venv\Scripts\activate
```
* Use pip to install the common requirements:
```
pip install -r requirements\common.txt
```

> If you get an error about being unable to construct wheels for MarkupSafe and SQLalchemy then you must download the wheels manually from these links;
> * [SQLAlchemy-1.0.14-cp27-cp27m-win32.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#sqlalchemy)
> * [MarkupSafe-0.23-cp27-none-win32.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#markupsafe)
>
> Then install them (from within the virtual environment)
> ```
> pip install SQLAlchemy-1.0.14-cp27-cp27m-win32.whl
> pip install MarkupSafe-0.23-cp27-none-win32.whl
> ```
> Also change the requirements in requirements/common.txt to match the download the installed wheels
> * SQLAlchemy==1.0.14
> * MarkupSafe==0.23
> Now rerun the code to install requirements.
> (This may no longer be an issue)

## Setting up the virtual environment in *Unix*

* Install git:
```
sudo apt-get update
sudo apt-get install git
```
* Clone repository:
```
git clone https://github.com/sargentfrancesca/demography_database
```
* Install pip (on ubuntu 16.04 it says it is not most recent version however a check with 'pip --version' shows that it the most recent, a known [error](https://github.com/pypa/pip/issues/3776)) and install virtualenv:
```
sudo apt-get install python-pip
sudo pip install virtualenv
```
Navigate to the directory, create the virtual environment, activate it and download all required modules:
```
cd demography_database
virtualenv venv
source venv/bin/activate
pip install -r requirements/common.txt
```

## Setting up the SQL database *Unix* + *Windows*

* Install mySQL, php and phpMyAdmin + local apache server, known in linux speak as a LAMP stack, full ubuntu tutorial [here](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04) and phpMyAdmin [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-12-04) or if on windows use [AppServ](https://www.appservnetwork.com/en/).
* Log into phpMyadmin from http://localhost/phpmyadmin/ with username = root and password as created in set-up.
* In phpMyAdmin go to _'User Accounts'_, click _'Add user account'_
* Fill in the fields as shown below:

![create_database](http://i.imgur.com/nx87k15.png)

* Ignore all the other tick boxes at the bottom and press `go`

## Make the Flask app talk to the SQL database *Unix* + *Windows*

* Change the config.py file so that the flask app connects to the mySQL database, changing 'password' to the password you set when creating the mySQL database.
```
class DevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = os.environ.get('DEV_DATABASE_URL') or \
        'mysql://demog_compadre:password@localhost/demog_compadre'
```

## Migrating the database from a flat CSV into mySQL *Unix* + *Windows*

* Remove the migrations folder either deleting it from explorer/finder or by in bash with:
`rm -r migrations/`

* On phpMyAdmin, drop the database, and then make a new one with the name `demog_compadre`
* On the Operations tab for the *whole* database, make sure the `utf8_general_ci` is the collation
* Run this script to initialise the database in mySQL
```
python manage.py db init
```
* Migrate the structure of the database into mySQL using these three lines of code (type into console one by one):
```
python manage.py db migrate
python manage.py db upgrade
python manage.py db migrate
```

> NOTE: If you get _ImportError: No module named MySQLdb_ you need to add `MySQL-python==1.2.5` to the requirements (requirements/common.txt) and run the following scripts:
> In unix only:
> ```
> sudo apt-get install libmysqlclient-dev
> ```
> then in Windows and Unix
> ```
> pip install -r requirements/common.txt
> ```
> However in Windows if you still have the error `Failed building wheel for MySQL-python` then you will have to run this line, the file should already be in the repo
> ```
> pip install requirements\MySQL_python‑1.2.5‑cp27‑none‑win32.whl
> ```
> Re run 
> ```
> pip install -r requirements/common.txt
> ``` 
> to make sure everything is installed

> If you get `_OSError: [Errno 2] No such file or directory: 'migrations/versions'_` or `WindowsError: [Error 3] The system cannot find the path specified: 'migrations\\versions/*.*'` (depending on operating system) you will need to create an empty folder called 'versions' in the migrations folder.

* Migrate the meta-tables into mySQL
```
python manage.py migrate_meta
```

* Go onto phpMyAdmin > demog_compadre > user and on the insert tab:
```
email address: lifecycle@exeter.ac.uk
username: admin
role_id: 2
password: toaster (select as md5 on the function dropdown)
confirmed: 1
institute_id: 2
institute_confirmed: 1
```
Then press `go`

* Finally, migrate all the data from the database into the mySQL database (this takes a while) by running: 
* `python manage.py migrate_compadre` for just COMPADRE
* `python manage.py migrate_comadre`for just COMADRE
* `python manage.py migrate_all` for both COMPADRE and COMADRE (**recommended**) 

## Installing flask-SQLAlchemy development version

* Visit this link: [Flask-SQLAlchemy-dev](http://github.com/mitsuhiko/flask-sqlalchemy/zipball/master#egg=Flask-SQLAlchemy-dev) in your browser it should download a zip file. Unzip the folder, and move it to demography_database (can be done in Finder)

* In your terminal, navigate to your demography_database folder and activate the virtualenv. This might be something along the lines of (depending on your operating system)...
```
cd ~/Sites/demography_database
	source bin/activate
```
* This will ensure that the dependency we are about to install will be installed correctly to our environment.

* In your terminal, navigate to the unzipped folder. This is likely to be something along the lines of... (depending on your operating system)
```
cd mitsuhiko-flask-sqlalchemy-cd9d002/
```
* Finally, run the setup.py script
```
python setup.py install
```
* The dev version of Flask-SQLAlchemy should now be installed to your environment

* Then get into the virtual environment and run

```
python manage.py version_current
```

## Running the server *Unix* + *Windows*

* Now you can launch the app with:
```
python manage.py runserver
```
* Go into the Flask app web page (the terminal will state the address the server is running on eg. http://127.0.0.1:5000/) and log in using the user we created before email: lifecycle@exeter.ac.uk, pw:toaster

* Now the database is up and running!

## To exit the server and virtual environment *Unix* + *Windows*

* To exit the running server, press CTRL + C 

* To exit the virtual environment within your terminal, please use:

```
deactivate
```