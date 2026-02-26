## Before Installation

Make sure you install the latest package versions by updating system packages if you are running this script on a fresh Ubuntu machine.

```
sudo apt update && sudo apt -y upgrade
```
### ⚠️ Important!
Do not run this script as root as it will fail when setting up the site. If your VPS default user is root, create a non-root user by following these steps:
create a non-root user by following these steps:

1. Create a new user (frappe)

```
sudo adduser frappe
```

```
Full Name []: frappe
Room Number []:
Work Phone []:
Home Phone []:
Other []:
Is the information correct? [Y]
```


2. Add the user to sudoers:

> ```
> usermod -aG sudo frappe
> ```
**OR**

2. To manually add a user to the sudoers file, follow these steps:

> 1. Switch to Root User:
> ```
> su root
> ```

> 2. Edit Sudoers File:
> ```
> visudo
> ```

> 3. Add User Entry: Add the following line under the user privilege specification:
> ```
> frappe ALL=(ALL:ALL) ALL
> ```

> 4.Save and Exit: Press CTRL+X, then Y, and Enter to save and exit.


3. Switch to frappe user:
```
su frappe
```

4. Ensure you're on created user's home directory:
```
cd /home/frappe
```


Continue with the next steps below.

## Installation Steps

1. Clone the Repository:
```
git clone https://github.com/flexcomng/erpnext_quick_install.git
```

2. Navigate to the folder:
```
cd erpnext_quick_install
```

3. Make the script executable:
```
chmod +x erpnext_install.sh
```

4. Run the script:
```
source erpnext_install.sh
```

### Add ssl certificate path in site_config.json file

1. Open config file:
```
nano sites/[your site name]/site_config.json
```

2. Add below lines :
```
 "ssl_certificate": "/etc/letsencrypt/live/[your site name]/fullchain.pem",
 "ssl_certificate_key": "/etc/letsencrypt/live/[your site name]/privkey.pem",
```

3. Run below commands one by one:
```
bench setup nginx
sudo service nginx start
sudo service nginx reload
```

### set timezone

```
timedatectl list-timezones
sudo timedatectl set-timezone Asia/Riyadh
timedatectl
``` 

### create swap space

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

### allow port
```
sudo ufw allow 22,25,143,80,443,3306,3022,8000/tcp
sudo ufw enable
```

### renew ssl

1. switch to root user
```
su root
```

2. edit cron file
```
crontab -e
```

3. add below commands
```
MAILTO="nafea3349891@gmail.com,comtecherp@gmail.com,admin@greycube.in"
# run at 1:30 early morning saudi arabia time(CEST) on 1st and 3rd friday of every month
30 1 1-7 * * [ $(date +\%u) = 5 ] && sudo service nginx stop && sudo certbot renew && sudo service nginx start
30 1 15-21 * * [ $(date +\%u) = 5 ] && sudo service nginx stop && sudo certbot renew && sudo service nginx start
```





***

## Drop Site Steps

1. Go To Bench
```
cd frappe-bench/
```

2. Drop Site
```
bench drop-site site-name
```

3. Delete SSL CERTIFICATE
```
sudo certbot delete --cert-name site-name
```

4. once deleted need to run bench setup nginx
```
sudo service nginx stop
bench setup nginx
sudo service nginx start
sudo service nginx reload  <-- **donot forget**
```