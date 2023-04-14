**Referenece**
```
https://discuss.erpnext.com/t/guide-how-to-install-erpnext-v14-on-linux-ubuntu-step-by-step-instructions/92960
https://github.com/D-codE-Hub/Guide-to-Install-Frappe-ERPNext-in-Ubuntu-22.04-LTS

```

**Root user : install python,mariadb**

```sh
sudo ufw allow 22,25,143,80,443,3306,3022,8000/tcp
sudo ufw enable
sudo apt-get update -y
sudo apt-get upgrade -y
```


```ssh
sudo apt-get install git
sudo apt-get install python3-dev
sudo apt-get install python3-setuptools python3-pip
sudo apt-get install virtualenv
sudo apt install python3.10-venv
```

```ssh
sudo apt-get install software-properties-common
sudo apt install mariadb-server
sudo mysql_secure_installation
# Change the root password? [Y/n]: Y

sudo apt-get install libmysqlclient-dev
sudo nano /etc/mysql/my.cnf
```

```
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```
```sh
sudo service mysql restart
sudo apt-get install redis-server
```

**Add frappe user**
```sh
sudo adduser frappe
usermod -aG sudo frappe
su frappe
cd /home/frappe/

sudo apt install curl
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile
nvm install node

sudo apt-get install npm
sudo npm install -g yarn

sudo apt-get install xvfb libfontconfig wkhtmltopdf

sudo -H pip3 install -I frappe-bench
bench init --frappe-branch version-14 frappe-bench
cd frappe-bench/
chmod -R o+rx /home/frappe/

bench get-app --branch version-14 erpnext
bench get-app payments
bench get-app hrms

bench new-site XX --db-name XX
sudo bench setup production frappe
bench config dns_multitenant on
bench setup nginx
```
```sh


sudo apt-get install git

sudo apt-get install python3-dev python3.10-dev python3-setuptools python3-pip python3-distutils

sudo apt-get install python3.10-venv

sudo apt-get install software-properties-common

sudo apt install mariadb-server mariadb-client

sudo apt-get install redis-server

sudo apt-get install xvfb libfontconfig 

cd /tmp
wget http://nz2.archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2.16_amd64.deb
sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2.16_amd64.deb
wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.focal_amd64.deb
sudo dpkg -i wkhtmltox_0.12.5-1.focal_amd64.deb
sudo cp /usr/local/bin/wkhtmlto* /usr/bin/
sudo chmod a+x /usr/bin/wk*
cd ..

sudo apt-get install libmysqlclient-dev

sudo mysql_secure_installation
# Change the root password? [Y/n]: Y
```

**Edit the MySQL default config file**
```sh
sudo nano /etc/mysql/my.cnf

[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```

```sh
service mysql restart
```


**Instal CURL, Node, NPM and Yarn**
```sh
sudo apt install curl
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash

source ~/.profile

nvm install 16.15.0

sudo apt-get install npm

sudo npm install -g yarn
```


**INSTALL FRAPPE BENCH**
```sh
sudo adduser [frappe-user]
usermod -aG sudo [frappe-user]
su [frappe-user] 
cd /home/[frappe-user]/



# use different versions because latest is breaking
pip install markupsafe==2.0.1
pip install setuptools==59.5.0

sudo pip3 install -I frappe-bench==5.16.1
bench init --frappe-branch version-14 frappe-bench

cd frappe-bench/

chmod -R o+rx /home/[frappe-user]/

bench new-site site1.local

bench get-app payments
bench get-app --branch version-14 erpnext
bench get-app hrms
bench get-app ecommerce_integrations --branch main
# Check if all the apps are correctly downloaded by running bench version --format table

bench --site site1.local enable-scheduler
bench --site site1.local set-maintenance-mode off
sudo bench setup production [frappe-user]
bench setup nginx
sudo supervisorctl restart all
sudo bench setup production [frappe-user]

sudo supervisorctl reload
sudo nano /etc/supervisor/supervisord.conf

chmod=0760
chown=frappe:frappe

sudo supervisorctl reload

bench restart

```

**SSL Setup**
[SSL Steps](https://github.com/jigneshpshah/greycube_helpmanual/wiki/SSL-installation-via-certbot)