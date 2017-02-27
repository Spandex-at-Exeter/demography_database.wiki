To increase longevity of the project, the database is now currently deployed on a CentOS server, and runs the Flask framework within a Virtual Environment. CentOS is a free clone of Red Hat Enterprise Linux, which has the distinction of being the most widely-supported distribution in corporate IT.

If you want to read more about the pros of CentOS and how it compares to Linux, read here:

https://www.futurehosting.com/blog/what-is-the-difference-between-centos-and-ubuntu-server/

### Original Deployment of Server ###

These are instructions for deploying on a server, and includes general web deployment tasks.

1. The LAMP stack. Digital Ocean provides fantastic instructions for this:

https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7

2. PHPMyAdmin. We have found PHPMyAdmin particularly valuable for database tasks. Digital Ocean again provides instructions for this:

https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-apache-on-a-centos-7-server

3. Python 2.7, Epel, PIP & VirtualEnv

```
yum install epel-release
yum install python-pip
yum install python-devel
yum groupinstall "development tools"
```

Note: It is recommended that you install maria-db instead of mySQL db, they are almost the same. For more information, see: https://seravo.fi/2015/10-reasons-to-migrate-to-mariadb-if-still-using-mysql

```
yum install maria-db devel
```

4. Install mod_wsgi on apache
```
?
```