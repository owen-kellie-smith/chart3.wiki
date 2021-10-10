# Whatever operating system you are on
1. You need to have  PHP + MySQL + Apache installed (e.g. install XAMPP / LAMPP depending on your operating system).
2. Whatever operating system you are on you download the PHP code from https://github.com/owen-kellie-smith/chart3
3. Whatever operating system you are you add your band-specific content to the pdf/ folder, and you import some band-specific .sql to the database.  You get your band-specific content from your band (or you make it up).

# If you are on Windows

Use xampp from https://www.apachefriends.org/download.html

# If you are on a ChromeBook

Enable linux 

https://medium.com/@john.stamp/set-up-chromebook-for-web-development-with-a-build-in-linux-subsystem-crostini-65e946aa23

https://support.google.com/pixelbook/thread/6173134/linux-terminal-does-not-start-anymore-after-update-to-chrome-os-74-stable?hl=en

Download the xampp installer from https://www.apachefriends.org/download.html


Share the downloads folder with linux and run the xampp installer

`cd /mnt/chromeos/MyFiles/Downloads/`

`chmod 755 xampp-linux-x64-7.3.30-0-installer.run `

`sudo ./xampp-linux-x64-7.3.30-0-installer.run `


Change Require local to Require all granted in /opt/lampp/etc/extra/httpd-xampp.conf 
https://stackoverflow.com/questions/21161908/new-xampp-security-concept-access-forbidden-error-403-windows-7-phpmyadmin

`sudo vi /opt/lampp/etc/extra/httpd-xampp.conf `

Stop apache etc and start xampp

`sudo /etc/init.d/apache2 stop`

`sudo /etc/init.d/mysql stop`

`sudo /etc/init.d/proftpd stop`

`sudo /opt/lampp/lampp stop`

`sudo /opt/lampp/lampp start`



Check you can see http://penguin.linux.test/

Edit an alternative test file containing say <?php phpinfo(); 

`cd /opt/lampp/htdocs/`

`sudo vi test.php`

Check you can see http://penguin.linux.test/test.php

Clone the git repo

`cd /opt/lampp/htdocs/`

`sudo git clone https://github.com/owen-kellie-smith/chart3.git`

Set all users to be admins 
`cd chart3/`
`sudo vi include_refsC.php` 

Make the pdf and output folders writeable
`sudo chmod 777 pdf`
`sudo chmod 777 output`

In http://penguin.linux.test/phpmyadmin/ create database chart2 and add SQL (to match mysql-cred.php)

`GRANT ALL PRIVILEGES ON *.* TO 'makeUpAUserName'@'localhost' IDENTIFIED BY 'makeUpASatisfactoryPassword';`

add SQL (to match chart2sql.zip)

`GRANT ALL PRIVILEGES ON *.* TO 'xtsbchart'@'dexter.futurequest.net' IDENTIFIED BY 'makeUpASatisfactoryPassword';`

and import (twice) a local copy of chart2sql.zip.

Copy in the pdfs from local storage

Check you can see http://penguin.linux.test/chart3

# If you are on Linux

To get going on linux, assuming your github project is in ~/chart2 ...

based on https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04
install apache

`sudo apt-get update`

`sudo apt-get install apache2`

`sudo apache2ctl configtest`

get your computer's IP address and add it to the apache configuration file

`sudo apt-get install curl`

`curl http://icanhazip.com`

add ServerName at bottom of apache2.conf using computer's IP

`sudo nano /etc/apache2/apache2.conf`

restart apache

`sudo systemctl restart apache2`

check apache works (you should see a page that says "It works!")

`firefox http:/localhost/`


get mysql

`sudo apt-get install mysql-server`

input root password (make one up)

(Optional, require passwords to be complicated)

`mysql_secure_installation`

Log in to mysql as root

`mysql -u root -p   (then enter root password)`

Within mysql load the chartBlank.sql where chartBlank.sql is tableview specifications for blank database called chart2

`source ~/chart2/sql/chartBlank.sql; `

`GRANT ALL PRIVILEGES ON *.* TO 'makeUpAUserName'@'localhost' IDENTIFIED BY 'makeUpASatisfactoryPassword';`

edit mysql-cred.php to change $username to makeUpAUserName, $password to makeUpASatisfactoryPassword, $database to chart2

install php and restart apache

`sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql`

`sudo systemctl restart apache2`

copy php files to localhost area  

`sudo mkdir /var/www/html/tsb`

`sudo cp -r ~/chart2/* /var/www/html/tsb/`

run in say firefox

`firefox http:/localhost/tsb`

(Maybe) change permissions of /var/www/html/tsb/pdf and /var/www/html/tsb/output (to make them writeable).  There's probably a better way but try

`cd /var/www/html/tsb/`

`sudo chmod +777 pdf`

`sudo chmod +777 output`

refresh firefox

`firefox http:/localhost/tsb`






