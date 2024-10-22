1. Update Your System
>sudo apt update
>sudo apt upgrade -y

2. Install Dependencies
>sudo apt install wget software-properties-common apt-transport-https -y

3. Add Webmin Repository and Key

Add Webmin’s GPG key:
>wget -qO - https://download.webmin.com/jcameron-key.asc | sudo apt-key add -

Add the Webmin repository to your system:
>sudo add-apt-repository "deb http://download.webmin.com/download/repository sarge contrib"

4. Install Webmin

>sudo apt update
>sudo apt install webmin -y

5. Access Webmin
Webmin runs on port 10000 by default. To access it:

Open your web browser and navigate to:
>https://your-server-ip:10000

Log in using your system's root or a sudo-enabled user credentials.

6. Configure Firewall (if needed)
>sudo ufw allow 10000

