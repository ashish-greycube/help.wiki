Go to boot menu:
restart & F12

install ubuntu (create user)
login

Update OS from Software Updater

go to terminal:

usermod -aG sudo <user><br>
sudo apt install git<br>
git clone https://github.com/flexcomng/erpnext_quick_install.git<br>
cd erpnext_quick_install<br>
chmod +x erpnext_install.sh<br>
source erpnext_install.sh<br>

===========   for v15-bench   ===========

select option 3 (version-15)

In Production Setup Question,<br>
Would you like to continue with production install? (yes/no) --> no


```
bench setup requirments
```

Now run,
```
bench start
```

if throws error : No such file or directory: 'yarn'

then run below command : 
```
sudo apt-get update \
  && sudo apt-get install npm \
  && sudo npm install -g yarn
```
===========   for v12-bench   ===========

install python 3.8 and venv (refer wiki --> https://github.com/ashish-greycube/help/wiki/V12-bench-on-system-having-v14)<br>
install and use required node version (12.19.0)

v12-bench created successfully

while creation new site it throws mariadb error<br><br>
sol :<br>
change code in frappe/frappe/database/mariadb/setup_db.py (line 111 --> return True)<br>
create new site

get-app erpnext<br>
install app in site ---> if throws error of numpy:<br><br>
sol :<br>
source env/bin/activate<br>
pip install numpy==1.21.6<br>
deactivate

===========   for v14-bench   ===========

install python 3.10 and venv (use same command as for v12)<br>
node version: 14.19.0<br>
bench created successfully<br>

get-app erpnext<br>
bench new-site demo14 --db-name demo14 --install-app erpnext


===========   for v13-bench   ===========

create bench using python 3.8 and node version: 14.19.0


==================================
<br><br><br>
App list :

Zoho <br>
Slack <br>
dbeaver <br>
Visual Studio Code <br>
Google chrome <br>
Sublime text <br>
Postman (from app store snap) <br>
Kazam <br>
VLC (from app store snap) <br>
Flameshot (from app store debian) <br>
Asbru



to fix Flameshot issue : 
```
Now, navigate to /etc/gdm3/custom.conf
Remove the comment on #WaylandEnable=false
```

<br><br><br>
**If You want to change bench name**

Bench Name is frappe-bench so if you want to change bench name, (e.g v15-bench), run below commands one by one and replace bench name.

replace frappe-bench to v15-bench
```
sudo nano redis_queue.conf
sudo nano redis_cache.conf
```

```
bench setup requirments
```

Now run,
```
bench start
```
<br><br><br>

**If You want to change MariaDB Root Password**

Run Below command one by one :

```
mysql -u root -p

USE mysql;

ALTER USER ‘root’@‘localhost’ IDENTIFIED BY ‘newpassword’;

FLUSH PRIVILEGES;

EXIT;
```

Now run below commands one by one 
```
sudo systemctl restart mysql
sudo supervisorctl start all
sudo systemctl start nginx
```
> [!NOTE]  
> If you know current root password of mariadb then only you can use above commands.

<br><br><br>