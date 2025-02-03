**set timezone**
```
timedatectl list-timezones
sudo timedatectl set-timezone Asia/Riyadh
timedatectl
```

**create swap space**
```
free -h
sudo fallocate -l 6G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
free -h
sudo cp /etc/fstab /etc/fstab.bak
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
sudo nano /etc/sysctl.conf
vm.swappiness=10
vm.vfs_cache_pressure=50
```
**allow port**
```
sudo ufw allow 22,25,143,80,443,3306,3022,8000/tcp
sudo ufw enable
```
**update software**
```
sudo apt update && sudo apt -y upgrade
```
**create frappe user**
```
sudo adduser frappe
usermod -aG sudo frappe
su frappe
cd /home/frappe/
```

**install git**
```
sudo apt-get install git -y
```

**clone script**
```
git clone https://github.com/ashish-greycube/erpnext_quick_install.git
cd erpnext_quick_install
chmod +x erpnext_install.sh
source erpnext_install.sh
```

**mariadb setup**
```
sudo nano /etc/mysql/my.cnf
```
```
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
innodb_log_file_size = 2G
innodb_log_buffer_size = 512M
innodb_strict_mode=0

[mysql]
default-character-set = utf8mb4
max_allowed_packet = 2G
```
```
sudo service mysql restart
```
**renew ssl**
switch to root user
```
crontab -e
```
```
MAILTO="nafea3349891@gmail.com,comtecherp@gmail.com,admin@greycube.in"
# run at 1:30 early morning saudi arabia time(CEST) on 1st and 3rd friday of every month
30 1 1-7 * * [ $(date +\%u) = 5 ] && sudo service nginx stop && sudo certbot renew && sudo service nginx start
30 1 15-21 * * [ $(date +\%u) = 5 ] && sudo service nginx stop && sudo certbot renew && sudo service nginx start
```

**restore dump**
```
bench --site xtc.greycube.in  restore /home/frappe/20230414_172124-xtc_greycube_in-database.sql.gz --with-public-files /home/frappe/20230414_172124-xtc_greycube_in-files.tar --with-private-files /home/frappe/20230414_172124-xtc_greycube_in-private-files.tar
```



