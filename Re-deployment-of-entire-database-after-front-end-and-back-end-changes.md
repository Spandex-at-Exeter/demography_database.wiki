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
????
```

If all of your changes are purely front-end (follow step 4 only). If changes are back-end and front-end skip step 4 and continue below:

4. Once you have everything you need copied across we need to restart apache:
 
```
service httpd restart
apachetl restart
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
 2. Check all requirements are installed
```
pip install -r requirements/common.txt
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
apachetl restart
```
