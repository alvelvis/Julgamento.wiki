In order to deploy Julgamento using Ubuntu/Apache2, run the following commands in the web server console:

1) Install Apache2:

```
$ sudo apt-get update
$ sudo apt-get install apache2
```

2) Clone Julgamento repository in `/var/www`:

```
$ cd /var/www
$ sudo git clone https://github.com/alvelvis/Julgamento --recursive
```

3) Install the needed packages and give the golder permission to Apache:

```
$ cd Julgamento
$ sudo sh install_julgamento.sh
$ sudo chown www-data .
```

3) Configure Julgamento virtual host inside Apache2, creating a new file and pasting the text that follows the command inside it (Shortcuts: Ctrl+W inside `nano` editor to search, Ctrl+X to save the file). Remember to edit the line `ServerName`.

```
$ sudo nano /etc/apache2/sites-available/julgamento.conf
```

```
<VirtualHost *:80>
    ServerName julgamento.comcorhd.ga
    DocumentRoot /var/www/Julgamento

    WSGIDaemonProcess julgamento threads=5 python-home=/var/www/Julgamento/.julgamento
    WSGIScriptAlias / /var/www/Julgamento/wsgi.py

    <Directory /var/www/Julgamento>
        WSGIProcessGroup julgamento
        WSGIApplicationGroup %{GLOBAL}
        WSGIScriptReloading On
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>
```

4) Activate the newly created virtual host:

```
$ sudo a2ensite julgamento
```

5) Install and activate the `wsgi` mod:

```
$ sudo apt-get update
$ sudo apt-get install libapache2-mod-wsgi-py3
$ sudo a2enmod wsgi
```

6) Start Apache2:

```
$ sudo service apache2 start
```

## Optional: Apache2 authentication

In case you want to activate an authentication step so that only known users will have access to Julgamento, run the following commands:

1) Download Apache2 authentication package:

```
$ sudo apt-get update
$ sudo apt-get install apache2 apache2-utils
```

2) Create the first user credentials, changing the "USERNAME" in the command below:

```
$ sudo htpasswd -c /etc/apache2/.htpasswd USERNAME
```

3) To add new users, run the following command for each user, changing the "USERNAME":

```
$ sudo htpasswd /etc/apache2/.htpasswd USERNAME
```

4) Edit Julgamento virtual host file, adding the text that follows the command inside the `<Directory /var/www/Julgamento>` block (Shortcuts: Ctrl+W inside `nano` editor to search, Ctrl+X to save the file):

```
$ sudo nano /etc/apache2/sites-available/julgamento.conf
```

```
AuthType Basic
AuthName "Restricted Content"
AuthUserFile /etc/apache2/.htpasswd
Require valid-user
```

5) Restart Apache2:

```
$ sudo service apache2 restart
```
