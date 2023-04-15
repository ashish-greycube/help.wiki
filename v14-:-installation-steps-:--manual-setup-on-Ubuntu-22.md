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

```

**Add frappe user**
```sh
sudo adduser frappe
usermod -aG sudo frappe
su frappe
cd /home/frappe/

sudo apt-get install redis-server

sudo apt install curl
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile
nvm install node

sudo apt-get install npm
sudo npm install -g yarn

sudo apt-get install xvfb libfontconfig wkhtmltopdf
[Again run sudo apt-get install redis-server by frappe user. so it will be like as below:]
frappe@vmi790538:~$ sudo apt-get install redis-server

sudo -H pip3 install -I frappe-bench
bench init --frappe-branch version-14 frappe-bench
cd frappe-bench/
chmod -R o+rx /home/frappe/

bench get-app --branch version-14 erpnext
bench get-app payments
bench get-app hrms

bench new-site site1.local --db-name site1db
bench --site site1.local enable-scheduler
bench --site site1.local set-maintenance-mode off
sudo bench setup production frappe
bench config dns_multitenant on
bench setup nginx
bench restart
sudo supervisorctl restart all
```
```
only if required
sudo nano /etc/supervisor/supervisord.conf
chmod=0760
chown=frappe:frappe
sudo supervisorctl reload
```

**SSL Setup**
[SSL Steps](https://github.com/jigneshpshah/greycube_helpmanual/wiki/SSL-installation-via-certbot)