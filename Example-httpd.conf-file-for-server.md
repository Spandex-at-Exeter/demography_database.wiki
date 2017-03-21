## httpd.conf text needs adding ##

```
# Supplemental configuration
#
# Load config files in the "/etc/httpd/conf.d" directory, if any.
IncludeOptional conf.d/*.conf
<VirtualHost demography.ex.ac.uk:80>
ServerAdmin webmaster@localhost
DocumentRoot /var/www/html/demography-database
WSGIDaemonProcess demography-database user=apache group=apache threads=5
WSGIScriptAlias / /var/www/html/demography-database/demography-database.wsgi
ServerName demography.ex.ac.uk
<Directory "/var/www/html/demography-database/">
                Options Indexes FollowSymLinks MultiViews
                AllowOverride All
                Order allow,deny
                Allow from all
</Directory>
ErrorLog /var/log/httpd/demography-error.log
RewriteRule ^/phpmyadmin/(.*)$ https://%{HTTP_HOST}/phpmyadmin/$1 [R,L]
RewriteRule ^/phpMyAdmin/(.*)$ https://%{HTTP_HOST}/phpmyadmin/$1 [R,L]
</VirtualHost>
```