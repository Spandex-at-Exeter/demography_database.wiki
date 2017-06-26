## Making website and database changes to Exeter Server ##
####Note - remember for all these commands, sudo access is required, if you do not have sudo permissions on the demography.ex.ac.uk server, these commands will not work. If you need to apply any changes and need sudo access please contact myself at demographydatabase@gmail.com alongside Dave and M D at the following email - lifecycle@exeter.ac.uk ####

1. SSH into user-name@144.173.19.59

2. Git pull new changes into temp folder

```
cd /var/www/temp/demography_database
git pull
```

As this is not the initial deployment, we need to move the bits we need into the demography-database directory located in the html folder without disrupting those files that are different to the github.

3. Copy non-config updated files from /var/www/temp/demography_database across into /var/www/html/demography-database (be careful that you don't copy config files across, configuration is different between local set-up and server set-up - check differences and add bits you need using a text editor for example nano) 


```
cd /var/www/temp/
sudo mkdir <ddmmYYYY>
cp -r /var/www/html/demography-database/ /var/www/temp/<ddmmYYYY>
```
This makes a copy of the server as it currently is, in case the update doesn't do well on the server and you want to revert changes. This means we can copy most of the new stuff from Git and then pull anything from this temporary copy into the html/demography-database to get things working.

1. Copy the main app folder and manage.py file (first remove existing folder as centOS doesn't like to overwrite stuff):
```
cd /var/www/html/demography-database
rm -rf app/
cp -rf /var/www/temp/demography_database/app/ /var/www/html/demography-database/app/
rm -r manage.py
cp /var/www/temp/demography_database/manage.py /var/www/html/demography-database/
```

2. Copy the google auth stuff back onto server:
```
cd app
rm -r google_auth_class.py
cp /var/www/temp/<ddmmYYY>/demography-database/app/google_auth_class.py /var/www/html/demography-database/app/
rm -r auth/
cp /var/www/temp/<ddmmYYY>/demography-database/app/auth/ /var/www/html/demography-database/app/
```

3. Copy the config file back onto server (if you deleted them, if just app folder no need to do this stage):
```
cp /var/www/temp/<ddmmYYYY>/demography-database/config.py /var/www/html/demography-database/
cp /var/www/temp/<ddmmYYYY>/demography-database/demography-database.wsgi /var/www/html/demography-database/
```

3b. Copy any new requirements across 
```
rm -r /var/www/html/demography-database/requirements.txt
cp /var/www/temp/demography_database/requirements.txt /var/www/html/demography-database/
```

If all of your changes are purely front-end (follow step 4 only). If changes are back-end and front-end skip step 4 and continue below:

4. Once you have everything you need copied across we need to restart apache:
 
```
service httpd restart
sudo apachectl restart
```

5. First we need to drop the current database (note this can take 30 minutes to several hours):

  * Log-in to PhPMyAdmin on 144.173.19.59/phpmyadmin 
  * Once logged in - click on databases, demog_compadre, drop database, click continue you are sure you want to drop it (let this happen and come back to it in an hour or more)
  * Log back in to PhPMyAdmin on 144.173.19.59/phpmyadmin and check no database called "demog_compadre exists"
  * Create a new database called demog_compadre with UTF type - UTF-8 general ci 
  * Go back to the terminal database folder and remove the migrations folder
```
cd /var/www/html/demography-database
rm -r migrations/
```

6. We need to re-deploy the database, to do this we need to load the virtual environment check all the requirements are installed and re-initalise flask
 1. Load virtual environment (it is named demography-database)
```
source demography-database/bin/activate
```
 2. Check all requirements are installed, numpy almost always needs re-installing
```
pip install -r requirements/common.txt
sudo pip install numpy python-dateutil pytz pyparsing six --force-reinstall --upgrade
```
 3. Re-initalise flask
```
cd mitsuhiko-flask-sqlalchemy-cd9d002/
python setup.py install
```

7. If all of this has worked successfully using sudo access (fingers crossed) we can now return to the main demography-database directory and deploy the data

```
cd ..
python manage.py deploy
```

8. After deployment has completed - re-start apache 
```
apachectl restart
```
