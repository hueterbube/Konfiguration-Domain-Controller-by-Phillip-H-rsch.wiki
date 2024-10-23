To install Apache 2 and create a PHP site

1. Install Apache 2

>sudo apt update
>sudo apt install apache2 -y

Verify Apache is running:

>sudo systemctl status apache2
>sudo systemctl start apache2

To ensure Apache runs on boot:

>sudo systemctl enable apache2

2. Install PHP

>sudo apt install php libapache2-mod-php php-mysql -y

Verify PHP installation:

>php -v

(3. Configure Apache to Prioritize PHP
By default, Apache may not load PHP files first. Configure Apache to prioritize index.php:

Edit the Apache configuration file:

bash
Code kopieren
sudo nano /etc/apache2/mods-enabled/dir.conf
Ensure the line that starts with DirectoryIndex is:

bash
Code kopieren
DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
Save and exit the file (press CTRL + X, then Y, and Enter).

Restart Apache to apply the changes:

bash
Code kopieren
sudo systemctl restart apache2)


4. Create a PHP Website

Navigate to the web root directory:

>cd /var/www/html

Create a index.php file:

>sudo nano index.php

Add the following PHP code to the file:

<?php
    echo "Hello, World! This is a PHP site.";
?>


5. Test the PHP Site

http://your_server_ip

6. Configure Firewall (Optional)
If you have a firewall enabled, allow HTTP and HTTPS traffic:

>sudo ufw allow 'Apache Full'
