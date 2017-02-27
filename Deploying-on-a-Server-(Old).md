# Deploying on a Server

The database is currently deployed on a BioLinux server, and runs the Flask framework within a Virtual Environment. BioLinux is a distro of Ubuntu, and works optimally for the project. Generally, this project has been optimised for Linux, so a Linux deployment is recommended. These are instructions for deploying on a server, and includes general web deployment tasks.

## Server Requirements

1. The LAMP stack. Digital Ocean provides [fantastic instructions](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) for this.
2. PHPMyAdmin. We have found PHPMyAdmin particularly valuable for database tasks. Digital Ocean again [provides instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-12-04) for this.
3. Python 2.7.
4. PIP & VirtualEnv

MAC - Ubuntu 14
```
        sudo apt-get install python-pip python-dev build-essential 
        sudo pip install --upgrade pip
        sudo pip install --upgrade virtualenv
```
or

Centos OS - For more information, please see deploying to server (new) wiki page here: https://github.com/Spandex-at-Exeter/demography_database/wiki/Deploying-on-the-Server-(New)
```
yum install epel-release    
yum install python-pip 
yum install python-devel
yum install --upgrade yum
yum install --upgrade virtualenv
yum groupinstall “development tools”
yum install maria-db devel


```

demography-database - virtual environment, so to load the virtual environment from the server I need to use

```
demography-database/bin/activate 
```

```
/var/www/html/demography-database 
```

```
pip install Oauth2
```

## Downloading the project
The GitHub repository for the project is available [here](https://github.com/sargentfrancesca/demography_database).

1. Using git, clone the project into `/var/www/html`. You will need to set up ssh keys for this, [help is here](https://help.github.com/articles/connecting-to-github-with-ssh/).    
    
        cd /var/www/html/
        git clone git@github.com:sargentfrancesca/demography_database.git


2. Create a VirtualEnvironment for the project, activate it, then use PIP to recursively install the requirements.

        virtualenv demography_database
        cd demography_database
        source bin/activate
        pip install -r requirements.txt

3. Install the Dev version of Flask SQL-Alchemy, and return to the project root.

        cd mitsuhiko-flask-sqlalchemy-cd9d002/
        python setup.py install
        cd ..

4. In PHPMyAdmin (usually located at *yourserver.com/phpmyadmin*), create a User called `demog_compadre`, with all privileges granted, and create a database alongside it. The collation of that database _must_ be `utf_general_ci`. These options are available under *Users > add User*, the collation of the database can be changed under the database's *Operations* tab.

5. Create a `config.py` file in the root of the project, and use nano to edit it - 

        touch config.py
        nano config.py

    then copy + paste the codeblock from [here](https://github.com/sargentfrancesca/demography_database/wiki/Example-config.py-file), being sure to change the `SQLALCHEMY_DATABASE_URI` in `DevelopmentConfig(Config)` to match your MySQL credentials. We use the demog_compadre user as opposed to root for security.
        
        'mysql://demog_compadre:mysql_password@localhost/demog_compadre'

    press `Ctrl + X` to exit and type `y` to save.

6. Create a `demography_database.wsgi` file in the root of the project

        touch demography_database.wsgi
        nano demography_database.wsgi

    And copy and paste the example code from [this file](https://github.com/sargentfrancesca/demography_database/wiki/Example-wsgi-file-for-Server). The `PROJECT_DIR` must match the directory of your project. You can use the `pwd` command in the shell to find this. Use `Ctrl + X` and `y` to exit and save your changes.

    The wsgi file activates the VirtualEnvironment permanently, so the project can run, whilst keeping its requirements contained.

7. Change the ownership & user group of the folder to `www-data`

        cd ..
        chown www-data:www-data demography_database

## Setting up the Virtual Host.

In order to be able to access the project as a website through a domain name or subdomain, we must set up a Virtual Host. In short, Apache Virtual Host `.conf` files direct server requests to the correct place.

1. Navigate to the apache `sites-available` folder, create a `demography.conf` file, and open nano to edit it.

        cd /etc/apache2/sites-available/
        touch demography.conf
        nano demography.conf

2. Copy and paste the [example VirtualHost config file](https://github.com/sargentfrancesca/demography_database/wiki/Example-VirtualHost-file-for-Server) contents into the editor.

        ...
        ServerName domainname.com #If you have set a domain name to point to the server, ie demography.exeter.ac.uk
        ServerAlias aliasname.com #If you have an alternative domain name or subdomain for the project
        ....
        DocumentRoot /var/www/html/demography_database #This must be the project root
        ...
        ErrorLog ${APACHE_LOG_DIR}/demography-error.log #This will be where you can find the project error logs

    *Important:* Preserve the example file's directory listing formatting, such as trailing slashes.
    
    Save and exit nano.

3. Navigate to the apache `sites-enabled` folder, and create a symbolic link to your `demography.conf` file.

        cd ../sites-enabled
        ln -s ../sites-available/demography.conf demography.conf

    You can then use `ls -la` to list the contents of the directory to ensure that the symbolic linking was successful. If it is, it will appear blue and display the file it links to.

        lrwxrwxrwx 1 root root   34 Dec 16  2015 demography.conf -> ../sites-available/demography.conf

4. Restart the Apache server, and navigate to the domain/subdomain you declared in VirtualHosts in your browser.  Hopefully, you will reach a **500 Server Error**. In this instance, this error is good, as it means the routing is correct. If not, check the configuration above is correct, and check your Apache error logs (`/var/log/apache2/error.log` for general, `/var/log/apache2/demography.conf` for project specific).

        sudo service apache2 restart

## Migrating the Data

Now that we know that we are serving the project to the client, we can migrate the data. 

1. Run the MySQL Deployment command.

        cd /var/www/html/demography_database
        source bin/activate
        python manage.py deploy


    The deploy command will take care of initialising the database, migrating the structure, migrating the meta tables, then finally migrating the compadre & comadre CSVs.

After this, when you navigate to the web address, the website should render.  If you are still getting a **500 Server Error**, check your error logs, and ensure that the database details align with config.py.