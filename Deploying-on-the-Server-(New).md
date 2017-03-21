To increase longevity of the project, the database is now currently deployed on a CentOS server, and runs the Flask framework within a Virtual Environment. CentOS is a free clone of Red Hat Enterprise Linux, which has the distinction of being the most widely-supported distribution in corporate IT.

If you want to read more about the pros of CentOS and how it compares to Linux, read here:

https://www.futurehosting.com/blog/what-is-the-difference-between-centos-and-ubuntu-server/

### Original Deployment of Server ###

**Step 1: Set up Github SSH**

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

FYI - If one of the CDO's or yourself pushes a change to the database you will need to git pull to update the exeter server and then copy across the files that have changes into demography-database (/var/www/html/demography-database). For example, if a change has been applied to models.py you could do the following:

```
cd /var/www/temp
git pull
cp /var/www/temp/demography_database/app/models.py /var/www/html/demography-database/app
```
Note - you will want to delete the original models.py and make sure there are not two copies

**Now all the local website data is on the server ready to be used in deployment. Please follow the steps below.** 

These are instructions for deploying on a server, and includes general web deployment tasks.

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

Create a VirtualEnvironment for the project (here it is named demography-database), activate it, then use PIP to recursively install the requirements.

```
virtualenv demography-database
source demography-database/bin/activate
pip install -r requirements.txt
```

Note: It is recommended that you install maria-db instead of mySQL db, they are almost the same. For more information, see: https://seravo.fi/2015/10-reasons-to-migrate-to-mariadb-if-still-using-mysql

```

```

5. Install the Dev version of Flask SQL-Alchemy, and return to the project root.

cd mitsuhiko-flask-sqlalchemy-cd9d002/
python setup.py install
cd ..

**6. Install mod_wsgi on apache**
```
sudo yum install httpd mod_wsgi
```

Now we can configure Apache as a front end. Client connections that it receives will be translated into the WSGI format that the flask application expects using the mod_wsgi module. 

Create a wsgi file in the root directory /var/www/html/demography-database

```
touch demography_database.wsgi
nano demography_database.wsgi
```

To configure the WSGI pass, we'll need to create a new configuration file that defines the WSGI pass. Copy and paste the example code from [this file](https://github.com/sargentfrancesca/demography_database/wiki/Example-wsgi-file-for-Server) and copy it into the demography_database.wsgi file you created. The `PROJECT_DIR` must match the directory of your project (in this case demography-database). You can use the `pwd` command in the shell to find this. Use `Ctrl + X` and `y` to exit and save your changes.

The wsgi file activates the VirtualEnvironment permanently, so the project can run, whilst keeping its requirements contained.

7. Change the ownership & user group of the folder to `www-data`

        cd ..
        chown www-data:www-data demography_database
```
sudo systemctl start httpd
```

7. Install OAuth2 - Python package to work with Google Authentication

```
pip install oauth2
pip install --upgrade oauth2client
```

8. Install Google-API-Python-Client?
```
pip install --upgrade google-api-python-client
```

###Setting up the COMPADRE user on the server 
###

### Accessing server to push new changes - need to be on Exeter Ethernet ###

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