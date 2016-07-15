# Guide to setting up a local development server (in Windows)

## Requirements:
* Python with Pip
* Appserv (Apache, php, phpMyAdmin, mySQL)

##Setting up python and Pip
1. Download and install python


## Setting up the server

1. Get repository from git
2. In command prompt navigate into the directory eg.
```
cd C:\Users\Simon\Documents\GitHub\demography_database
```
3. use pip to install all the common requirements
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
