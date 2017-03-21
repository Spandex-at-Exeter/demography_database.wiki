To increase longevity of the project, the database is now currently deployed on a CentOS server, and runs the Flask framework within a Virtual Environment. CentOS is a free clone of Red Hat Enterprise Linux, which has the distinction of being the most widely-supported distribution in corporate IT.

If you want to read more about the pros of CentOS and how it compares to Linux, read here:

https://www.futurehosting.com/blog/what-is-the-difference-between-centos-and-ubuntu-server/

### Original Deployment of Server ###

### ***Step 1: Set up Github SSH*** #

Setting up github SSH Keys on Remote Server and Git pull into a temporary folder on server and then move across into the demography-database directory set-up later on. The reason for not git-pulling straight into the main directory and deploying is because our local development servers have slightly different config and there are a few hurdles to cross to get everything working well on centOS7 instead of our local environments.

FYI - https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/

1. Set up SSH keys
2. Create a directory called temp on remote server 

```
cd /var/www/
mkdir temp
```

3. Git clone database into temp 
```
cd /var/www/temp
git clone git@github.com:Spandex-at-Exeter/demography_database.git
```

FYI - If one of the CDO's or yourself pushes a change to the database you will need to git pull to update the exeter server and then copy across the files that have changes into demography-database (/var/www/html/demography-database), for more information, please see at the bottom of this page. 

Now all the local website data is on the server ready to be used in deployment. Please follow the steps below.** 
These are instructions for deploying on a server, and includes general web deployment tasks.

### ***Step 2: Install a LAMP Stack and PHPmyAdmin*** # 

1. The LAMP stack. Digital Ocean provides fantastic instructions for this:

https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7

Install apache 
```
yum -y install httpd
systemct1 start httpd.service
systemctl enable httpd.service
```

For more info: https://www.howtoforge.com/apache_php_mysql_on_centos_7_lamp

Install mySQL - aka mariadb
```
yum install maria-db devel
systemctl start mariadb
```
- follow these steps to secure the mysql database : https://mariadb.com/kb/en/mariadb/mysql_secure_installation/

Note: It is recommended that you install maria-db instead of mySQL db, they are almost the same. For more information, see: https://seravo.fi/2015/10-reasons-to-migrate-to-mariadb-if-still-using-mysql

Install PhP
```
yum install php php-mysql
```

- If you know PhP well and want to install some other packages see here for a list of available packages:
```
yum search php-
```

2. PHPMyAdmin. We have found PHPMyAdmin particularly valuable for database tasks. Digital Ocean again provides instructions for this:

https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-apache-on-a-centos-7-server

3. Python 2.7

Please see the following guide to install Python 2.7 on CentOS 7

https://www.digitalocean.com/community/tutorials/common-python-tools-using-virtualenv-installing-with-pip-and-managing-packages

4. Installing Epel, PIP & VirtualEnv

```
yum install --upgrade yum
yum install epel-release
yum install python-pip
yum install python-devel
```

```
yum install --upgrade yum
yum install --upgrade virtualenv
yum groupinstall "development tools"
```

### ***Step 3: Create a `config.py` file in the root (demography-database) of the project, and use nano to edit it*** # 

```
        touch config.py
        nano config.py
```
   
