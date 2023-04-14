https://cloud.erpgulf.com/blog/support-forum/erpnext-upgrade-from-version-13-to-version-14-ubnutu

7 - Upgrade PIP 
<-- do with root user

8- Upgrade Node <-- do with frappe user
```sh
sudo apt install curl
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile
nvm install node
sudo apt-get install npm
```
12 - use 
bench switch-to-branch version-14 frappe erpnext --upgrade 

13 - 
bench get-app https://github.com/resilient-tech/india-compliance.git --branch version-14
bench --site *sitename* install-app india_compliance


