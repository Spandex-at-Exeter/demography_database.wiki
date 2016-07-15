# Guide to setting up a local development server (Windows)

## Requirements:
* Python with Pip
* Appserv (Apache, php, phpMyAdmin, mySQL)

## Setting up Python and virtualenv
1. [Download and install Python 2.7](https://www.python.org/downloads/)
2. Add python to path (My Computer -> Properties -> Advanced system settings -> Environment variables -> Edit... and add the path of your python install)
3. Install setuptools by downloading a script called ez_setup.py from [here](https://bootstrap.pypa.io/ez_setup.py) (save it locally then navigate to the directory where you saved in and run the script, for example I saved in the Python27 directory:
```
cd C:\Python27
python ez_setup.py
```
3. Install virtualenv
```
easy_install virtualenv
```
3. install pip


## Setting up the server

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

4. install mysql
5. install my php
6. install phpmyadmin (use appserv)
7. create user in phpmyadmin called demog_compadre, tick boxes for create database and grand permissions
8. in python:
python migrate.py db migrate
python migrate.py db migrate
python migrate.py db migrate
9. make sure that in manage.py the file name for importing the csv correlates with the code (currently compadreflat3)
10. python manage.py csv_migrate
11. python manage.py shell
>>> Role.insert_roles
12. Go onto the local host 5000 thing and make a user
13. Go onto phpmyadmin
Role = 2
Confirmed = 1