then copy + paste the codeblock from [here](https://github.com/sargentfrancesca/demography_database/wiki/Example-config.py-file), being sure to change the `SQLALCHEMY_DATABASE_URI` in `DevelopmentConfig(Config)` to match your MySQL credentials. We use the demog_compadre user as opposed to root for security.To get more information on the config file please contact the CDO (currently Simon at Sheffield and Danny at Exeter).
        
        'mysql://demog_compadre:mysql_password@localhost/demog_compadre'

    press `Ctrl + X` to exit and type `y` to save.

### ***Step 4: Create a Virtual Environment for the project named demography-database*** #
 
Create a VirtualEnvironment for the project (here it is named demography-database), activate it, then use PIP to recursively install the requirements.

```
virtualenv demography-database
source demography-database/bin/activate
pip install -r requirements.txt
```

### ***Step 5: Install the Dev version of Flask SQL-Alchemy, and return to the project root.*** #

```
cd mitsuhiko-flask-sqlalchemy-cd9d002/
python setup.py install
cd ..
```

### ***Step 6: Install mod_wsgi on apache*** #

Now we can configure WSGI and Apache as a front end. Client connections that it receives will be translated into the WSGI format that the flask application expects using the mod_wsgi module. 

For further information, click [here](http://overskylab.blogspot.co.uk/2014/05/install-flask-with-modwsgi-on-centos-6.html). 

Note - Flask should already be installed from when we previously pip-installed the requirements.

```
sudo yum install httpd mod_wsgi
```

We'll create a file that will serve as the entry point for our application. This will tell our WSGI server using the mod_wsgi module how to interact with the flask application.

1. Create a wsgi file in the root directory /var/www/html/demography-database

```
touch demography-database.wsgi
nano demography-database.wsgi
```

To configure the WSGI pass, we'll need to create a new configuration file that defines the WSGI pass. Copy and paste the example code from [this file](https://github.com/Spandex-at-Exeter/demography_database/wiki/Example-wsgi-file-for-Server) and copy it into the demography-database.wsgi file you created. The `PROJECT_DIR` must match the directory of your project (in this case demography-database). You can use the `pwd` command in the shell to find this. Use `Ctrl + X` and `y` to exit and save your changes.

The wsgi file activates the VirtualEnvironment permanently, so the project can run, whilst keeping its requirements contained.

2. Change the ownership & user group of the folder to `www-data`

```
        cd ..
        chown www-data:www-data demography-database
```

3. Configure Apache to load mod_wsgi module and your project in VirtualHost on centOS this is in: /etc/httpd/conf/httpd.conf

```
cd etc/httpd/conf
nano httpd.conf
```

Please add this [text](https://github.com/Spandex-at-Exeter/demography_database/wiki/Example-httpd.conf-file-for-server) to the appropriate part of your httpd.conf file.

4. Start Apache and check it's working

```
systemctl start httpd
service httpd restart
```

### ***Step 7: Install OAuth2 on http - Python package to work with Google Authentication*** #

1. We have already setup google authentication using an API by following these [steps](https://support.google.com/cloud/answer/6158849?hl=en) to implement google authentication you will need to copy the contents of this google [file](https://github.com/Spandex-at-Exeter/demography_database/wiki/Example-google-auth-file-for-server) into the flask main app, you will need to get the client ID and keys off one of the CDO's or setup your own google project using the following [guide](https://support.google.com/cloud/answer/6158849?hl=en).

```
cd demography-database/app
nano google_auth_class.py
```

2. 
```
pip install oauth2
pip install --upgrade oauth2client
```

3. Install Google-API-Python-Client

```
pip install --upgrade google-api-python-client
```

4. As our server is running on http instead of https we need to edit the google auth flask app file slightly 

```
cd demography-database/app/auth
nano views.py
```

Add the following two lines in views.py near the top of the file underneath where other flask modules are installed:
```
import os 
os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = '1'
```

5. Adjust the google_auth_class.py so it re-directs to demography.ex.ac.uk instead of localhost

``
cd /var/www/html/demography-database/app
nano google_auth_class.py


Adjust the following line ( REDIRECT_URI = 'http://......):
```
REDIRECT_URI = 'http://demography.exeter.ac.uk/auth/oauth2callback'
```
### ***Step 8: Migrating the Data into the Database*** #

Now that we know that we are serving the project to the client, we can migrate the data. 

1. Run the MySQL Deployment command.

        cd /var/www/html/demography_database
        source bin/activate
        python manage.py deploy


    The deploy command will take care of initialising the database, migrating the structure, migrating the meta tables, then finally migrating the compadre & comadre CSVs.

After this, when you navigate to the web address, the website should render.  If you are still getting a **500 Server Error**, check your error logs, and ensure that the database details align with config.py.


### ***Accessing server to push new changes (front-end/ html only) - need to be on Exeter Ethernet*** #

1. Open terminal
2. SSH into server using Exeter Credentials:

```
ssh username@144.173.19.59
```

3. Once logged in accessing the database folder
```
cd /var/www/html/demography-database
```

4. Load the virtual environment 
```
source demography-database/bin/activate
```

5. Check if there are any changes on github and take a note of files with changes
6. Git pull into temp file and copy changes across into demography-database, for example:

If a change has been applied to the home page index.html you could do the following:

```
cd /var/www/temp
git pull
cp /var/www/temp/demography_database/app/templates/index.html /var/www/html/demography-database/app/templates
```
Note - you will want to delete the original index.html and make sure there are not two copies


7. After all changes have been copied across - restart apache
```
service httpd restart
```

### ***Back-end changes!!!! Please Read*** #

Do not make back-end changes without backing-up the entire database as a CSV or mysql dump first!!!! The csv will need to have the same headings as the original csv from which we first deployed the database (if you do not know what they were, please see the long dictionary in manage.py). User areas will need to be saved or users will need to be notified that they will need to re-authenticate via google. Personalised user areas will be lost. 

Note - if changes have been made to both the back-end and front-end you will need to re-deploy the database using the python manage.py deploy command (step 8) and following some of the set-up instructions from initial deploy above.