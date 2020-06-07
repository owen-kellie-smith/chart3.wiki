# If you are on Windows

Use https://xampp.site/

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





