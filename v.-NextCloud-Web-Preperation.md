We're going to use NextCloud as a Web Storage Service to serve the Clients.

## 1. NextCloud Installation

Install all required packages:
```
sudo apt install apache2 mariadb-server libapache2-mod-php7.0
sudo apt install php7.0-gd php7.0-json php7.0-mysql php7.0-curl php7.0-mbstring
sudo apt install php7.0-intl php7.0-mcrypt php-imagick php7.0-xml php7.0-zip
```

Download the archieve of the latest Nextcloud Version:
```
wget https://download.nextcloud.com/server/releases/nextcloud-15.0.4.zip
```

Unzip and move the Nextcloud files to `/var/www/` directory:
```
unzip nextcloud-15.0.4.zip
mv nextcloud/ /var/www/nextcloud
chown -R www-data:www-data /var/www/nextcloud
```

Create a new Apache2 site configuration on `/etc/apache2/sites-available/nextcloud.conf`:
```
Alias /nextcloud "/var/www/nextcloud/"
<VirtualHost *:80>
  DocumentRoot /var/www/nextcloud/
  ServerName  localhost

<Directory /var/www/nextcloud/>
  Options +FollowSymlinks
  AllowOverride All

 <IfModule mod_dav.c>
  Dav off
 </IfModule>

 SetEnv HOME /var/www/nextcloud
 SetEnv HTTP_HOME /var/www/nextcloud

</Directory>
</VirtualHost>
```

Enable the new created site:
```
a2ensite nextcloud.conf
```

Enable several Apache modules:
```
a2enmod rewrite
a2enmod env
a2enmod dir
a2enmod mime
```

Now restart Apache:
```
sudo service apache2 restart
```

## 2. Installation Wizard

Nextcloud might confuses you with their mysql user system, so it's best to manually set the database before starting the installation wizard. First, start MariaDB:
```
sudo mysql
```

Make a database called `nextcloud`:
```
CREATE DATABASE nextcloud;
```

Create a user called `admin` and grant all privileges to your recently made database:
```
CREATE USER 'admin'@'localhost'
GRANT ALL PRIVILEGES ON NEXTCLOUD.* to 'admin'@'localhost' identified by 'password';
```

Access `http://<Nextcloud Server IP>/` at your browser to start the installation wizard. Insert the configurations like below:
```
Admin Section
Username -> admin
Password -> password

MySQL Section
Username -> admin
Password -> password
database -> nextcloud
host -> localhost
```

Then click `Finish`